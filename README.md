# hatasmota

## Firmware update

`hatasmota.update` reads the firmware details of a device (`Status 2`) and can
drive an OTA upgrade of official Tasmota release builds:

- `get_install_blocker()` returns why a firmware must not be upgraded
  automatically (self-built, development, version too old, unknown variant), or
  `None` for an official release build or an intermediate image.
- `TasmotaUpdate.reset_ota_url()` sends `OtaUrl 1`. The device falls back to the
  OtaUrl its firmware was compiled with, which for official builds points to the
  image of its own variant on ota.tasmota.com. Check it with
  `is_official_ota_url()` before calling `TasmotaUpdate.start_upgrade()`
  (`Upgrade 1`).
- If the download of the complete image fails, an ESP8266 stays in
  tasmota-minimal and an ESP32 in safeboot. `OtaUrl 1` would then point to that
  intermediate image, so read the OtaUrl with `TasmotaUpdate.get_ota_url()`
  instead, check it with `is_official_ota_url()` and send `Upgrade 1` again.
  tasmota-minimal doesn't answer the STATUS2 poll. The firmware of such a device
  is the minimal image, with the version from INFO1 or `None` until it restarts.
