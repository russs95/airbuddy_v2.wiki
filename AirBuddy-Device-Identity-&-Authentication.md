## Overview

Every AirBuddy device has:

-   A unique **device UID** (public identifier)
-   A secret **device key** (private, hardcoded during setup)
-   A server-side **hashed key validation model**

Devices authenticate on every request using HTTP headers:

    X-Device-Id: <device_uid>
    X-Device-Key: <plain_secret_key>

The device UID acts like a username.\
The device key acts like a password.

------------------------------------------------------------------------

# Authentication Flow

``` text
AirBuddy Device
   │
   │ 1. Sends UID + Key
   ▼
AirBuddy API (Express)
   │
   │ 2. Look up device by device_uid
   │
   │ 3. Hash incoming key (SHA-256)
   │
   │ 4. Compare against device_keys_tb.key_hash
   │
   │ 5. Ensure:
   │      - status = 'active'
   │      - revoked_at IS NULL
   ▼
Access Granted → Telemetry accepted
```

------------------------------------------------------------------------

# Database Structure

## devices_tb

Stores device identity and assignment.

Key fields:

  Field                  Purpose
  ---------------------- -------------------------------
  device_uid             Public unique identifier
  claimed_by_buwana_id   Owning user
  home_id / room_id      Physical assignment
  status                 active / disabled / retired
  last_seen_at           Updated on successful request

------------------------------------------------------------------------

## device_keys_tb

Stores hashed device keys.

Key fields:

  Field        Purpose
  ------------ ----------------------------
  device_id    Links to devices_tb
  key_hash     SHA-256 hash of device key
  revoked_at   Allows key invalidation
  created_at   Audit timestamp

Important:

-   Raw keys are **never stored**
-   Hashes are globally unique
-   Keys can be rotated or revoked without deleting the device

------------------------------------------------------------------------

# Device Provisioning Summary

1.  Generate device UID
2.  Generate random secret key
3.  Store SHA-256 hash of key in `device_keys_tb`
4.  Embed raw key into device config
5.  Device begins authenticated communication

------------------------------------------------------------------------

# Security Model Summary

-   Stateless authentication (no sessions)
-   Per-device secrets
-   Revocable keys
-   Hashed key storage
-   Supports key rotation
-   Works well for lightweight IoT deployments

------------------------------------------------------------------------

AirBuddy's authentication model is intentionally simple, robust, and
designed for scalable IoT infrastructure.