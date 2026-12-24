# Windows support implementation plan

Status: implementation in progress. Windows is not supported until automated checks and a real Windows smoke test pass.

## Target user experience

Target: Windows 10 + Google Chrome + the **ChatGPT desktop app for Windows**.

Important distinction:

- ChatGPT desktop app supports local STDIO MCP servers configured under Settings → MCP servers.
- ChatGPT in a normal web browser does not read the local Codex/MCP configuration. A web-only connection requires a remote HTTPS MCP endpoint or a supported Secure MCP Tunnel.
- Therefore this port should first target the Windows ChatGPT desktop app and local STDIO. Do not make a public server or expose the user's browser to the internet just to connect ChatGPT.

References:
- ChatGPT MCP setup: https://learn.chatgpt.com/docs/extend/mcp
- ChatGPT for Windows: https://learn.chatgpt.com/docs/app/windows
- Custom MCP servers in ChatGPT web: https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt

## Current macOS-specific implementation

- `server/paths.ts` hard-codes macOS Chrome Native Messaging Host directories.
- `server/install.ts` writes a POSIX `host.sh` launcher and chmods it.
- `server/host.ts` and `server/browsers.ts` use Unix-domain sockets and scan a `.sock` directory.
- `server/browsers.ts` uses `pgrep` to detect Chrome and host processes.
- `server/launcher.ts` recognizes macOS `.app` executable paths.
- `package.json` scripts currently invoke `sh` and Bun.

## Proposed Windows design

1. Keep Chrome Native Messaging on its documented stdin/stdout framing protocol. Register the host manifest under
   `HKCU\\Software\\Google\\Chrome\\NativeMessagingHosts\\com.thundermcp.host`.
2. Use the installed `node.exe` as the Native Messaging host executable and pass the bundled server entry point and `host` command in the manifest `args` array. Do not rely on a `.cmd` wrapper as the native host executable.
3. Replace Unix-domain sockets on Windows with named pipes using Node.js `node:net`. Store small JSON endpoint descriptors (PID and pipe name) under `%LOCALAPPDATA%\\BrowserHands\\endpoints`; the MCP process watches descriptors rather than enumerating Windows named pipes.
4. Scope pipe names to the current user and process. Validate descriptor ownership and process liveness before connecting; remove stale descriptors safely.
5. Replace `pgrep` diagnostics and `ps` parent-process detection with Windows-compatible implementations.
6. Add PowerShell install/uninstall scripts, path quoting tests, manifest/registry tests, transport tests, and Windows CI.
7. Add a ChatGPT desktop app configuration example using local STDIO. Keep the existing macOS behavior unchanged.

## Implementation order

- [ ] Extract endpoint discovery and transport behind a platform-neutral interface.
- [ ] Add Windows named-pipe host and MCP client support.
- [ ] Add Windows Chrome manifest and registry setup / uninstall.
- [ ] Add PowerShell installer and user documentation.
- [ ] Add a ChatGPT desktop app local STDIO configuration example.
- [ ] Add Windows CI and run existing regression checks.
- [ ] Test on a real Windows 10 machine with Chrome and the ChatGPT desktop app.

## Safety and release criteria

Do not label the Windows build supported or provide a one-click install command until Windows CI and a real-machine smoke test pass. The extension uses the user's existing Chrome profile; treat browser automation as access to the same logged-in sites the user can access. Keep final publish/send/payment/delete actions behind explicit user confirmation and do not attempt to bypass CAPTCHAs.
