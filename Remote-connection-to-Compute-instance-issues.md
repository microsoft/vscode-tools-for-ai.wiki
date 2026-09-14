# Troubleshoot remote connections to an Azure Machine Learning compute instance

Use this guide when Visual Studio Code cannot connect to an Azure Machine Learning compute instance. The tests below check the two network paths required by the Azure Machine Learning - Remote extension:

1. **Outbound connectivity:** The compute instance must be able to download the Visual Studio Code server.
2. **Inbound connectivity:** Your local machine must be able to establish a WebSocket connection to the compute instance through the Azure Machine Learning endpoint.

Before running the tests, verify that your network security groups (NSGs) and firewalls meet the [Azure Machine Learning network requirements](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?tabs=ipaddress%2Cpublic). Pay particular attention to the [Visual Studio Code scenario](https://learn.microsoft.com/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2&tabs=ipaddress%2Cpublic#scenario-visual-studio-code).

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

The test succeeds when the download completes and returns an HTTP success status. If DNS resolution, connection, TLS negotiation, or the download fails, check the outbound firewall rules for the compute instance.

## Test inbound WebSocket connectivity

The Azure Machine Learning - Remote extension uses WebSockets to communicate between your local Visual Studio Code client and the compute instance. This test starts a temporary WebSocket server on the compute instance and connects to it from your local machine.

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

3. Start the WebSocket server on port `8705`:

   ```bash
   ./websocat -s 8705
   ```

   Keep this terminal open. If port `8705` is already in use, try `8704` or `8703` and use the same port in the local connection command.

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

Copy the following script to a Bash terminal. Set the four required values at the beginning. Set `PRIVATE_ENDPOINT=true` only when the workspace uses a private endpoint.

```bash
set -euo pipefail

# Required settings
COMPUTE_INSTANCE_NAME="<compute-instance-name>"
REGION="<azure-region>"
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

Copy the following script to a PowerShell 7 terminal. Set the four required values at the beginning. Set `$PrivateEndpoint = $true` only when the workspace uses a private endpoint.

```powershell
$ErrorActionPreference = "Stop"

# Required settings
$ComputeInstanceName = "<compute-instance-name>"
$Region = "<azure-region>"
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

The test succeeds when the message appears in the compute instance terminal. If the WebSocket connection cannot be established, check local network restrictions, private endpoint access, DNS resolution, and inbound firewall or NSG rules.

## Unsupported remote-in-remote connections

If you see the following error:

> Unable to install Azure Machine Learning - Remote extension. Please retry installing from VS Code Extensions view. Operation timed out.

Make sure Visual Studio Code is running locally. Connecting to a compute instance from another remote window, such as WSL, SSH, or Codespaces, creates a remote-in-remote configuration, which is not supported. The Azure Machine Learning - Remote extension is a UI extension and is not available in the remote extension host.
