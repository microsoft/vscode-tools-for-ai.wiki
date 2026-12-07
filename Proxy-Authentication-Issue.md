## HTTP 407 Proxy Authentication Required

Proxy authentication is not supported for extensions in Visual Studio Code. This is mainly because of the limitations in electron itself. However, the authentication is available for native VSCode features.
Here is VSCode's [documentation](https://code.visualstudio.com/docs/setup/network) for proxy support and other related GitHub issues,

![image.png](https://images.zenhubusercontent.com/5c1828cfc50615756d6b3d5a/2f642af9-8299-4aa4-9fc4-8c1bca8d0616)

Related Issues:
* [Extension proxy support](https://github.com/microsoft/vscode/issues/12588)
* [http: deal with the lack of http proxy support in node.js core.](https://github.com/nodejs/node/issues/15620)
* [Support authentication with session.resolveProxy()](https://github.com/electron/electron/issues/20215)

So, in cases like these, you have two options: configure your proxy credentials in approved environment variables (`HTTPS_PROXY` / `HTTP_PROXY`) or set them in the VS Code setting `http.proxyAuthorization` (together with `http.proxy`) per your organization's security policy.

## Other corporate proxy, firewall, and SSL-inspection failures

Even when proxy authentication succeeds (or is not required), corporate proxies, firewalls, or Azure WAF policies can cause the following Azure ML - Remote errors:

| Symptom or error | Likely cause | What to check |
| --- | --- | --- |
| `PARSE_ERROR` / `Unexpected token '<'` with HTTP `403` (`proxyHtmlBlocked`) | A corporate proxy, SSL-inspection gateway, captive portal, or Azure WAF returned an HTML block page instead of an Azure ML JSON response. | Verify VPN connection, proxy/SSL-inspection allowlist for Azure management and Azure ML endpoints, and workspace IP allowlists. |
| `Received HTTP 502 (Bad Gateway) from a network proxy or firewall before reaching Azure ML` (`UserProxyHttp502`) | The local/corporate proxy or firewall could not reach the Azure ML compute endpoint. | Verify proxy routing, VPN, and outbound firewall rules for `*.instances.azureml.ms` (TCP `443` for public endpoints; `8884` or `8704`-`8710` for private endpoints). |
| `The outbound network connection was blocked locally (EACCES)` | Local endpoint firewall, antivirus/EDR, VPN client policy, or OS socket restriction blocked VS Code. | Review local security/firewall/VPN rules and VS Code `http.proxy` settings with your IT administrator. |
| WebSocket upgrade failures or close code `1006` | Corporate proxy or TLS inspection blocks `wss://` WebSocket upgrades or strips the `Sec-WebSocket-Protocol` header. | Confirm the proxy allows WebSocket (`wss://`) upgrades and preserves WebSocket subprotocols for Azure ML endpoints. |
| TLS / certificate verification failures | Enterprise SSL-inspection root CA is not trusted by Node.js / VS Code. | Install the enterprise root CA in the OS trust store (and configure `NODE_EXTRA_CA_CERTS` / VS Code's approved certificate trust settings if required). **Do not** disable TLS certificate validation (`http.proxyStrictSSL: false` or `curl -k`). |

For the complete list of remote errors and log-stage diagnostics, see [Remote Error Reference and Diagnostic Guide](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-error-reference-and-diagnostic-guide).

