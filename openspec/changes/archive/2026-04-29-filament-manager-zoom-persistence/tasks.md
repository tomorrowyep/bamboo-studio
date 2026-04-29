# Tasks — Filament Manager Zoom Persistence
_Completed: 2026-04-29 19:31 UTC+8_

## Implementation

- [x] `src/slic3r/GUI/PrinterWebView.hpp` — remove dead `long m_zoomFactor` field
- [x] `src/slic3r/GUI/PrinterWebView.cpp` — remove dead `m_zoomFactor = 100` assignment
- [x] `src/slic3r/GUI/DeviceWeb/DeviceWebPage.hpp` — add public `SaveZoom()`, private `OnWebLoaded(wxWebViewEvent&)`
- [x] `src/slic3r/GUI/DeviceWeb/DeviceWebPage.cpp`
  - [x] Bind `wxEVT_WEBVIEW_LOADED` → `OnWebLoaded` on `GetWebView()` in constructor
  - [x] Implement `OnWebLoaded`: read and validate `filament_manager_zoom_factor` from `AppConfig`, call `SetZoomFactor`
  - [x] Implement `SaveZoom`: call `GetZoomFactor`, guard `> 0`, write to `AppConfig` and save
- [x] `src/slic3r/GUI/MainFrame.cpp` — call `m_web_device->SaveZoom()` at top of `wxEVT_CLOSE_WINDOW` handler
