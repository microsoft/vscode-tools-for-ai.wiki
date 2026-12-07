## Issue Overview
* The Azure Machine Learning - Remote extension displays an HTTP `403 Forbidden` error when connecting to a remote Compute instance or Job, or the login panel appears repeatedly even after signing in.
* Authentication fails with MFA / Conditional Access claims required (`No claims found in authentication challenges`), blocked browser sign-in popup (`Could not open popup`), or missing subscription (`Cannot find subscription with id`).
* The Azure Machine Learning extension consistently shows `Sign in to Azure...` despite having already clicked and signed in.

> [!NOTE]
> If an HTTP `403` error includes `PARSE_ERROR` or `Unexpected token '<'`, a corporate proxy, SSL-inspection gateway, or Azure WAF returned an HTML error page instead of JSON. See [Proxy Authentication Issue](https://github.com/microsoft/vscode-tools-for-ai/wiki/Proxy-Authentication-Issue) and [Remote Error Reference and Diagnostic Guide](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-error-reference-and-diagnostic-guide).

## Recommended Solutions:

* Update the extension and VS Code to the latest version and retry.
* Change your **Microsoft-authentication: Implementation** (`microsoft-authentication.implementation`) setting between **msal** and **msal-no-broker** in Microsoft Account settings.
* **For MFA or Conditional Access claims errors (`No claims found in authentication challenges`):** Sign out of your Microsoft/Azure account in VS Code (Accounts menu in the bottom-left activity bar), sign back in interactively to complete MFA/Conditional Access, and retry.
* **For blocked browser popups in VS Code Web (`Could not open popup`):** Allow popups for `vscode.dev` / Azure ML Studio in your browser settings and reload the window.
* **For token audience / scope issues:** Check the `azureML - Remote.authenticationScope` setting (**Default** vs **User Impersonation**).
* **For missing subscriptions after gaining access or switching tenants (`Cannot find subscription with id`):** Run **Azure ML - Remote: Clear cached data in global storage** from the Command Palette, clear **Subscription cache** (and **Tenant sign-in prompt preferences** if you previously skipped tenant prompts), then retry.
* If using the main Azure Machine Learning extension (or legacy Azure Account setups), you can also manually sign in via the Command Palette (`Azure ML: Sign In` / `Azure ML: Sign In to Directory`). Note that **Azure ML - Remote** uses VS Code's built-in Microsoft authentication provider directly.



## Guidance for Non-Public Clouds (e.g., AzureUSGovernment, AzureChina, AzureGermanCloud):
* Open VS Code settings.
* Go to `User -> Extensions -> Microsoft account -> Microsoft Sovereign Cloud`.
* Alternatively, search for `Microsoft-sovereign-cloud.Environment` in the settings search bar.
* Select the appropriate cloud under `Microsoft-sovereign-cloud: Environment`.
<img alt="Change Sovereign Cloud" src="https://github.com/user-attachments/assets/41aad568-be84-44bf-a72e-ef8c46be67d8" />



## Switching Authentication Implementation
* Open VS Code settings.
* Navigate to `User -> Extensions -> Microsoft account -> Microsoft`.
* Alternatively, search for `Microsoft.authentication.implementation`.
* Switch between __msal__ and __msal-no-broker__ under `Microsoft-authentication: Implementation`.
<img alt="Switching Authentication Implementation" src="https://github.com/user-attachments/assets/a1732bae-1eb7-416f-b5b8-87e6a2e7c809" />


## Additional Troubleshooting
_For additional troubleshooting steps, please refer to the Azure Account Troubleshooting Guide [here](https://github.com/microsoft/vscode-azure-account/wiki/Troubleshooting)_