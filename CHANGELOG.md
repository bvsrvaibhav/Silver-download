## [v2.1.0] — 2026-12-20

### Added
- Standalone single-file Windows desktop executable (`Silver-Desktop.exe`, replaces `vivado-report-widget.exe`)
- Redesigned light-theme FPGA engineering workspace with collapsible sidebar (`Projects`, `Analysis`, `Comparisons`, `AI Assistant`, `Settings`, `Account & Providers`)
- Guided project discovery and file classification (Vivado `.rpt`/`.log`, `.xdc`, Verilog/SystemVerilog, VHDL, `.xpr`)
- Real-time 9-stage report processing pipeline with cancellation and safe retries
- Dedicated manual analysis workspace (Overview, Timing, Utilization, Power, DRC & Methodology, additional reports) and run-to-run comparison view
- Modular AI Assistant workspace with explicit context selection and OS-protected provider credentials
- Per-user isolated local SQLite workspaces (accounts no longer share project history)
- 30-day free trial activation with server-authoritative expiration and 72-hour offline grace period
- Ed25519 device proof-of-possession licensing, challenge-response validation, and Windows DPAPI-protected local storage
- Silver-branded account email verification flow (`/auth/confirm`)
- Admin console separation (`/admin`) with MFA-protected device, license, and audit management, including device registration IP tracking

### Fixed
- Bundled Python 3.15 `python3t.dll` compatibility library so OpenSSL/`cryptography` initializes properly in frozen Windows builds
- Resolved trial gate state reset when signing out and signing back in

### Changed
- Updated website, docs, and download links to `https://silver-fpga.vercel.app` and `v2.1.0` (`Silver-Desktop.exe`)

### Notes
- Download `Silver-Desktop.exe` from the [release assets](https://github.com/bvsrvaibhav/Silver-download/releases/tag/v2.1.0)
- Size: `237,903,286` bytes (Windows 10/11, 64-bit; binary is unsigned)
- SHA-256: `30e80b55ecb416b354aeb57b41faf58ba6c4a72185d2f2d773eb579c2e28b69c`
