# Implementation Plan - Global Background Pump Timer Service

Currently, the timer check only ran inside `_LiveViewState._tick()` while viewing the Pump Live Status page. To ensure the pump stops automatically when navigating to other screens or when the app is running in the background/minimized:

1. **Global Timer Service (`GlobalPumpTimerService`)**:
   - Create a singleton service initialized in `main()` that runs a periodic check (every 2 seconds).
   - Scans all `SharedPreferences` keys matching `scheduled_stop_time_*`.
   - If any `scheduledStopTime` has elapsed (`now >= scheduledStopTime`), it automatically publishes the MQTT `STOP` message to the pump hardware AND sends the HTTP backend stop API request, then removes the key.
2. **Foreground & App Lifecycle Resilience**:
   - Starting `GlobalPumpTimerService` at app launch in `main.dart` ensures timers run globally across all pages (Dashboard, Settings, Analytics, background app state, etc.).

## Proposed Changes

### [Core Services]

#### [NEW] [global_pump_timer_service.dart](file:///Users/tuheen/AndroidStudioProjects/flutter-app-fixed/lib/core/services/global_pump_timer_service.dart)

- Implemented `GlobalPumpTimerService` singleton with `start()` and `stop()` methods.
- Checks `SharedPreferences` periodically for due timers and executes both MQTT `STOP` and HTTP API stop requests.

#### [MODIFY] [main.dart](file:///Users/tuheen/AndroidStudioProjects/flutter-app-fixed/lib/main.dart)

- Start `GlobalPumpTimerService().start()` in `main()` after `WidgetsFlutterBinding.ensureInitialized()`.

## Verification Plan

### Manual Verification
1. Open **Pump Live Status** -> Set timer for `1` minute.
2. Immediately navigate away to another screen (e.g. Dashboard / Weather / Settings).
3. Wait 1 minute.
4. Confirm in logs/MQTT that the pump receives the `STOP` signal and stops automatically even while on another screen.
