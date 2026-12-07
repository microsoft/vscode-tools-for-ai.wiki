# Remote Error Reference and Diagnostic Guide

Use this reference to map an **Azure Machine Learning - Remote** error message, error code, or Output log sequence to its root cause and recovery steps.

For deep network, agent, and route-selection procedures, also see:

- [Remote connection to Compute instance issues](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-connection-to-Compute-instance-issues)
- [Troubleshoot private and public link connections](https://github.com/microsoft/vscode-tools-for-ai/wiki/Troubleshoot-private-and-public-link-connections)
- [Azure Account Sign In Issues](https://github.com/microsoft/vscode-tools-for-ai/wiki/Azure-Account-Sign-in-Issues)
- [Proxy Authentication Issue](https://github.com/microsoft/vscode-tools-for-ai/wiki/Proxy-Authentication-Issue)

## 1. Connection lifecycle and log-marker map

Open **View > Output > Azure ML - Remote** (with **Developer: Set Log Level...** set to **Trace** when reproducing) and find the **last successful marker** before the failure. This identifies which layer failed so you do not chase unrelated fixes.

| Stage | Log marker in `Azure ML - Remote` | What this stage proves when reached | If it fails here, investigate |
| --- | --- | --- | --- |
| 1. Start | `[Connection] Initial connection started for "..."` (or `Reconnection triggered...`) | VS Code invoked the `amlext` resolver. | Invalid/stale remote authority URI (`RemoteAuthorityError`). |
| 2. Session & Auth | `[Connection] Parsing remote session...` -> `[Connection] Remote session parsed` | Extension loaded pending launch context and is checking Azure sign-in/subscription access. | Sign-in, tenant, sovereign cloud, subscription cache, MFA claims, browser popup, or ARM proxy/WAF HTML 403. |
| 3. Workspace policy | `Workspace network configuration: {"isPrivateLink":...,"publicNetworkAccess":...}` | ARM workspace fetch succeeded. `isPrivateLink` is `true` only with an approved, `Succeeded` private endpoint. | Workspace/compute 404, RBAC 403, or ARM connectivity (`EACCES`, DNS, proxy 407). |
| 4. Target & Route decision | `[Connection] Route decision source=...; candidates=...; preference=...` | Target metadata was fetched and workspace policy/overrides were evaluated. | Compute state (`Stopped`/`Stopping`/`Failed`/`UserSetupFailed`/`Unusable`), missing endpoint, or conflicting `forcePrivateWorkspaces` / `connectionRoute`. |
| 5. Route discovery | `[LinkProbe] HTTPS probe to ...` / `[Connection] Route selected: ...; source=...` | Automatic discovery chose `private` or `public` (or reused 24h cache / explicit override). | Private DNS, VPN/peering route, TLS/CA trust, or cached stale route (`Successful connection route cache`). |
| 6. Exec preflight (Compute Instance) | `[Connection] Checking the selected exec endpoint with a challenge probe...` (or `Skipping exec server... cached 24-hour legacy fallback`) | Extension is testing `vscode-agent.service` on port `8884` (private `:8884` or public `-8884` on TCP `443`). | Port 8884 private firewall/NSG, `vscode-agent.service` health on compute, or stale `Exec server fallback cache`. |
| 7. Transport URL | `[RemoteResolver] build connection to wss://...` | Shows the **exact hostname and port** attempted (`:<port>` = private TCP `<port>`; `-<port>` = public TCP `443`). | Client DNS/TCP/TLS/WebSocket upgrade to that exact host and port, or proxy WebSocket support. |
| 8a. Exec handshake & serve | `[RemoteResolver] Calling challenge_issue...` -> `Challenge received` -> `Exec server connection established` -> `[RemoteResolver] execServer.serve() succeeded` | WebSocket upgraded, VSDA signed the challenge, and the remote CLI started/served VS Code Server. | VSDA load/sign error, compute outbound HTTPS download block, full disk, or 5-minute `serve` startup timeout. |
| 8b. Legacy path (fallback or Interactive Job) | `[Connection] Falling back to the legacy connection method` -> Jupyter/Common Runtime terminal -> `VSCodeServerInstaller` / `WebsocketServerInstaller` -> `[Connection] WebSocket connection established successfully` | Legacy path installed/verified VS Code Server and WebSocket relay (`8704`-`8710` private, `443` public). | Jupyter 403/502/timeout, Tundra unavailable, compute outbound 443 download failure, or stale server process on compute. |
| 9. Ready | `[Connection] Resolve succeeded for "..."` | Resolver returned the connection handle to VS Code. Note: confirm the remote workbench actually opens; `Resolve succeeded` alone does not rule out post-connect disconnects. | `Connection closed`, idle reconnect (`VsCodeServerNotFoundOnReconnectionError`), or port forwarding warnings. |

## 2. Error message and code reference

### Authentication, tenant, subscription, and popup errors

| Error message, status, or code | Likely root cause | Recommended resolution |
| --- | --- | --- |
| `HTTP 403` / `Connection is forbidden` / `Access to Jupyter Lab Terminal was denied (HTTP 403 Forbidden)` | Wrong Azure account or tenant, missing RBAC role on the workspace/compute, MSAL broker token issue, wrong sovereign cloud, or workspace IP/network restriction (distinct from proxy HTML `PARSE_ERROR`). | 1. Verify you can open Jupyter from Azure ML Studio with the same account and network.<br>2. Check workspace network/IP allowlist and VPN.<br>3. Toggle `microsoft-authentication.implementation` between `msal` and `msal-no-broker`.<br>4. For sovereign clouds, set `microsoft-sovereign-cloud.environment` and reload.<br>5. Check `azureML - Remote.authenticationScope` (`Default` vs `User Impersonation`). See [Azure Account Sign In Issues](https://github.com/microsoft/vscode-tools-for-ai/wiki/Azure-Account-Sign-in-Issues). |
| `Additional Azure authentication (such as MFA or Conditional Access) is required` (`No claims found in authentication challenges`) | Tenant Conditional Access or MFA policy requires a fresh interactive token with updated claims. | Sign out of your Microsoft/Azure account in VS Code, sign back in interactively, complete MFA/Conditional Access prompts, and retry connecting. |
| `Your browser blocked the Azure sign-in popup window` (`Could not open popup`) | Browser popup blocker stopped the Microsoft sign-in window in VS Code for the Web (`vscode.dev`). | Allow popups for the `vscode.dev` / Azure ML Studio site in browser settings, then reload the window and sign in again. |
| `Cannot find subscription with id: ...` (`SubscriptionNotFound`) | Signed into the wrong account/tenant, unauthenticated secondary tenant, wrong sovereign cloud, missing subscription RBAC, or stale cached subscription list. | 1. Use the prompt's **Sign in to tenant** or **Sign in to a different Azure Account** button.<br>2. Verify `microsoft-sovereign-cloud.environment` for non-public clouds.<br>3. Run **Azure ML - Remote: Clear cached data in global storage** -> **Subscription cache** (and **Tenant sign-in prompt preferences** if tenant prompts were skipped), then retry. |
| `The user ... may not have permissions to connect to the compute instance ...` | Compute instance is assigned to another user or your account lacks permissions. | Sign in with the assigned/authorized Azure account or connect to a compute instance assigned to you. |
| `User ... cannot connect to the interactive job ... as it was submitted by ...` | Interactive job endpoints only allow the user who submitted the job. | Sign in with the job submitter's account or submit a new interactive job under your own account. |

### Proxy, firewall, WAF, and local network errors

| Error message, status, or code | Likely root cause | Recommended resolution |
| --- | --- | --- |
| `Your network proxy requires authentication (HTTP 407)` | Corporate HTTP proxy requires credentials; VS Code extensions cannot show an interactive proxy password prompt. | Configure `http.proxy` and `http.proxyAuthorization` (or approved proxy environment variables per org policy). See [Proxy Authentication Issue](https://github.com/microsoft/vscode-tools-for-ai/wiki/Proxy-Authentication-Issue). |
| `A network proxy, firewall, or Azure WAF returned an HTML error page instead of an Azure ML API response` (`PARSE_ERROR` / `Unexpected token '<'` with HTTP 403) | A corporate proxy, SSL-inspection gateway, captive portal, or Azure WAF intercepted an Azure ML API call and returned an HTML block/sign-in page instead of JSON. This is **not** a generic RBAC 403. | Verify VPN connection, corporate proxy/SSL-inspection allowlist for Azure ML endpoints, and workspace IP allowlist rules. Do not bypass TLS verification. |
| `Received HTTP 502 (Bad Gateway) from a network proxy or firewall before reaching Azure ML` (`UserProxyHttp502`) | Local/corporate proxy, VPN gateway, or firewall failed to reach the Azure ML compute endpoint. | Check VPN, corporate proxy configuration, and outbound firewall rules for `*.instances.azureml.ms` on TCP `443` (and `8884` or `8704`-`8710` for private endpoints). |
| `The outbound network connection was blocked locally (EACCES)` | Local endpoint firewall, antivirus/EDR, VPN client policy, or OS socket restriction blocked VS Code's outbound connection. | Review local firewall/antivirus/VPN policies and VS Code `http.proxy` settings with IT/network admin. |
| `Could not resolve the Azure ML endpoint hostname (DNS failure)` (`ENOTFOUND`, `EAI_AGAIN`, `ERR_NAME_NOT_RESOLVED`) | Client DNS cannot resolve the public or private endpoint hostname (often missing VPN or private DNS zone forwarding). | Run `Resolve-DnsName` / `nslookup` on the exact hostname from the Trace log. Connect to the workspace VPN/private network and verify private DNS forwarding. |
| `The remote endpoint could not be reached over the network` (`ETIMEDOUT`, `EHOSTUNREACH`, `ENETUNREACH`, `ECONNREFUSED`) | Missing VPN/peering route, firewall/NSG drop on the attempted TCP port, or target listener not running. | Test DNS + TCP from the client machine against the exact host and destination port in `[RemoteResolver] build connection to wss://...`. See [Troubleshoot private and public link connections](https://github.com/microsoft/vscode-tools-for-ai/wiki/Troubleshoot-private-and-public-link-connections). |
| Generic WebSocket failure or close code `1006` | Abnormal WebSocket closure without a close frame (proxy blocking `wss://` upgrades, firewall reset, agent crash, or browser hiding HTTP handshake status). | Check proxy/firewall WebSocket (`wss://`) support and agent health. On VS Code Web, inspect the browser DevTools **Network** tab for the actual WebSocket HTTP status code before assuming 403 or a closed port. |

### Route policy and endpoint selection errors

| Error message, status, or code | Likely root cause | Recommended resolution |
| --- | --- | --- |
| `Cannot connect: public network access is disabled and this workspace has no approved private endpoint.` | Workspace has `publicNetworkAccess: Disabled` and no `Succeeded` + `Approved` private endpoint (VNet alone is not sufficient). | Ask the workspace administrator to configure and approve a private endpoint. Retrying or editing `connectionRoute` will not bypass workspace policy. |
| `Cannot force the public route: public network access is disabled for this workspace.` | Launch URL passed `connectionRoute=public`, which workspace policy forbids. | Remove `connectionRoute=public` and connect via the approved private network/VPN. |
| `Cannot force the private route: no private endpoint is available for this target.` / `this target does not provide that endpoint` | Workspace lacks an approved private endpoint or the target does not expose the forced endpoint. | Verify private endpoint provisioning/approval in Azure ML, or remove the workspace from `azureML-Remote.forcePrivateWorkspaces` and remove `connectionRoute=private` from the launch URL, then reload. |
| `Unable to reach the remote server over HTTPS on any available endpoint (application port ...)` | Neither private nor public endpoint responded over HTTPS for the required application port. | Check VPN/private DNS and firewall/NSG rules for the logged application port (`8884` for private exec, `8704`-`8710` for private legacy, `443` for public). Never expose private application ports to the internet. |

### Compute instance, exec server, and gateway errors

| Error message, status, or code | Likely root cause | Recommended resolution |
| --- | --- | --- |
| `Azure ML gateway returned HTTP 502 (Bad Gateway) while reaching the compute instance` (`AzureMLProxyHttp502`) | Request reached Azure ML gateway, but the compute instance's Jupyter or local service is still starting or unhealthy. | Wait a moment and retry, verify Jupyter opens in Azure ML Studio, or restart the compute instance in Studio. |
| `The Exec Server probe failed on port 8884` | Private exec endpoint on port `8884` was unreachable or `vscode-agent.service` did not answer `challenge_issue`; extension falls back to legacy for 24 hours. | 1. Verify `vscode-agent.service` is `active (running)` and listening on `127.0.0.1:8884` on the compute instance.<br>2. For private links, allow TCP `8884` from approved client/VPN networks (not the internet).<br>3. After fixing, clear **Exec server fallback cache** and reconnect. Temporarily disabling `azureML-Remote.preferExecServer` forces legacy mode. |
| `Exec server startup timed out` (`stage=serve`, `ETIMEDOUT` after 5 minutes) | WebSocket + VSDA handshake succeeded, but `execServer.serve()` did not finish within 5 minutes (commonly compute outbound download stall, slow extension install, or low disk/memory). | Check compute outbound TCP `443` access to `update.code.visualstudio.com` / `vscode.download.prss.microsoft.com`, disk space (`df -h "$HOME" /tmp`), and `[server]` / `vscode-agent.service` logs on the compute instance. |
| `Exec server initialization failed` or `Exec server handshake failed` | Local VSDA WASM initialization or `challenge_issue` / `challenge_verify` failed. | Reload VS Code, ensure the extension and VS Code are up to date, and inspect redacted Trace logs for the exact `initialization`/`handshake` error. |
| `Compute instance "..." is in the "UserSetupFailed" / "Unusable" / "Failed" state` | Compute instance provisioning or user setup script failed in Azure ML. | Open the compute instance in Azure ML Studio: for `UserSetupFailed`, inspect setup script logs and fix/recreate; for `Unusable`/`Failed`, restart or recreate the compute instance. |
| `Stopped waiting for compute instance ... to start` (`startupTimeout`) | User chose to stop waiting after the compute instance took several minutes to start. | Check the compute instance status in Azure ML Studio and reconnect once it reaches `Running`. |
| `The remote compute does not have the required services to connect` (`TundraNotAvailableError`) | Required Azure ML gateway/Jupyter services are missing or not ready on the compute. | Restart the compute instance in Azure ML Studio, wait a few minutes for services to initialize, then click **Reload**. |
| `We have upgraded the Remote connection experience. Please restart your Compute instance...` (`Connection closed`) | Remote compute CLI/agent closed the connection unexpectedly or needs a compute restart to update. | Click **Restart and Connect** (or restart the compute instance in Studio) and reconnect. |
| `The Azure ML workspace, compute instance, or interactive job was not found` (`HTTP 404`) | Resource was deleted/renamed, ARM ID in stale recent window is outdated, or signed-in account cannot see it. | Verify the resource exists in Azure ML / Azure AI Studio, close the stale remote window, and reconnect freshly from Studio or the extension. |
| `Failed to connect to target. Make sure that it exists and is in a running state` (`HTTP 400`) | Target is not in a connectable state or request parameters are invalid. | Confirm the compute instance or job is `Running` in Studio and relaunch a fresh connection. |

### Legacy server installer, interactive jobs, and stale window errors

| Error message, status, or code | Likely root cause | Recommended resolution |
| --- | --- | --- |
| `Maximum retries exhausted. Could not install VS Code server / Azure ML websocket server on ...` | Compute instance cannot download server binaries (`update.code.visualstudio.com` / redirect CDNs), `curl`/`wget`/`tar` is missing, disk/permissions issue, or a stuck server process is blocking installation. | 1. Click **Kill VS Code server and retry** / **Kill websocket server and retry**, or run **Uninstall VS Code server on compute instance** from Command Palette.<br>2. Test compute outbound TCP `443` download and disk space per [Remote connection to Compute instance issues](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-connection-to-Compute-instance-issues). |
| `Timed out while establishing a WebSocket connection to the Jupyter Lab Terminal` (`ConnectTimeout`) | WebSocket (`wss://`) connection to Jupyter terminal timed out due to proxy/firewall blocking WebSockets or unhealthy Jupyter service. | Verify `wss://` is allowed through your proxy/firewall and test opening Jupyter Terminal directly in Azure ML Studio. |
| `Your connection was idle for some time, we need to reload the window` (`VsCodeServerNotFoundOnReconnectionError`) | Idle remote VS Code server stopped or was recycled on the compute instance. | Click **Continue** (or run **Developer: Reload Window**) to reconnect and restart the remote server. |
| `If you are opening from your VS Code history or just opened your VS Code, please close this remote connection` (`RemoteAuthorityError`) / `Unsupported legacy remote authority` | Window was reopened from an outdated VS Code history entry or incompatible older Azure ML extension version. | Click **Close Remote Connection**, update both **Azure Machine Learning** and **Azure Machine Learning - Remote** extensions, and reconnect from the extension or Studio. |
| `Failed to connect to environment` (`EnvironmentNotAvailableError`) | Target Azure AI Studio compute environment container is unavailable or stopped. | Open Azure AI Studio to verify the environment status and restart it before reconnecting. |
| Interactive job errors (`MissingVSCodeEndpoint`, `RunStatus`, `VSCodeEndpointStatus`, `ConnectTimeout`) | Interactive job is not `Running`, its VS Code endpoint is not registered/running yet, or Jupyter vs Common Runtime terminal failed. | Confirm the job was submitted with a VS Code endpoint and both the job and endpoint are `Running`. If Jupyter terminal is unavailable, check the `azureML - Remote.interactiveJobs.preferJupyterTerminal` setting. |
| Port forwarding warnings (`Ports to Forward must be an array...`, `Failed to forward port ...`) | Invalid port numbers in `azureML - Remote.portsToForward` (must be integers `1`-`65535`) or local port already in use (`EADDRINUSE`). | Fix `azureML - Remote.portsToForward` in User settings, free any conflicting local port on `127.0.0.1`, and run **Developer: Reload Window**. Note: port forwarding is Desktop-only. |

## 3. Built-in recovery commands and caches

### Clear cached data in global storage

Run **Azure ML - Remote: Clear cached data in global storage** from the Command Palette and select only the category matching your symptom, then reload the remote window:

| Cache category | What it stores | When to clear it |
| --- | --- | --- |
| **Subscription cache** | Cached Azure subscription metadata. | You recently gained access to a subscription/tenant or switched accounts and get `SubscriptionNotFound`. |
| **Remote session cache** | Pending remote session metadata (opened file path, telemetry). | Reconnecting opens an unexpected stale notebook/file context. |
| **Successful connection route cache** | 24-hour automatic private/public route preference per target/port. | You switched VPN/network and want fresh automatic private/public discovery. |
| **Exec server fallback cache** | 24-hour per-compute fallback to legacy after an exec failure. | You fixed `vscode-agent.service` or private port `8884` and want to retry exec immediately. |
| **Tenant sign-in prompt preferences** | `"Don't Show This Message Again"` / `"Always Skip Select Tenant"` choices. | You previously skipped tenant sign-in prompts and now need to sign into another tenant. |
| **Settings migration flag** | One-time flag marking legacy settings migration complete. | Rarely needed; only when troubleshooting migrated extension settings. |

### Other diagnostic and server recovery commands

- **Azure ML - Remote: Get diagnostic report for connection to compute instance** — runs remote checks on the compute instance (connectivity and environment checks).
- **Azure ML - Remote: Kill VS Code server on compute instance** — stops stuck `out/server-main` processes and clears the server `bin` folder (keeps remote user data).
- **Azure ML - Remote: Uninstall VS Code server on compute instance** — removes the entire remote VS Code server folder when a clean reinstall is needed.
- **Azure ML - Remote: Kill Azure ML websocket server on compute instance** — stops and cleans up the legacy Azure ML WebSocket relay process.

## 4. Desktop vs. VS Code Web (`vscode.dev`) differences

- **WebSocket error visibility:** In VS Code Web, browser security rules hide HTTP handshake status codes on failed WebSockets and surface generic close code `1006`. Open browser DevTools (**Network** tab -> filter `WS`) to check the real HTTP status (for example `401`, `403`, `407`, or `502`).
- **Sign-in popups:** Browser popup blockers can block Microsoft sign-in (`Could not open popup`). Allow popups for the site and reload.
- **Output channels:** Desktop logs appear under **View > Output > Azure ML - Remote**. On `vscode.dev`, check **Azure ML - Remote** / **Azure ML - Remote Web** and **vscode.dev** output channels.
- **Desktop-only features:** `azureML - Remote.portsToForward` and direct local TCP/PowerShell checks apply to Desktop VS Code, not VS Code Web.

## 5. Safety and redaction rules

Never recommend or perform these actions when troubleshooting:

- Do **not** disable firewalls, open port `8884` (or `8704`-`8710`) to the public internet, or enable public workspace access to bypass a private-network failure.
- Do **not** bypass TLS certificate validation (such as `curl -k` or disabling strict SSL).
- Do **not** change `vscode-agent.service` from loopback `127.0.0.1:8884` to `0.0.0.0`.
- Do **not** share access tokens, `Authorization` headers, cookies, `x-ms-proxy#Authorization#...` WebSocket subprotocols, or unredacted `/etc/environment*` / journal logs.
