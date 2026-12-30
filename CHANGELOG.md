# Changelog

## 0.3.0 — 2026-12-31 (tagged v0.3.0, live on the Go module proxy)

- Requires/downloads Zepa v2.14.0 (Linux + Windows; macOS pending).
- New CLI surface: pkg search/info/outdated/update/doctor, web, db, new.

## 0.2.0
- Renamed Zap → Zepa: module `github.com/ZepaLang-Dev/zepa-sdk-go`,
  package `zepa`, default binary `zepa` (`.zp` unchanged), diagnostic
  schema `zepa.check`, codes `ZEPA-*`.
- `Client.BinaryArgs` for wrappers/fake-binary tests.
- CLI client (check/run/test/build/fmt/lint/doctor/init/add/remove/
  clean/version) + AI-agent ToolRegistry with audit v1.

## 0.1.0
- Initial Go SDK under the Zap name (never tagged/published).
