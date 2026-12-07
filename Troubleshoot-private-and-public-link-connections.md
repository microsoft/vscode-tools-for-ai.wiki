# Troubleshoot private and public link connections

Use this guide when Azure Machine Learning - Remote selects an unexpected private or public connection, switches
links after a failure, or stops connecting after you change networks or VPN connections.
For server installation, agent health, and detailed connectivity tests, see
[Remote connection to Compute instance issues](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-connection-to-Compute-instance-issues).

These instructions describe the **Force Private Workspaces** setting and `connectionRoute` URL parameter in
**Azure Machine Learning - Remote 1.6.0**. Update the extension if the setting is unavailable.

## 1. Understand which link is being used

A workspace can offer both private and public endpoints. Having a private endpoint does **not** mean every
connection uses it. Check the URL of the actual connection attempt in the extension's output.

For compute-instance exec connections, these public-cloud examples illustrate the difference:

| Route | Example endpoint | Client TCP destination |
| --- | --- | --- |
| Private | `wss://<compute>.<region>.instances.azureml.ms:8884/nbip/v1.0/ws-tcp` | **8884** |
| Public | `wss://<compute>-8884.<region>.instances.azureml.ms/nbip/v1.0/ws-tcp` | **443**, not 8884 |

Use your logged hostname, not these placeholders. Other clouds and targets can use different hostnames.
Legacy connections can use a different application port: an explicit `:<port>` identifies the private endpoint;
the public endpoint encodes the application port in its hostname and uses HTTPS/WSS on TCP 443.
Do not replace an endpoint with the compute VM's IP address.

### How the extension chooses a route

The extension applies these rules when preparing a new connection:

1. **Workspace network policy limits the available routes.** Private routing requires an approved, successfully
   provisioned workspace private endpoint. A VNet configuration alone is not sufficient. Public routing is not
   permitted when workspace public network access is explicitly **Disabled**. The target must also provide the
   requested endpoint. If no permitted endpoint exists, the connection fails rather than bypassing policy.
2. **Force Private Workspaces takes precedence.** When both workspace routes are candidates, a matching workspace
   name forces private routing, even if the launch URL requests `connectionRoute=public`.
3. **A URL override applies next.** For an unlisted workspace, `connectionRoute=private` or `connectionRoute=public`
   selects that route, provided workspace policy and the target allow it.
4. **Otherwise, selection is automatic.** A sole permitted target endpoint is selected directly. If both endpoints
   are available, the extension can reuse a successful-route preference for up to 24 hours. Without one, it probes
   the private HTTPS origin for up to two seconds: a response prefers private; failure selects public for the next
   transport attempt. An automatic connection can try the other permitted route after a preflight or transport
   failure.

The public HTTPS origin is not probed for route selection: a public proxy or sign-in page can respond even when
the application is unavailable. A private HTTPS response also proves only reachability, not that the authenticated
WebSocket or agent works. An automatic route is cached only after a real transport connects successfully.
Workspace IP rules, authentication, and other access controls still apply even when public routing is a candidate.

If public access is disabled and an approved private endpoint exists, private routing is selected without needing
the workspace list. If public access is disabled and no approved private endpoint exists, there is no usable route.

## 2. Force private connections for selected workspaces

Use this option when you need connections to specific workspaces to stay private, including connections started
from extension commands rather than a URL.

1. In VS Code, open **Settings** and search for `azureML-Remote.forcePrivateWorkspaces`.
2. In **User** settings, add the workspace names under **Force Private Workspaces**. Alternatively, run
   **Preferences: Open User Settings (JSON)** and merge this property into your existing settings object:

   ```json
   {
       "azureML-Remote.forcePrivateWorkspaces": ["team-workspace", "private-workspace"]
   }
   ```

3. Connect to your approved VPN/private network, then run **Developer: Reload Window** in any affected remote
   window and reconnect. Changing the setting does not reroute an already prepared connection.
4. Check the output for `source=workspace-list` and `preference=private`, followed by a private selected route
   and the actual private connection URL.

Names match exactly, ignoring case and surrounding whitespace. Use **workspace names**, not resource IDs,
subscription IDs, partial names, or wildcards. The same name matches across subscriptions and resource groups.
The default list is empty; entries must be nonempty strings.

This is an application-level setting, not a setting to put in the remote project's `.vscode/settings.json`.
It is excluded from Settings Sync by default so clients on different networks can keep different lists.
It applies when the workspace has an approved private endpoint and public access is not explicitly disabled.
Without that private endpoint, the list cannot create a private route; workspace policy and any URL override
determine what is available instead.

**A forced private connection does not fall back to public if private connectivity fails.** It does not create
a private endpoint, configure DNS, or establish a VPN. Restore private-network connectivity rather than opening
public access as a workaround.

To restore automatic selection, remove the workspace name, remove any URL override, reload the remote window,
and reconnect.

## 3. Force a route by editing the launch URL

Edit the **VS Code launch/deep link**, not the workspace's Azure ML Studio page URL or the `wss://` endpoint in
the logs. Prefer editing an existing launch link so its resource ID and other parameters remain intact.

For a compute-instance link, append **one** of these query parameters:

```text
&connectionRoute=private
&connectionRoute=public
```

Examples, with `<encoded-compute-arm-id>` standing for the URL-encoded compute resource ID in your original link:

```text
vscode://ms-toolsai.vscode-ai-remote/computeInstance/remote?computeId=<encoded-compute-arm-id>&connectionRoute=private
vscode://ms-toolsai.vscode-ai-remote/computeInstance/remote?computeId=<encoded-compute-arm-id>&connectionRoute=public
```

Keep the original scheme, such as `vscode://` or `vscode-insiders://`, and preserve existing parameters such as
`computeId`, `remotePath`, and `activeFileFolderPath`. Add query parameters before any `#` fragment.
Use `&` when a query already exists; `?` starts a query. If `connectionRoute` is already present, **replace its
value instead of adding it again**. Values are lowercase `private` or `public`; invalid or repeated values are
rejected.

Open the modified link to start the connection. The preference is retained for reloads, reconnects, and recently
opened remote folders. To return to automatic routing, open a launch link with `connectionRoute` removed;
reopening a recent forced connection retains its original preference.

Important limits:

- To test public routing, first remove that workspace from **Force Private Workspaces** and reload the affected
  window. A matching list entry overrides `connectionRoute=public`.
- Forcing public fails when workspace public network access is disabled. Forcing private fails without an
  approved private endpoint or when the target does not expose a private endpoint.
- An explicitly forced route skips automatic route-cache selection and preflight probes. Authentication,
  actual connection handshakes, and server setup still run. It never tries the opposite network route.
- Exec-to-legacy fallback is separate from route selection. It can still occur on a forced connection, but both
  methods stay on the forced route. Forwarded ports retain that route too.

## 4. Capture and interpret the output

### Collect one connection attempt

1. Run **Developer: Set Log Level...** and choose **Trace** for **Azure ML - Remote** if offered, or set the global
   level to **Trace**.
2. Open **View > Output** and select **Azure ML - Remote**. The output includes an
   `Azure ML - Remote extension version:` entry.
3. Record the time and your VPN/network state, then reproduce once in a new connection or reloaded remote window.
   Read the output in the window where the attempt occurs. Keep the sequence from initial connection through
   failure or transport success, including any route recovery or legacy fallback.
4. Return the log level to **Info** after collecting the needed details.

### Read the decision, selected route, and actual endpoint together

For example, a workspace-list decision can produce this sequence. Hostnames below are placeholders:

```text
[Connection] Route decision source=workspace-list; candidates=private,public; preference=private.
[Connection] Forced private route; skipping route caches and preflight probes.
[Connection] Route selected: private; source=explicit.
[RemoteResolver] build connection to wss://<compute>.<region>.instances.azureml.ms:8884/nbip/v1.0/ws-tcp
```

This means the workspace list forced private routing. If you requested public in the launch URL, inspect the
list before diagnosing a public network failure.

| Log text or marker | What it tells you |
| --- | --- |
| `Route decision source=workspace-policy` | No list or URL override was applied. `candidates` lists policy candidates, not proven reachable endpoints. |
| `Route decision source=workspace-list` | A workspace-name match forced private routing. |
| `Route decision source=url` | The launch URL supplied the preference. |
| `Route selected: ...; source=explicit` | A forced route was selected. Use the earlier decision line to distinguish the list from the URL. |
| `source=workspace-policy/target-endpoint` | Only one permitted target endpoint was available; this is automatic, not an explicit override. |
| `Route selected: ...; source=cache` | A previous successful route was reused. It is not proof the current network still reaches it. |
| `Route selected: ...; source=probe` | Automatic discovery selected the initial route. |
| `Private HTTPS endpoint did not respond` or `[LinkProbe] HTTPS probe to ... errored:` | The private discovery request failed or exceeded its deadline. Check DNS, routing, VPN, TLS, and the logged port; this alone does not identify which failed. |
| `source=preflight-recovery` | An exec endpoint check failed and the other permitted route is being checked. |
| `source=transport-recovery` | The selected transport failed and the other permitted route is being attempted. This is a private/public route change. |
| `[RemoteResolver] build connection to ...` | The actual attempted transport URL. Use this hostname and destination port for network checks. Later recovery or legacy fallback can produce another URL. |
| `Exec endpoint preflight ... timed out` or `failed:` | The authenticated exec challenge did not complete successfully. A proxy response or WebSocket upgrade alone does not prove a healthy agent. |
| `Falling back to the legacy connection method` | The server connection method changed, not necessarily the private/public route. Check subsequent route and URL entries. |
| `Skipping exec server ... cached 24-hour legacy fallback` | An earlier exec failure is suppressing a new exec attempt. |
| `Reusing the prepared connection hub` | This window is reusing its prepared connection. Reload it to apply changed settings and repeat preparation. |

Look for `[Connection] Exec server connection established successfully` or
`[Connection] WebSocket connection established successfully`, and confirm that the remote workbench actually opens.
`Resolve succeeded`, successful Azure sign-in, or an HTTP response alone is not an end-to-end connection result.

### Map the evidence to the next check

| Symptom or error | Next check |
| --- | --- |
| Private is selected after you requested public | Look for `source=workspace-list`, remove the matching name only if public use is intended and permitted, then reload and relaunch the public link. |
| Public is selected while you expected private | Check the decision source, cached selection, private-probe failure, and recovery entries. Verify private endpoint approval, VPN, DNS, and the actual application port. Use the workspace list if the connection must never use public. |
| `Cannot force the public route: public network access is disabled for this workspace.` | Use the approved private path. A URL parameter cannot override this policy. |
| `Cannot connect: public network access is disabled and this workspace has no approved private endpoint.` | Ask the workspace administrator to resolve the network configuration. No route is permitted; repeatedly retrying or editing the URL will not fix it. |
| `Cannot force the private route` or `this target does not provide ... endpoint` | Check workspace private endpoint approval/provisioning and whether the specific target exposes the requested endpoint. |
| DNS lookup failure, TCP timeout, `ETIMEDOUT`, or `ECONNREFUSED` | Test the exact logged host and port from the client. Check private DNS, VPN/routes, firewall/NSG rules, and the destination service. A timeout alone does not prove a firewall block. |
| TLS/certificate error | Check system time, certificate trust, and approved proxy/TLS inspection settings. Do not disable certificate validation. |
| HTTP 401/403 or Jupyter terminal access denied | Verify the Azure account, tenant, compute permissions, workspace network/IP restrictions, and Jupyter access from Studio. This is not automatically a wrong-route problem. |
| Generic WebSocket failure or close code 1006 | Check proxy WebSocket support, network/security logs, and agent health. Browser WebSocket errors may hide the HTTP handshake status; do not infer a 403 or closed port without evidence. |
| Exec fails but legacy connects | Check exec-agent health and private TCP 8884 if that was the attempted route. Legacy success does not prove exec works. Use the linked compute-instance guide for agent checks. |
| Server download/install failure after connecting | Check compute-side outbound access, disk space, and installation logs using the compute-instance guide. Forcing a different client route does not repair compute storage or downloads. |

### Test the logged destination from the client

Run these checks on the computer running VS Code or the browser, not only inside the compute instance.
For Windows PowerShell, replace the placeholders using the **same attempted URL**:

```powershell
Resolve-DnsName "<hostname-from-log>"
Test-NetConnection -ComputerName "<hostname-from-log>" -Port <destination-tcp-port> -InformationLevel Detailed
```

For a private exec URL, the port is **8884**. For a public exec URL containing `-8884` in the hostname,
the destination port is **443**. For a private legacy URL, use its actual explicit port instead.
Have your administrator confirm the expected DNS result and the VPN/private route. A failed ping does not mean
TCP failed, and successful TCP does not prove authentication or WebSocket support.

For private connections, allow only the approved client/VPN source networks through the relevant firewall/NSG
path. For public connections, verify allowed HTTPS/WSS access, workspace IP restrictions, and any approved proxy.
Do not expose port 8884 to the internet, disable security controls, or change the managed agent's loopback binding.
The client still needs sign-in/management access and the compute still needs outbound download access.

See the
[compute-instance troubleshooting guide](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-connection-to-Compute-instance-issues)
for Linux/macOS, TLS, authenticated WebSocket, and agent checks, and the
[Azure ML network requirements](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall#scenario-visual-studio-code)
for approved network dependencies.

## 5. Reset the relevant cache and retry

Run **Azure ML - Remote: Clear cached data in global storage** and select only the relevant category:

| Category | Use it when |
| --- | --- |
| **Successful connection route cache** | You want fresh automatic private/public route discovery after a network change. Successful-route preferences last up to 24 hours. Explicitly forced routes already bypass this cache. |
| **Exec server fallback cache** | You fixed the exec service/network and want to retry exec before its separate 24-hour fallback expires. |

After clearing, reload the affected remote window or start a new connection so it does not reuse a prepared hub.
Check the output for a fresh route decision and the expected attempted URL.
**Prefer Exec Server** (`azureML-Remote.preferExecServer`) must be enabled to retry exec. It selects a server
connection method, not private versus public routing. Older instructions may refer to the former
`azureML-Remote.useExecServer` setting.

For all global storage cache categories (including **Subscription cache**, **Remote session cache**, and **Tenant sign-in prompt preferences**) and a complete error-message reference, see
[Remote Error Reference and Diagnostic Guide](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-error-reference-and-diagnostic-guide).

## 6. Share a safe diagnostic report

If the problem persists, use your approved support channel or
[report an issue](https://github.com/microsoft/vscode-tools-for-ai/issues). Include:

- VS Code and Azure ML - Remote versions, desktop/browser, OS, attempt time with timezone, and VPN/network state.
- Expected versus actual route, whether the workspace is in **Force Private Workspaces**, any `connectionRoute`
  preference, public-network-access state, and private endpoint approval/provisioning state.
- Redacted output covering the route decision, selected route, actual endpoint/port, first relevant failure,
  any recovery/fallback, and the result of client DNS/TCP checks.

Do not post access tokens, Authorization headers, cookies, WebSocket authentication subprotocols, or unredacted
agent/environment logs. Redact workspace/resource IDs, usernames, IP addresses, and hostnames according to your
organization's policy, while retaining route/port structure such as `:8884` versus `-8884` and relevant error codes.
