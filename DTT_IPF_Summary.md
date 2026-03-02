# DTT/IPF Userspace Support - Summary

## Background

The DTT (Dynamic Tuning Technology) communication in the WiFi driver previously only worked via **D2D (Driver-to-Driver)** mode using KPE (Kernel Participant Extension) — the existing DPTF Agent. This approach relies on IDC (Inter-Driver Communication) between the WiFi kernel driver and the DPTF kernel driver.

With the move to **UMDF (User-Mode Driver Framework)**, kernel-to-kernel IDC is not available. A new **D2H (Driver-to-Host)** communication path was needed, where the IPF (Innovation Platform Framework) userspace application communicates with the driver via the standard **OID_WIFI_MSG_FROM_APP / MSG_TO_APP** mechanism.

## What Was Done

### 1. OS-Specific DTT Communication Mode Detection

A new enum `DRV_WIFI_DTT_COMMUNICATION_MODE` was added to `OscOsSpecialize.h`, with two modes:
- **D2D** — Kernel-to-kernel (KMDF/WDI/NDIS flavors: WinA, WinT, WinN, WinPE)
- **IWSDK (D2H)** — Driver-to-host via OID (UMDF flavor: WinU)

Each OS-specialize file now implements `oscGetDttCommunicationModeSpecializeOs()` returning the appropriate mode. The mode is stored in Platform context at init time.

### 2. Common DTT Module (`DttCommon.c` / `DttCommon.h`)

Shared state and logic that both DPTF Agent (D2D) and IPF Agent (D2H) need was extracted into a **common module**:

- **`DTT_COMMON_CONTEXT`** — Holds all shared DTT state: temperature thresholds, power capability, RFIM control flags, OEM table, TPT states, measured values, etc. This context was previously embedded inside `DPTF_AGENT_CONTEXT` and is now a standalone struct that both agents point to.
- **Common routing APIs** (`commonDptfAgent*Api`) — These are the entry points called by the rest of the driver (LCM, MLME, MMAC, etc.). They check the communication mode and dispatch to either the DPTF Agent or the IPF Agent:
  - `commonDptfAgentIsDirectEnabledApi` — Is DTT communication active?
  - `commonDptfAgentTempThresholdCrossedApi` — Temperature threshold crossed event
  - `commonDptfAAgentRfProfileChangedApi` — RF profile changed notification
  - `commonDptfSendDriverResumeApi` / `commonDptfSendDriverSuspendApi` — D0 entry/exit notifications
  - `commonDptfAgentInitApi` / `commonDptfAgentConfigApi` / `commonDptfAgentDestroyApi` — Lifecycle management
- **Shared business logic** moved from DptfAgent to DttCommon:
  - WiFi capabilities computation (`commonDptfAgentGetWifiCapabilitiesApi`)
  - Active RF channels query (`commonDptfAgentgetQueryActiveRfChannelsApi`)
  - RFIM control decision logic (giveup/set RFIM control, OEM table validation)
  - TPT state management, band conversion

### 3. New IPF Agent Module (`IpfAgent.c`)

A new **IPF Agent** was created for **UMDF userspace** communication. It handles all DTT messages via OID rather than KPE callbacks:

- **Message flow**: IPF app → `OID_WIFI_MSG_FROM_APP` → `WIFI_APP_ID_IPF_WIFI_PROVIDER` → `appExtIpfHandleMessageFromIpf` → IPF Agent message handlers → response via `MSG_TO_APP` indication
- **Protocol headers** (`ipf_iwsdk_protocol_drv.h`, `ipf_iwsdk_protocol_msg_ids.h`): Define all IPF↔DRV message IDs and payload structures for temperature, power, capabilities, RF channels, DDR RFI, IP alignment, RFIM control, MLO opt-out, suspend/resume, etc.
- **Versioning handshake**: Supports the same ICPS-style versioning handshake scheme to negotiate supported message versions between app and driver.
- **Full DTT feature coverage**: All DTT operations (get/set temperature thresholds, power limits, WiFi capabilities, RF channels v1/v2, DDR RFI tables, IP schedule alignment, RFIM master control, MLO opt-out) are implemented as IPF Agent handlers.

### 4. Existing DPTF Agent (`DptfAgent.c`) — Refactored, Not Changed Functionally

- The existing DPTF Agent was **refactored** to use the shared `DTT_COMMON_CONTEXT` instead of its own embedded fields.
- All shared state (thresholds, power cap, RFIM flags, TPT states, OEM table) now lives in the common context, accessed via `pDptfAgent->pDttCommonContext`.
- The KPE/IDC communication path remains unchanged — **existing DPTF (D2D) functionality is preserved**.
- The file is now compiled only for non-UMDF builds (`#if !defined(_NETADAPTER_USER_SPACE_)`).

### 5. OID Routing and App Registration

- New app ID `WIFI_APP_ID_IPF_WIFI_PROVIDER` added to `WIFICommon.h`
- `OscGeneralOidsInds.c` dispatches `MSG_FROM_APP` with this app ID to the new `appExtIpfHandleMessageFromIpf` handler
- IPF Agent sends responses/events back to the app via the existing `MSG_TO_APP` indication mechanism

### 6. Callers Updated

All driver modules that previously called DPTF Agent APIs directly were updated to call the **common routing APIs** instead:
- **LCM** (FwInit, ResumeFlow, SuspendFlow)
- **MLME** (VifManager, ChannelSwitch, BgScan)
- **MMAC** (MmacCtdp)
- **XVT** (XvtProxy)

## Architecture Diagram

```
                    ┌─────────────────────┐
                    │   Driver Modules     │
                    │ (LCM, MLME, MMAC..) │
                    └─────────┬───────────┘
                              │
                    ┌─────────▼───────────┐
                    │   DttCommon Module   │
                    │  (common routing +   │
                    │   shared context)    │
                    └──┬──────────────┬───┘
                       │              │
            D2D mode   │              │  D2H mode
          ┌────────────▼──┐    ┌──────▼────────────┐
          │  DPTF Agent   │    │    IPF Agent       │
          │  (DptfAgent.c)│    │   (IpfAgent.c)     │
          │    KPE/IDC    │    │  OID MSG_FROM_APP  │
          └───────┬───────┘    └────────┬───────────┘
                  │                     │
          ┌───────▼───────┐    ┌────────▼───────────┐
          │  DPTF Kernel  │    │   IPF Userspace    │
          │    Driver      │    │     Application    │
          └───────────────┘    └────────────────────┘
```

## Key Principle

> **The DPTF Agent (D2D path) was not functionally changed.** The refactoring extracts shared state and logic into a common layer, and adds a parallel IPF Agent path for UMDF. The communication mode is determined at init time by the OS flavor.
