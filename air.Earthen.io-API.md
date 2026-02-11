We're also developing an API for airBuddies to upload their data.  Users can then login to view their air stats over time with a Buwana account.

[Check out the airBuddy server project:](https://github.com/russs95/airbuddy-online)


# AirBuddy → air.earthen.io Telemetry API (Hardware Wiki)

AirBuddy devices (Raspberry Pi **Pico W**) use WiFi to send air-quality telemetry to **AirBuddy Online**.

- **Base URL:** `https://air.earthen.io`
- **Telemetry endpoint:** `POST https://air.earthen.io/api/v1/telemetry`

This enables real historical logging from day one, so the AirBuddy Online dashboard can later visualize **live + historical** home air data.

---

## Device Authentication: Device ID + Device Key

Each AirBuddy device is provisioned with:

- **Device ID** (`device_uid`) — a human-readable unique identifier  
  Example: `AB-2049`

- **Device Key** (`device_key`) — a secret per-device API key  
  This key is stored securely on the device and is **never shared**.

**Important**
- Every AirBuddy has its own key (no shared keys across devices).
- If a key is compromised, it can be revoked server-side without affecting other devices.

### Required request headers

Every telemetry upload must include these headers:

- `X-Device-Id: <DEVICE_UID>`
- `X-Device-Key: <DEVICE_KEY>`
- `Content-Type: application/json`

Example:
```
X-Device-Id: AB-2049
X-Device-Key: 9f3b...your_secret...c12a
Content-Type: application/json
```

---

## Telemetry Upload (JSON)

### Request
- **Method:** `POST`
- **Path:** `/api/v1/telemetry`
- **Content-Type:** `application/json`

### JSON body structure

```json
{
  "recorded_at": 1700000000,
  "lat": -7.716,
  "lon": 114.008,
  "values": {
    "co2_ppm": 812,
    "pm2_5_ugm3": 6,
    "temp_c": 26.8,
    "rh_pct": 68
  },
  "confidence": {
    "co2_ppm": 0.91,
    "pm2_5_ugm3": 0.80,
    "temp_c": 0.85,
    "rh_pct": 0.85
  },
  "flags": {
    "sensor_warmup": false,
    "estimated": false
  }
}
```

### Field notes

- `recorded_at` *(required)*  
  Unix timestamp (seconds) when the reading was recorded.

- `lat`, `lon` *(optional)*  
  GPS coordinates from the AirBuddy’s NEO-6M module.  
  For home use, these may be constant, or omitted if unavailable.

- `values` *(required)*  
  Sensor values. Keys are stable metric codes:
  - `co2_ppm` (integer)
  - `pm2_5_ugm3` (number)
  - `temp_c` (number)
  - `rh_pct` (number)

- `confidence` *(optional, recommended)*  
  Per-metric confidence score from `0.0` to `1.0`.  
  If confidence can’t be calculated, omit the key or set it to `null`.

- `flags` *(optional)*  
  Used to help the server interpret data:
  - `sensor_warmup`: `true` when readings may be unreliable (startup / calibration)
  - `estimated`: `true` if a value is derived rather than directly measured

---

## Expected responses

### ✅ Success
- `200 OK` (or `201 Created` depending on implementation)

Example:
```json
{ "ok": true }
```

### ❌ Authentication failure
- `401 Unauthorized` if:
  - Device ID is unknown
  - Device Key is missing/invalid
  - Device is disabled/revoked

### ❌ Bad payload
- `400 Bad Request` if JSON is malformed or missing required fields (e.g. `recorded_at`, `values`).

---

## Hardware behavior guidelines

### WiFi connection requirements
AirBuddy firmware should:
1. Connect to WiFi using Pico W networking
2. Post telemetry periodically (e.g. every **30–120 seconds**)
3. Retry safely if offline:
   - Keep reading sensors locally
   - Reconnect with exponential backoff (e.g. **5s → 15s → 30s → 60s**)
4. Never block the UI indefinitely while waiting for network

### Security on device
- Store `device_uid` + `device_key` in a config file (or flash storage).
- Do **not** print the key in logs unless in a strict debug mode.
- Treat the device key like a password.

---

## MicroPython example: HTTPS POST + timeouts + retry/backoff + tiny local queue

This example is designed for **Pico W + MicroPython** and aims to be practical:
- Reliable WiFi connect / reconnect
- Exponential backoff with jitter
- Small persistent queue (JSON Lines file) so readings survive WiFi drops / reboots
- Manual HTTPS request (gives you explicit control over socket timeouts)

> Note on TLS verification: Many MicroPython builds on microcontrollers do **not** ship with a CA certificate store,
> so full certificate chain verification may be limited. This code still uses **HTTPS** and SNI (`server_hostname`)
> to connect securely to the correct host. For maximum security, you can pin a certificate fingerprint or bundle CA
> certificates if your firmware build supports it.

```python
# airbuddy_telemetry_client.py
# Pico W / MicroPython

import time
import json
import random
import network
import usocket as socket
import ussl

API_HOST = "air.earthen.io"
API_PORT = 443
API_PATH = "/api/v1/telemetry"

# ---- Device credentials (store in config on device) ----
DEVICE_ID = "AB-2049"
DEVICE_KEY = "REPLACE_WITH_DEVICE_KEY"

# ---- WiFi credentials ----
WIFI_SSID = "REPLACE_WITH_WIFI_SSID"
WIFI_PASS = "REPLACE_WITH_WIFI_PASSWORD"

# ---- Queue (persistent, tiny) ----
QUEUE_FILE = "telemetry_queue.jsonl"
QUEUE_MAX = 200          # max queued payloads (protect flash + memory)
HTTP_TIMEOUT_S = 8       # socket read/write timeout
CONNECT_TIMEOUT_S = 15   # WiFi connect timeout

# Backoff settings
BACKOFF_BASE_S = 5
BACKOFF_MAX_S = 120


# --------------------------
# WiFi helpers
# --------------------------
def wifi_connect(ssid=WIFI_SSID, password=WIFI_PASS, timeout_s=CONNECT_TIMEOUT_S):
    wlan = network.WLAN(network.STA_IF)
    if not wlan.active():
        wlan.active(True)

    if wlan.isconnected():
        return wlan

    wlan.connect(ssid, password)

    t0 = time.ticks_ms()
    while not wlan.isconnected():
        if time.ticks_diff(time.ticks_ms(), t0) > (timeout_s * 1000):
            raise OSError("WiFi connect timeout")
        time.sleep(0.25)

    return wlan


# --------------------------
# Persistent queue
# --------------------------
def _count_lines(path):
    try:
        with open(path, "r") as f:
            return sum(1 for _ in f)
    except OSError:
        return 0


def queue_push(payload):
    # Ensure we don't grow without bound.
    n = _count_lines(QUEUE_FILE)
    if n >= QUEUE_MAX:
        # Drop oldest by rewriting file without first line.
        _drop_oldest_line()

    with open(QUEUE_FILE, "a") as f:
        f.write(json.dumps(payload) + "\n")


def _drop_oldest_line():
    try:
        with open(QUEUE_FILE, "r") as f:
            lines = f.readlines()
        if len(lines) <= 1:
            # If empty or only one line, just clear
            with open(QUEUE_FILE, "w") as f:
                pass
            return
        with open(QUEUE_FILE, "w") as f:
            f.writelines(lines[1:])
    except OSError:
        pass


def queue_peek_batch(max_items=10):
    try:
        with open(QUEUE_FILE, "r") as f:
            lines = f.readlines()
        batch = []
        for line in lines[:max_items]:
            line = line.strip()
            if not line:
                continue
            batch.append(json.loads(line))
        return batch, len(lines)
    except OSError:
        return [], 0


def queue_pop_n(n):
    # Remove first n lines
    try:
        with open(QUEUE_FILE, "r") as f:
            lines = f.readlines()
        with open(QUEUE_FILE, "w") as f:
            f.writelines(lines[n:])
    except OSError:
        pass


# --------------------------
# HTTPS POST (manual)
# --------------------------
def https_post_json(host, path, headers, body_obj, timeout_s=HTTP_TIMEOUT_S):
    body = json.dumps(body_obj).encode("utf-8")

    # DNS resolve + socket
    addr = socket.getaddrinfo(host, API_PORT, 0, socket.SOCK_STREAM)[0][-1]
    s = socket.socket()
    try:
        s.settimeout(timeout_s)
        s.connect(addr)

        # TLS wrap with SNI
        # (cert validation may be limited depending on build)
        ss = ussl.wrap_socket(s, server_hostname=host)

        # Build HTTP request
        req_headers = {
            "Host": host,
            "User-Agent": "airbuddy-pico/1.0",
            "Content-Type": "application/json",
            "Content-Length": str(len(body)),
            "Connection": "close",
        }
        if headers:
            req_headers.update(headers)

        header_lines = "".join(["%s: %s\r\n" % (k, v) for k, v in req_headers.items()])
        request = "POST %s HTTP/1.1\r\n%s\r\n" % (path, header_lines)

        ss.write(request.encode("utf-8"))
        ss.write(body)

        # Read status line
        status_line = ss.readline()
        if not status_line:
            raise OSError("No response")
        # Example: b'HTTP/1.1 200 OK\r\n'
        parts = status_line.split()
        status = int(parts[1]) if len(parts) >= 2 else 0

        # Drain headers
        while True:
            line = ss.readline()
            if not line or line == b"\r\n":
                break

        # Read response body (best effort)
        resp = b""
        try:
            while True:
                chunk = ss.read(512)
                if not chunk:
                    break
                resp += chunk
        except Exception:
            pass

        try:
            ss.close()
        except Exception:
            pass

        return status, resp
    finally:
        try:
            s.close()
        except Exception:
            pass


# --------------------------
# Telemetry send + retry loop
# --------------------------
def send_payload(payload):
    headers = {
        "X-Device-Id": DEVICE_ID,
        "X-Device-Key": DEVICE_KEY,
    }
    status, resp = https_post_json(API_HOST, API_PATH, headers, payload)
    if status in (200, 201):
        return True

    # Treat 4xx as non-retryable (bad auth/payload), 5xx retryable
    if 400 <= status < 500:
        raise OSError("Non-retryable HTTP %d: %s" % (status, resp[:120]))
    raise OSError("HTTP %d: %s" % (status, resp[:120]))


def flush_queue_once(max_items=10):
    batch, total = queue_peek_batch(max_items=max_items)
    if not batch:
        return 0, total

    sent = 0
    for payload in batch:
        send_payload(payload)
        sent += 1

    # Only pop after all sent successfully
    queue_pop_n(sent)
    return sent, total


def backoff_sleep(attempt):
    # exponential + jitter
    delay = min(BACKOFF_MAX_S, BACKOFF_BASE_S * (2 ** attempt))
    jitter = random.randint(0, max(1, delay // 5))
    time.sleep(delay + jitter)


# --------------------------
# Example main loop
# --------------------------
def build_payload_example():
    # Replace with real sensor reads + real GPS if available.
    now = int(time.time())
    return {
        "recorded_at": now,
        "lat": None,
        "lon": None,
        "values": {
            "co2_ppm": 812,
            "pm2_5_ugm3": 6,
            "temp_c": 26.8,
            "rh_pct": 68
        },
        "confidence": {
            "co2_ppm": 0.91
        },
        "flags": {
            "sensor_warmup": False,
            "estimated": False
        }
    }


def main(loop_s=60):
    attempt = 0

    while True:
        # 1) Build and queue a payload (so we never "lose" the reading)
        payload = build_payload_example()
        queue_push(payload)

        # 2) Ensure WiFi, then flush queue
        try:
            wifi_connect()
            attempt = 0  # reset after successful connect

            # Flush up to N queued items per loop
            flush_queue_once(max_items=10)

            time.sleep(loop_s)

        except Exception:
            # Any error: keep data queued and back off
            backoff_sleep(attempt)
            attempt = min(attempt + 1, 10)


# If you want to run as main.py:
# main(loop_s=60)
```

### Integration points (AirBuddy firmware)
Replace `build_payload_example()` with your real sensor reads and GPS reads. Keep the contract:
- always include `recorded_at` + `values`
- include `confidence` if you have it
- include `lat/lon` when GPS is available
- keep posting; the queue will smooth over WiFi drops
