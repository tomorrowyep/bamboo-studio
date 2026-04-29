## Why

The Filament Manager page supports Ctrl+mousewheel to adjust the browser zoom level, but that zoom is never persisted. Every time BambuStudio restarts the page resets to the default zoom (1.0×), forcing users to re-apply their preferred zoom on every launch.

## What Changes

- Bind `wxEVT_WEBVIEW_LOADED` on the `wxWebView` owned exclusively by `DeviceWebPage` (the filament manager). When the page finishes loading, read `filament_manager_zoom_factor` from `AppConfig` and apply it via `wxWebView::SetZoomFactor()`.
- Add `DeviceWebPage::SaveZoom()` — reads the current zoom via `wxWebView::GetZoomFactor()` and writes it to `AppConfig`, then calls `AppConfig::save()`.
- Call `SaveZoom()` from `MainFrame`'s `wxEVT_CLOSE_WINDOW` handler (before any veto checks) so the last-used zoom is always captured on shutdown.
- Remove the dead `long m_zoomFactor` field and its `= 100` assignment from `PrinterWebView` (never read or applied).

## Capabilities

### New Capabilities

- Filament Manager page zoom level (set via Ctrl+mousewheel) is now remembered across BambuStudio launches via the `filament_manager_zoom_factor` key in `AppConfig`.

### Modified Capabilities

- No behaviour change for any other page. The zoom binding is placed in `DeviceWebPage` rather than `PrinterWebView` to ensure it does not affect the separate printer-web panel (`m_printer_view`) which also uses `PrinterWebView`.

## Impact

- **Affected files**: `DeviceWebPage.cpp/.hpp`, `PrinterWebView.cpp/.hpp`, `MainFrame.cpp`
- **Affected feature**: Filament Manager zoom persistence
- **Risk**: Very low. Uses established `AppConfig` set/get/save pattern (same as `window_mainframe`). Guards against `FakeWebView` (zoom ≤ 0 is skipped) and malformed config values (try/catch around `std::stof`). Cross-platform: WebView2 (Windows), WKWebView (macOS), WebKitGTK (Linux) all implement `GetZoomFactor`/`SetZoomFactor` via wxWidgets virtuals.
