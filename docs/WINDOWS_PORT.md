# Windows support implementation plan

Status: planning only. This document does not claim that Windows is supported yet.

The current implementation is macOS-oriented. In particular:

- `server/paths.ts` hard-codes macOS Chrome Native Messaging Host directories.
- `server/install.ts` writes a POSIX `host.sh` launcher and chmods it.
- `server/host.ts` and `server/browsers.ts` use Unix-domain sockets and scan a `.sock` directory.
- `server/browsers.ts` uses `pgrep` to detect Chrome and host processes.
- `server/launcher.ts` recognizes macOS `.app` executable paths.

## Proposed Windows design

1. Keep Chrome Native Messaging on its documented stdin/stdout framing protocol. Register the host manifest under
   `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.thundermcp.host`.
2. Point the host manifest at the installed `node.exe` and pass the bundled server entry point and `host` command through the manifest `args` array. Do not rely on a `.cmd` wrapper as the native host executable.
3. Replace the Unix socket transport on Windows with named pipes using Node.js `node:net`. Use a per-user endpoint directory under `%LOCALAPPDATA%\BrowserHands\endpoints` containing small JSON descriptors (PID and pipe name); the MCP process watches descriptors rather than trying to enumerate Windows named pipes.
4. Use a stable pipe naming scheme scoped to the current user and process, and validate descriptor ownership / process liveness before connecting. Remove stale descriptors safely.
5. Replace `pgrep` diagnostics with a cross-platform process check (or remove process-name checks where they are not necessary).
6. Add PowerShell install/uninstall scripts, path quoting tests, manifest tests, transport tests, and Windows CI. Keep macOS behavior unchanged.

## Implementation order

- [ ] Extract endpoint discovery and transport behind a platform-neutral interface.
- [ ] Add Windows named-pipe host and MCP client support.
- [ ] Add Windows Chrome manifest and registry setup / uninstall.
- [ ] Add PowerShell installer and user documentation.
- [ ] Add Windows CI and run the existing macOS/Linux checks for regressions.
- [ ] Test on a real Windows 10/11 machine with Chrome and at least one MCP client.

## Safety and release criteria

Do not label the Windows build supported or provide an install command until the Windows CI and real-machine smoke test pass. The extension uses the user's existing Chrome profile; treat browser automation as access to the same logged-in sites the user can access. The agent should continue to pause for final publish/send/payment/delete actions and for CAPTCHAs.
