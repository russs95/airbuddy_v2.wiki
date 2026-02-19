This document defines the complete one-button-driven navigation system for
AirBuddy 2.1.

AirBuddy uses a super simple **one physical button** and multiple click patterns to
drive the entire UI!  And it works just awesome...

------------------------------------------------------------------------

# 1. Boot Flow Overview

``` text
Power On
   ↓
root main.py
   ↓
Boot Pipeline:
   - Load config
   - Sync RTC
   - Start sensor warmup
   - Connect WiFi
   - Device API check
   - GPS check
   ↓
Render Waiting Screen
   ↓
Enter src/app/main.run() loop
   ↓
Button-driven navigation begins
```

------------------------------------------------------------------------

# 2. Waiting Screen = Navigation Hub

The **Waiting Screen** is the central router.

All multi-click patterns originate here.

  Click Type   Action
  ------------ ---------------------------
  Single       Air Data Carousel
  Double       Time Screen
  Triple       Device / Network Carousel
  Quad         Self Destruct
  Long Press   Sleep Mode

------------------------------------------------------------------------

# 3. Single Click --- Air Data Carousel

``` text
Waiting
   ↓ (single)
CO₂ Screen
   ↓ (single)
TVOC Screen
   ↓ (single)
Temperature Screen
   ↓ (single)
Summary Screen
   ↓ (single)
Waiting
```

------------------------------------------------------------------------

# 4. Double Click --- Time Screen

``` text
Waiting
   ↓ (double)
Time Screen
   ↓ (single)
Waiting
```

------------------------------------------------------------------------

# 5. Triple Click --- Device / Connectivity Carousel

### When WiFi + API are OK

``` text
Waiting
   ↓ (triple)
Device Screen
   ↓ (single)
GPS Screen (if enabled)
   ↓ (single)
WiFi Screen
   ↓ (single)
Online Screen
   ↓ (single)
Logging Screen
   ↓ (single)
Waiting
```

### When WiFi/API NOT OK

``` text
Waiting
   ↓ (triple)
GPS Screen (if exists)
   ↓ (single)
WiFi Screen
   ↓ (single)
Online Screen
   ↓ (single)
Logging Screen
   ↓ (single)
Waiting
```

### When No GPS

``` text
Waiting
   ↓ (triple)
WiFi Screen
   ↓ (single)
Online Screen
   ↓ (single)
Logging Screen
   ↓ (single)
Waiting
```

### When No WiFi + No API + No GPS

``` text
Waiting
   ↓ (triple)
PleaseConnect Screen (future)
   ↓ (single)
Waiting
```

------------------------------------------------------------------------

# 6. Quad Click --- Self Destruct

``` text
Waiting
   ↓ (quad)
SelfDestruct Screen
   ↓ (after completion)
   ↓ (single)
Waiting
```

------------------------------------------------------------------------

# 7. Long Press --- Sleep Mode

``` text
Waiting
   ↓ (long press)
Sleep Screen (future)
   ↓ (single)
Waiting
```

------------------------------------------------------------------------

# 8. Mermaid Visual Flow Diagram

GitHub supports Mermaid diagrams directly inside Markdown.

``` mermaid
flowchart TD

BOOT[Power On] --> ROOT[root main.py]
ROOT --> PIPE[Boot Pipeline]
PIPE --> WAIT[Waiting Screen]

WAIT -->|Single| AIR[Air Carousel]
AIR --> WAIT

WAIT -->|Double| TIME[Time Screen]
TIME --> WAIT

WAIT -->|Triple| NET[Device / Network Carousel]
NET --> WAIT

WAIT -->|Quad| SD[Self Destruct]
SD --> WAIT

WAIT -->|Long Press| SLEEP[Sleep Mode]
SLEEP --> WAIT
```

------------------------------------------------------------------------

# 9. Engineering Rules

1.  Waiting screen is the router.
2.  All screens must poll the button frequently.
3.  No screen blocks longer than \~15--20ms.
4.  Only src/app/main.py owns navigation state.
5.  Screens render; main controls routing.

------------------------------------------------------------------------

This document defines the canonical AirBuddy click-navigation behavior.