# Troubleshoot remote connections to an Azure Machine Learning compute instance

Use this guide when Visual Studio Code cannot connect to an Azure Machine Learning compute instance. The tests below check the two network paths required by the Azure Machine Learning - Remote extension:

1. **Outbound connectivity:** The compute instance must be able to download the Visual Studio Code server.
2. **Inbound connectivity:** Your local machine must be able to establish a WebSocket connection to the compute instance through the Azure Machine Learning endpoint.

> [!TIP]
> If the extension switches between private and public links or selects an unexpected route, see
> [Troubleshoot private and public link connections](https://github.com/microsoft/vscode-tools-for-ai/wiki/Troubleshoot-private-and-public-link-connections).
> For a quick error-message-to-root-cause table and log-stage map across all Azure ML - Remote errors, see
> [Remote Error Reference and Diagnostic Guide](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-error-reference-and-diagnostic-guide).

Before running the tests, verify that your network security groups (NSGs) and firewalls meet the [Azure Machine Learning network requirements](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?tabs=ipaddress%2Cpublic). Pay particular attention to the [Visual Studio Code scenario](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2&tabs=ipaddress%2Cpublic#scenario-visual-studio-code).

> [!IMPORTANT]
> Current Azure ML - Remote versions enable `azureML-Remote.preferExecServer` (formerly `azureML-Remote.useExecServer`) by default. For that mode, use
> [Exec-server connections on port 8884](#exec-server-connections-on-port-8884), including the existing-service
> WebSocket test. The later legacy/temporary-echo-server examples are not port-8884 exec tests.

## Test outbound connectivity from the compute instance

The extension downloads the Visual Studio Code server from `update.code.visualstudio.com`. Run one of the following commands in a terminal on the compute instance:

```bash
wget --connect-timeout=7 --dns-timeout=7 -O vscode-server.tar.gz -v -d \
  https://update.code.visualstudio.com/commit:8b3775030ed1a69b13e4f4c628c612102e30a681/server-linux-x64/stable
```

```bash
curl --connect-timeout 7 -L -v \
  https://update.code.visualstudio.com/commit:8b3775030ed1a69b13e4f4c628c612102e30a681/server-linux-x64/stable \
  --output vscode-server.tar.gz \
  --write-out "%{http_code}\n"
```

The test succeeds when the download completes and returns an HTTP success status.

If the test fails, work with your network administrator:

1. Record the failed hostname, port, failure stage (DNS, TCP, TLS, or HTTP), and UTC time from the output. The `-L` option follows redirects, so a blocked destination might be a download CDN rather than `update.code.visualstudio.com`.
2. Check the compute subnet's outbound NSG rules, routes, firewall rules, and any configured proxy. Allow HTTPS on TCP port `443` to the required server-download hosts in the [Visual Studio Code scenario](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2#scenario-visual-studio-code), including `update.code.visualstudio.com` and `vscode.download.prss.microsoft.com`. Use firewall logs to identify any additional required redirect destinations.
3. Apply only the approved, scoped rule changes, then rerun the same download command from the compute instance. A successful download on your local machine does not verify the compute instance's outbound access.

Do not disable the firewall or bypass certificate validation to make the test pass.

## Exec-server connections on port 8884

When `azureML-Remote.preferExecServer` (formerly `azureML-Remote.useExecServer`) is `true`, compute-instance connections use exec-server application port
**8884**. Authentication, a healthy agent, and a reachable endpoint are separate requirements. A successful sign-in
or an `active` unit alone does not establish that the remote workbench can open.

> [!IMPORTANT]
> "Only port 8884 is open" can describe the **client-to-compute private application path**, not all Azure access.
> The client still needs approved HTTPS access for Microsoft Entra sign-in and Azure management. The compute needs
> outbound HTTPS for CLI/server downloads and required extensions. Opening inbound 8884 does not replace those
> outbound dependencies.

### Check the managed service on the compute instance

Run these commands in the **compute instance's terminal**, not on the local client:

```bash
systemctl is-active vscode-agent.service
systemctl status --no-pager --full vscode-agent.service
systemctl show vscode-agent.service \
  -p ActiveState -p SubState -p Result -p ExecMainStatus -p MainPID
sudo journalctl -u vscode-agent.service --since "30 minutes ago" --no-pager -n 100
ss -ltnp 'sport = :8884'
```

An expected healthy state is `active (running)`, a live main process, and a listener on **127.0.0.1:8884**.
The managed setup starts a command similar to:

```text
code command-shell --cli-data-dir <agent-directory>/cli --on-port=8884 --on-host=127.0.0.1
```

The loopback binding is intentional: the local agent is reached through the authenticated Azure ML endpoint.
**Do not change it to `0.0.0.0`, expose a raw unauthenticated listener, or substitute the VM's IP address for the
endpoint from the extension's Trace log.**

`Loaded: ... disabled` describes automatic unit enablement; it does not mean an `active (running)` service is
disabled now. Do not enable the unit just to change that label. A journal-rotation warning means older logs are
unavailable, not that the service failed. Read the current journal and `$HOME/vscode-agent/cli.log` locally.

If the service is inactive, correct the underlying failure first. An authorized administrator can then run
`sudo systemctl start vscode-agent.service`. Coordinate restarts of a running agent with users because they can
terminate remote sessions. If the unit/setup script is missing, ask the compute administrator or Azure ML support
to restore the managed component rather than replacing it with an unrelated server.

> [!CAUTION]
> The supplied setup script can log environment values and token-related fields. Do not share unredacted journals,
> CLI logs, `/etc/environment`, `/etc/environment.sso`, access tokens, or WebSocket authentication subprotocols.
> Collect only redacted error lines and timestamps.

### Identify installation and startup blockers

The supplied unit runs as `azureuser`, reads `/etc/environment` and `/etc/environment.sso`, and starts
`/mnt/batch/tasks/startup/wd/vscode-cli-setup-script.sh`. Diagnose with that user's home, permissions, and systemd
environment in mind; success in an interactive Conda shell does not establish that the service can run.

| Blocker                                                      | How to identify it                                                                                                                                                                                                     | Resolution                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Missing script, environment file, user, or working directory | Inspect `systemctl cat vscode-agent.service` and the journal for a missing file, failed environment load, `CHDIR`, or user error. `bash -n /mnt/batch/tasks/startup/wd/vscode-cli-setup-script.sh` checks syntax only. | Have the administrator restore the managed files/user/directory. Systemd must be able to read the environment files; the service user must be able to traverse the working directory and read the script. Do not copy credentials into a replacement script. |
| DNS, outbound firewall, routing, proxy, or TLS failure       | Run the bounded download-host probe below from the compute. Inspect each redirect destination and the service's proxy configuration locally without printing credentials.                                              | Allow compute outbound TCP 443 to required download hosts and redirects. Correct DNS, routes, approved proxy settings, and enterprise CA trust. Do not bypass certificate checks.                                                                            |
| Full disk, exhausted inodes, or quota                        | Run `df -h "$HOME" /tmp`, `df -i "$HOME" /tmp`, and, where supported, `quota -s`. Look for disk/quota errors during download or extraction.                                                                            | Free only known disposable files with the owner's approval or expand storage/quota. Do not delete the live agent directory or active server installs as a first step.                                                                                        |
| Permission denied, read-only storage, or `noexec`            | Check `id`, `namei -l "$HOME/vscode-agent/code"`, `test -w "$HOME/vscode-agent"`, `test -x "$HOME/vscode-agent/code"`, and `findmnt -T "$HOME/vscode-agent" -o TARGET,OPTIONS`.                                        | Restore intended ownership and narrow permissions or use an administrator-approved writable, executable filesystem. Do not use `chmod 777`, broad recursive ownership changes, or disable mount protections.                                                 |
| Missing tool, unsupported architecture, or unusable CLI      | Check `uname -m`, `getconf LONG_BIT`, and `command -v bash date getconf uname mkdir tar curl wget`. If present, run `"$HOME/vscode-agent/code" --version` locally.                                                     | Install missing tools through the approved OS/image process and use the matching architecture. At least one of `wget` or `curl` is needed, not both. A corrupt archive or an executable that cannot run needs repair, not another firewall rule.             |
| Port already occupied                                        | Run `sudo ss -ltnp 'sport = :8884'` and identify the owner. The supplied script reports exit code 31.                                                                                                                  | An existing managed agent may already own the port. Do not start a second listener or kill an unidentified process; have the administrator reconcile duplicate startup attempts.                                                                             |
| Process exits, is killed, or never becomes ready             | Inspect `Result`, `ExecMainStatus`, the journal, and `cli.log`. Have the administrator inspect kernel/OOM logs if memory pressure is suspected.                                                                        | Resolve the reported binary, permissions, storage, resource, or dependency failure. The script waits about 15 seconds for a `Listening on` line; an active unit alone is not an application readiness test.                                                  |

For an x64 compute, this read-only network probe follows the setup script's download redirects:

```bash
curl --head --location --connect-timeout 10 --max-time 30 \
  'https://code.visualstudio.com/sha/download?build=stable&os=cli-alpine-x64'
```

Use the platform selected for the compute's architecture. The supplied script selects `cli-alpine-x64`,
`cli-alpine-arm64`, or `cli-linux-armhf`. A successful HEAD request verifies only that request's network/TLS/HTTP
path, not that an archive can be downloaded, written, extracted, or executed. If HEAD is rejected, an administrator
can use a bounded normal download to a new disposable file and check the archive without executing it.

The initial host is `code.visualstudio.com`; redirects and later server installation can require
`update.code.visualstudio.com`, `vscode.download.prss.microsoft.com`, and other hosts in the
[VS Code network requirements](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2#scenario-visual-studio-code).
Correlate the failure with firewall logs. The supplied script's curl fallback uses `-k`;
**do not copy that certificate-validation bypass into diagnostic commands**. Fix the trust chain instead.

| Setup-script marker | Meaning in the supplied script                                                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `exitCode==25==`    | Cannot enter/create the agent directory.                                                                                                                                 |
| `exitCode==26==`    | Unsupported architecture.                                                                                                                                                |
| `exitCode==27==`    | Neither download attempt succeeds, including missing download tools. This also occurs if both installed downloaders fail; it does not necessarily mean tools are absent. |
| `exitCode==28==`    | Caller-side download failure path; the supplied downloader normally exits with 27 before reaching this path.                                                             |
| `exitCode==29==`    | `tar` is unavailable.                                                                                                                                                    |
| `exitCode==30==`    | Archive extraction failed.                                                                                                                                               |
| `exitCode==31==`    | Port 8884 is occupied.                                                                                                                                                   |
| `exitCode==32==`    | The agent exited or did not report readiness within the startup check.                                                                                                   |

The unit uses `TimeoutStartSec=0`, the downloads have no explicit overall deadline, and a failed CLI `--version`
check recursively retries extraction. A unit stuck in `activating` is not proof of progress: inspect the last log
message for a stalled download or repeated sanity checks. Report persistent loops to the managed-image owner rather
than repeatedly restarting or modifying the startup script without review.

### Configure the correct firewall path

Use the endpoint and destination port from the **same exec connection attempt**:

| Path                                  | Example WebSocket endpoint                                            | Client TCP destination |
| ------------------------------------- | --------------------------------------------------------------------- | ---------------------- |
| Private endpoint, exec server         | `wss://<compute>.<region>.instances.azureml.ms:8884/nbip/v1.0/ws-tcp` | **8884**               |
| Approved public endpoint, exec server | `wss://<compute>-8884.<region>.instances.azureml.ms/nbip/v1.0/ws-tcp` | **443**, not 8884      |

These are public-cloud examples, not hostname templates for every cloud or deployment; use the actual Trace URL.
The `-8884` suffix in a public hostname does not change its HTTPS port from 443.

For private connections, use the approved VPN, ExpressRoute, or peered route to the workspace network. Have the
administrator verify private DNS, client outbound policy, VPN routes, intervening firewalls, and applicable NSGs.
Allow **TCP 8884 only from approved client/VPN source networks to the intended private endpoint path**, including
TLS and WebSocket upgrades. For Azure Firewall, nonstandard ports such as 8884 need the appropriate network rules;
a rule for HTTPS on 443 does not cover 8884.

Do not open 8884 to the internet, enable public workspace access to bypass private routing, disable firewalls, or
change the agent's loopback binding. A firewall allow rule cannot repair missing routes, incorrect DNS, an inactive
agent, or an authentication failure.

### Test exec when only application port 8884 is open

These checks use the **existing exec service on 8884**. They need no port 8705, temporary echo server, `websocat`,
or new client download. Do not stop the agent or bind a test server to its occupied port.

Enable `azureML-Remote.preferExecServer` (formerly `azureML-Remote.useExecServer`) and open a new connection. Before reproducing, run **Developer: Set Log
Level...** and select global **Trace**. Then open **View > Output > Azure ML - Remote** and find
`[RemoteResolver] build connection to wss://...`. Do not copy an endpoint from a later legacy-fallback attempt.
If the output says exec is being skipped because of its fallback cache, clear only **Exec server fallback cache**
using **Azure ML - Remote: Clear cached data in global storage**, then open a new connection to retry before expiry.

#### DNS, TCP, and TLS on the client

On the Windows machine running VS Code, substitute the private hostname from that Trace entry:

```powershell
$EndpointHost = "<compute>.<region>.instances.azureml.ms"
Resolve-DnsName $EndpointHost
Test-NetConnection -ComputerName $EndpointHost -Port 8884 -InformationLevel Detailed
```

On a Linux or macOS client:

```bash
ENDPOINT_HOST="<compute>.<region>.instances.azureml.ms"
nslookup "$ENDPOINT_HOST"
nc -vz -w 10 "$ENDPOINT_HOST" 8884
```

Confirm the expected private DNS address and `TcpTestSucceeded: True` or a successful `nc` result. Ignore a failed
ping if TCP succeeds. These are direct TCP tests; if VS Code uses an approved proxy, have the administrator check
that route too. TCP success does not prove TLS, authentication, or WebSocket support.

For a bounded, unauthenticated TLS/HTTP probe on the **same port**, run this command; use `curl.exe` in Windows
PowerShell to avoid its `curl` alias:

```bash
curl --head --connect-timeout 10 --max-time 20 \
  'https://<compute>.<region>.instances.azureml.ms:8884/'
```

Any HTTP response, even 401, 403, or 404, shows that this probe reached an HTTPS responder. It does not prove the
agent is healthy or that an authenticated WebSocket upgrade works. Do not use `-k` to hide a TLS failure.

#### Authenticated WebSocket upgrade on 8884

Use **PowerShell 7** on Windows, Linux, or macOS. This test uses the built-in .NET WebSocket client, the real
`/nbip/v1.0/ws-tcp` route, and the extension's authentication-subprotocol format. It sends no exec commands and
starts no server.

Use an existing, approved Azure CLI installation and run `az login --tenant <tenant-id>` separately if necessary,
with the same authorized user, tenant, subscription, and cloud as VS Code. `azd auth login` does not sign in `az`.
HTTPS access for token acquisition is still required, independently of the private application port being tested.
Replace both placeholders below, using the exact private hostname/path from Trace and keeping **`:8884`**:

```powershell
$ErrorActionPreference = "Stop"
$SubscriptionId = "<subscription-id>"
$WebSocketUri = [Uri]"wss://<compute>.<region>.instances.azureml.ms:8884/nbip/v1.0/ws-tcp"
if ($WebSocketUri.Scheme -ne "wss" -or $WebSocketUri.Port -ne 8884 -or
    $WebSocketUri.AbsolutePath -ne "/nbip/v1.0/ws-tcp") {
    throw "Use the logged private exec endpoint with wss, port 8884, and /nbip/v1.0/ws-tcp."
}
if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
    throw "Azure CLI is required. Install it through your approved process."
}

$AccessToken = az account get-access-token --subscription $SubscriptionId `
    --query accessToken --output tsv --only-show-errors
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($AccessToken)) {
    throw "Token acquisition failed. Check az login, tenant, subscription, cloud, and HTTPS access."
}

$Client = [System.Net.WebSockets.ClientWebSocket]::new()
$Deadline = [System.Threading.CancellationTokenSource]::new([TimeSpan]::FromSeconds(15))
try {
    $Client.Options.AddSubProtocol("x-ms-proxy#Authorization#Bearer%20${AccessToken}")
    $Client.ConnectAsync($WebSocketUri, $Deadline.Token).GetAwaiter().GetResult()
    if ($Client.State -ne [System.Net.WebSockets.WebSocketState]::Open) {
        throw "The WebSocket did not reach Open state."
    }
    Write-Host "PASS: TLS and the authenticated WebSocket upgrade succeeded on port 8884."
}
catch {
    $FailureType = $_.Exception.GetBaseException().GetType().Name
    throw "WebSocket probe failed ($FailureType). Inspect TLS, upgrade policy, authentication, and agent logs locally."
}
finally {
    $Client.Abort()
    $Client.Dispose()
    $Deadline.Dispose()
    $AccessToken = $null
}
```

Do not print the token or subprotocol, enable verbose token logging, or share unredacted exceptions/headers.
The probe deliberately closes its socket. A successful upgrade tests that route's TLS, authentication, and
WebSocket handshake; it does **not** perform VSDA verification or the exec `serve` RPC, download the matching
VS Code server, or prove that a remote workbench opens. Do not send echo messages to this binary-protocol endpoint.

| Result                                         | Next action                                                                                                                                                            |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Private DNS is wrong or TCP times out          | Correct DNS, VPN/peering routes, and scoped port-8884 rules. Correlate source/destination addresses and UTC time with firewall logs.                                   |
| TCP works but TLS fails                        | Check certificate trust, hostname/SNI, TLS inspection, and the endpoint route; do not bypass certificate validation.                                                   |
| HTTPS responds but the WebSocket upgrade fails | Check the current token, correct tenant/cloud/user access, WebSocket/subprotocol handling, and agent/reverse-proxy logs. HTTP 401/403 is not proof of a blocked port.  |
| WebSocket succeeds but VS Code still fails     | Check VSDA `initialization`/`handshake` errors, `Exec server startup timed out` (5-minute `serve` timeout), agent `[server]` / `serverlog` output, compute outbound download dependencies, disk/permissions, and matching client/server builds. Collect a fresh redacted Trace log. |

If exec is disabled or falls back to legacy, the application port and tests differ. Opening 8884 alone does not
enable legacy fallback. Restore the previous VS Code log level, normally **Info**, when diagnostics are complete.

## Check DNS and TCP connectivity from your local machine

This section describes the **legacy connection path**, when exec is disabled or fallback has selected legacy.
For exec connections, use the [port-8884 checks above](#test-exec-when-only-application-port-8884-is-open).

Run these checks on the **same machine that runs VS Code**, using the same VPN and network connection. DNS or TCP results from a different machine might not describe the failing client's connection.

### 1. Enable Trace logging and identify the endpoint

The WebSocket connection URL is logged at **Trace** level. Enable **global Trace logging before starting the Azure ML connection**; the default log level might not show the URL. On a first launch, **Azure ML - Remote** might not appear in the log-level picker because the extension has not activated or produced output yet. You do not need to find that channel to enable global logging.

1. In the local VS Code window, open the Command Palette (**Cmd+Shift+P** on macOS or **Ctrl+Shift+P** on Windows/Linux) and run **Developer: Set Log Level...**.
2. Select **Trace** directly in the top-level **All** section of the picker.
3. Start the Azure ML remote connection and reproduce the failure. If the process opens or reloads a VS Code window, verify the global log level is **Trace** in the window making the connection, then retry if necessary. Enabling Trace does not add URL details to earlier log entries.
4. Open **View > Output**, select **Azure ML - Remote** from the channel dropdown after the connection attempt activates the extension, and search the new entries for `wss://`, especially a line beginning `[RemoteResolver] build connection to`. Copy the URL for the failing connection attempt and note its timestamp.

This temporarily increases logging across VS Code channels for the diagnostic session. Without setting a new default, the change does not persist after you fully quit VS Code and restart it; closing only one window might leave VS Code running. You can also restore the previous global level, normally **Info**, through the same command as soon as you finish collecting logs.

If no WebSocket URL appears after reproducing at Trace level, the connection might have failed before transport setup. Collect the preceding Trace errors for support rather than guessing a hostname or port.

**For the legacy path, the documented VS Code application-port range is `8704`-`8710`.** Use the port in the current attempt's Trace log. It can change on a later connection.

The extension supports two endpoint formats. Replace `<application-port>` below with the port selected for that attempt:

| Connection path  | WebSocket URL format                                                                              | Hostname for DNS/TCP checks                                                | TCP destination port                 |
| ---------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------ |
| Private endpoint | `wss://<compute-instance-name>.<region>.instances.azureml.ms:<application-port>/nbip/v1.0/ws-tcp` | `<compute-instance-name>.<region>.instances.azureml.ms`                    | `<application-port>` (`8704`-`8710`) |
| Public endpoint  | `wss://<compute-instance-name>-<application-port>.<region>.instances.azureml.ms/nbip/v1.0/ws-tcp` | `<compute-instance-name>-<application-port>.<region>.instances.azureml.ms` | `443`                                |

The `-<application-port>` suffix in the public hostname selects the remote application port; it does **not** change the client's TCP destination port from `443` to that application port. For example, a public hostname containing `-8705` is still reached on TCP `443`. These are distinct connection paths, not interchangeable spellings of one address. The extension can try different paths on separate attempts, so compare log entries from the same attempt.

For a private endpoint, first connect to the workspace VNet through your organization's VPN, ExpressRoute, or another approved private route. Do not enable public workspace access or switch to the public hostname just to bypass a private-network failure.

### 2. Resolve the hostname and test the TCP port

Replace the placeholders before running either example. These examples use a **private endpoint** with the sample application port `8705`; replace `8705` with the actual port from your current Trace log. For a public endpoint, set the hostname to `<compute-instance-name>-<application-port>.<region>.instances.azureml.ms`, using the logged application port in the hostname, and set the TCP port to `443`.

#### macOS or Linux

```bash
ENDPOINT_HOST="<compute-instance-name>.<region>.instances.azureml.ms"
# Example only: replace with the application port from your current Trace log.
ENDPOINT_PORT=8705

nslookup "$ENDPOINT_HOST"
nc -vz -w 10 "$ENDPOINT_HOST" "$ENDPOINT_PORT"
```

If `nslookup` or `nc` is unavailable, use your organization's approved DNS/TCP diagnostic tools.

#### Windows PowerShell

```powershell
$EndpointHost = "<compute-instance-name>.<region>.instances.azureml.ms"
# Example only: replace with the application port from your current Trace log.
$EndpointPort = 8705

nslookup $EndpointHost
Test-NetConnection -ComputerName $EndpointHost -Port $EndpointPort -InformationLevel Detailed
```

Use `TcpTestSucceeded`, not the ping result, to interpret `Test-NetConnection`. ICMP can be blocked even when the TCP connection works.

| Result                                                           | What to check next                                                                                                                                                                                                                                                                                                                            |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DNS lookup fails, or resolves to an unexpected address           | Check the client's DNS server, VPN DNS configuration, and private DNS forwarding. For a private connection, confirm with your administrator that the address matches the workspace private endpoint. See [Configure a private endpoint](https://learn.microsoft.com/azure/machine-learning/how-to-configure-private-link?view=azureml-api-2). |
| DNS succeeds, but TCP times out or `TcpTestSucceeded` is `False` | Check VPN/VNet routing, client and network firewall rules, applicable NSGs, and whether the target service is listening. DNS resolution alone does not prove network reachability.                                                                                                                                                            |
| TCP reports connection refused                                   | Verify the target service and port. An inactive listener or an actively rejecting network device can cause this result; it is not proof of a firewall block.                                                                                                                                                                                  |
| `nc` reports success or `TcpTestSucceeded` is `True`             | The TCP handshake works. Continue with the authenticated WebSocket test below; TCP success does not verify TLS, WebSocket upgrades, authentication, or the VS Code server.                                                                                                                                                                    |

These commands test **direct TCP connectivity**, not an HTTP proxy connection. If your organization requires a proxy, have your administrator verify the route used by VS Code as well; a failed direct probe alone does not prove that the proxied connection is blocked.

### 3. Adjust network rules and retest

If a check fails, use this sequence with your network administrator rather than opening broad access:

1. Record the client source address or VPN subnet, destination hostname and resolved address, TCP destination port, UTC test time, and command output. Correlate these details with firewall and VPN logs to locate the failing hop.
2. Correct DNS or routing first if the client cannot resolve or route to the expected endpoint. A firewall allow rule cannot repair a missing VPN route or incorrect private DNS configuration.
3. For the private path, review client outbound rules, VPN policy, intervening firewalls, and NSGs that apply to the path to the workspace private endpoint. The [documented VS Code application-port range is TCP `8704`-`8710`](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2#scenario-visual-studio-code). Verify the port in the failing Trace log first, and allow the documented range on the required path for normal use because the server can select a different available port. Allowing only TCP `443`, or only the sample port `8705`, does not cover this dynamic private-endpoint connection.
4. For an approved public connection, verify client/proxy outbound access to the logged public hostname on TCP `443`, including TLS and WebSocket upgrades. Account for the application-port suffix changing within `8704`-`8710` on later connections. Do not open client-to-compute application ports solely because a port suffix appears in the public hostname. For Azure Firewall, follow the [application-rule versus network-rule guidance](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2#scenario-third-party-firewall-or-azure-firewall-without-service-tags): HTTP/S ports use application rules, while other ports use network rules.
5. Apply the smallest approved change for the required source, destination, protocol, and ports. Do not disable firewalls, add unrestricted internet-to-compute inbound access, publish a private endpoint, or bypass TLS certificate checks. If a proxy or TLS-inspection device blocks the WebSocket upgrade, have your administrator review its policy.
6. Rerun the **same DNS and TCP commands from the same client** after each change, and compare the results and firewall logs. If the target listener's status is unknown, start the temporary listener in the WebSocket test below and repeat the checks using that test's hostname and port before concluding that more firewall access is needed.

Successful access to Azure ML studio on port `443` does not establish that the separate private application port is reachable.

## Test inbound WebSocket connectivity

This temporary-listener test is for **legacy diagnostics**, not the exec service. If only private application port
8884 is open, use the [authenticated exec test above](#authenticated-websocket-upgrade-on-8884) instead.
Do not stop the managed agent or replace its listener with an echo server.

The Azure Machine Learning - Remote extension uses WebSockets to communicate between your local Visual Studio Code client and the compute instance. This test starts a temporary WebSocket server on the compute instance and connects to it from your local machine.

Unlike VS Code's dynamically selected application port, the temporary listener uses a port you choose explicitly. The commands below use `8705` only as a sample test port. Use the same chosen port for the listener and both client scripts; it does not establish which port VS Code will select.

### 1. Start a WebSocket server on the compute instance

1. Open the compute instance terminal in Azure Machine Learning studio.
2. Download the latest stable x64 Linux build of `websocat`:

    ```bash
    cd ~
    curl -fL --retry 3 \
      https://github.com/vi/websocat/releases/latest/download/websocat.x86_64-unknown-linux-musl \
      --output websocat
    chmod +x websocat
    ```

    The `releases/latest` URL follows the latest stable release instead of pinning an alpha version. For an Arm64 compute instance, replace the asset name with `websocat.aarch64-unknown-linux-musl`. You can also select an asset manually from the [websocat releases page](https://github.com/vi/websocat/releases).

    If your firewall blocks the download, download the binary on your local machine and upload it through **Azure Machine Learning studio > Authoring > Notebooks > Add files > Upload files**.

3. Start the WebSocket server on an available test port in `8704`-`8710`, using `8705` as the example:

    ```bash
    ./websocat -s 8705
    ```

    Keep this terminal open. If port `8705` is already in use, try another available port in the documented `8704`-`8710` range, such as `8704` or `8706`, and use the same application port in the local connection command. For the private path, also update the TCP diagnostic port; for the public path, update the port suffix in the hostname and keep the TCP diagnostic port at `443`.

### 2. Connect from your local machine

Install the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), then run the script for your local operating system. Each script:

- Signs in with `az login` when required.
- Selects the requested subscription when one is provided.
- Gets an access token without printing it.
- Downloads the latest stable `websocat` release.
- Builds the correct WebSocket URL for a public or private endpoint.

> [!IMPORTANT]
> `az` and `azd` maintain separate authentication sessions. Because these scripts call `az account get-access-token`, authenticate with `az login`, not `azd auth login`. For authentication options, tenant selection, and current multifactor authentication requirements, see [Sign in with Azure CLI](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively) and the [`az account get-access-token` reference](https://learn.microsoft.com/cli/azure/account#az-account-get-access-token).

For a private endpoint, first connect your local machine to the workspace virtual network, for example through your organization's VPN or ExpressRoute connection.

#### Linux (Bash)

Copy the following script to a Bash terminal. Set the four required values at the beginning, including `PORT` to the port chosen for the temporary listener. Set `PRIVATE_ENDPOINT=true` only when the workspace uses a private endpoint.

```bash
set -euo pipefail

# Required settings
COMPUTE_INSTANCE_NAME="<compute-instance-name>"
REGION="<azure-region>"
# Sample test port: must match the temporary websocat listener.
PORT=8705
PRIVATE_ENDPOINT=false

# Optional: specify these when az must use a particular tenant or subscription.
TENANT_ID=""
SUBSCRIPTION_ID=""

command -v az >/dev/null || {
  echo "Azure CLI is not installed: https://learn.microsoft.com/cli/azure/install-azure-cli" >&2
  exit 1
}

if ! az account show --only-show-errors >/dev/null 2>&1; then
  if [[ -n "$TENANT_ID" ]]; then
    az login --tenant "$TENANT_ID"
  else
    az login
  fi
fi

if [[ -n "$SUBSCRIPTION_ID" ]]; then
  az account set --subscription "$SUBSCRIPTION_ID"
fi

case "$(uname -m)" in
  x86_64)  asset="websocat.x86_64-unknown-linux-musl" ;;
  aarch64) asset="websocat.aarch64-unknown-linux-musl" ;;
  *)
    echo "Unsupported architecture: $(uname -m). Download websocat manually." >&2
    exit 1
    ;;
esac

curl -fL --retry 3 \
  "https://github.com/vi/websocat/releases/latest/download/$asset" \
  --output ./websocat
chmod +x ./websocat

access_token="$(az account get-access-token --query accessToken --output tsv --only-show-errors)"
if [[ -z "$access_token" ]]; then
  echo "Azure CLI returned an empty access token." >&2
  exit 1
fi

if [[ "$PRIVATE_ENDPOINT" == "true" ]]; then
  websocket_url="wss://${COMPUTE_INSTANCE_NAME}.${REGION}.instances.azureml.ms:${PORT}/ws"
else
  websocket_url="wss://${COMPUTE_INSTANCE_NAME}-${PORT}.${REGION}.instances.azureml.ms/ws"
fi

echo "Connecting to $websocket_url"
./websocat "$websocket_url" \
  --protocol "x-ms-proxy#Authorization#Bearer%20${access_token}"
```

#### Windows (PowerShell 7)

Copy the following script to a PowerShell 7 terminal. Set the four required values at the beginning, including `$Port` to the port chosen for the temporary listener. Set `$PrivateEndpoint = $true` only when the workspace uses a private endpoint.

```powershell
$ErrorActionPreference = "Stop"

# Required settings
$ComputeInstanceName = "<compute-instance-name>"
$Region = "<azure-region>"
# Sample test port: must match the temporary websocat listener.
$Port = 8705
$PrivateEndpoint = $false

# Optional: specify these when az must use a particular tenant or subscription.
$TenantId = ""
$SubscriptionId = ""

if (-not (Get-Command az -ErrorAction SilentlyContinue)) {
    throw "Azure CLI is not installed: https://learn.microsoft.com/cli/azure/install-azure-cli"
}

az account show --only-show-errors *> $null
if ($LASTEXITCODE -ne 0) {
    if ($TenantId) {
        az login --tenant $TenantId
    }
    else {
        az login
    }
    if ($LASTEXITCODE -ne 0) {
        throw "Azure CLI sign-in failed."
    }
}

if ($SubscriptionId) {
    az account set --subscription $SubscriptionId
    if ($LASTEXITCODE -ne 0) {
        throw "Azure CLI could not select subscription '$SubscriptionId'."
    }
}

$Asset = if ([Environment]::Is64BitOperatingSystem) {
    "websocat.x86_64-pc-windows-gnu.exe"
}
else {
    "websocat.i686-pc-windows-gnu.exe"
}
$WebsocatPath = Join-Path $PWD "websocat.exe"
$DownloadUrl = "https://github.com/vi/websocat/releases/latest/download/$Asset"
Invoke-WebRequest -Uri $DownloadUrl -OutFile $WebsocatPath

$AccessToken = az account get-access-token `
    --query accessToken `
    --output tsv `
    --only-show-errors
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($AccessToken)) {
    throw "Azure CLI could not acquire an access token."
}

if ($PrivateEndpoint) {
    $WebSocketUrl = "wss://${ComputeInstanceName}.${Region}.instances.azureml.ms:${Port}/ws"
}
else {
    $WebSocketUrl = "wss://${ComputeInstanceName}-${Port}.${Region}.instances.azureml.ms/ws"
}

Write-Host "Connecting to $WebSocketUrl"
& $WebsocatPath $WebSocketUrl `
    --protocol "x-ms-proxy#Authorization#Bearer%20${AccessToken}"
```

Type a message after `websocat` connects.

The test succeeds when the message appears in the compute instance terminal. If the WebSocket connection cannot be established, return to [Check DNS and TCP connectivity from your local machine](#check-dns-and-tcp-connectivity-from-your-local-machine) and repeat the checks while the temporary listener is running. If TCP succeeds but the WebSocket test fails, investigate TLS, proxy/WebSocket upgrade handling, authentication, and the endpoint service rather than assuming that another TCP allow rule is needed.

After a successful WebSocket test, retry the Azure ML connection from a local VS Code window. Read the new Trace log to identify the port VS Code actually selected, rather than assuming that it matches the temporary listener's port. If the independent test succeeds but VS Code still fails, collect the VS Code and Azure ML - Remote extension versions, a fresh Azure ML - Remote Trace output log, the exact UTC reproduction time, and the DNS/TCP results for support. Redact access tokens and authorization headers.

Stop the temporary `websocat` listener with **Ctrl+C** when testing is complete. Restore the previous global log level, normally **Info**, by running **Developer: Set Log Level...** and selecting that level in the **All** section, without setting a new default. Fully quitting and restarting VS Code also restores the configured default. Ask your administrator to remove any diagnostic-only rules and retain only the approved rules required for normal operation.

## Unsupported remote-in-remote connections

If you see the following error:

> Unable to install Azure Machine Learning - Remote extension. Please retry installing from VS Code Extensions view. Operation timed out.

Make sure Visual Studio Code is running locally. Connecting to a compute instance from another remote window, such as WSL, SSH, or Codespaces, creates a remote-in-remote configuration, which is not supported. The Azure Machine Learning - Remote extension is a UI extension and is not available in the remote extension host.
