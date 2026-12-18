# Android Remote Control MCP — custom certificate upload build

Build-only repository. The GitHub Actions workflow clones the upstream
[danielealbano/android-remote-control-mcp](https://github.com/danielealbano/android-remote-control-mcp)
(GPL-3.0) at a pinned commit, applies `custom-cert-upload.patch` (adds the
missing custom .p12/.pfx certificate file picker, password field, and import
button to Settings > Security), and builds the GMS debug APK as a workflow
artifact named `app-gms-debug`.

The debug APK installs alongside the original app (different applicationId
suffix) and needs its own accessibility/privacy/token setup. The free E2E
tunnel only works with the maintainer's signed builds; use Cloudflare, ngrok,
or a direct Tailscale connection with this build.
