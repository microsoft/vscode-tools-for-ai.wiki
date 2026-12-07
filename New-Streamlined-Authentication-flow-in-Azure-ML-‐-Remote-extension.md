## Summary

The Azure ML and Azure ML - Remote extensions starting version 0.44.0 have undergone an authentication update to improve security and flexibility. The old flow, which eventually depended on the Azure Account extension to obtain authentication tokens has been replaced with native VSCode authentication providers. 

## Benefits

The native VSCode authentication has multiple benefits:
* It eliminates our dependency on Azure Account extension, therefore eliminating the dependency of remote connections on Azure ML extension, enabling us to support _MSAL_ authentication provider in both the extensions.
* It allows the user to reuse the VSCode sign in sessions for all the extensions i.e. if you are already signed in to your account (e.g. for settings sync), you can use the same for your extensions.

## Troubleshooting

### If you are on an old version of VSCode or the extension:
* Make sure you have the latest version of VSCode installed.
* Make sure you have the Azure ML and Azure ML - Remote extension's version updated to a minimum of `0.44.0`.

### If your subscription is associated with a tenant/directory other the default tenant/directory

* Open VS Code and ensure you are signed into your account. You may sign in using the `Azure ML: Sign In` command (accessible via the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette)).
* Run `Azure ML: Sign In to Directory`.
* Select a tenant from the list of displayed tenants.
* Complete the additional sign in steps.

### If you are using non-public clouds (e.g. AzureUSGovernment, AzureChina etc...):

* Open VSCode [settings](https://code.visualstudio.com/docs/getstarted/settings)
* Navigate to `User -> Extensions -> Microsoft account -> Microsoft Sovereign Cloud`.
* Alternatively, you can search for setting `microsoft-sovereign-cloud.environment` in the settings search bar.
* Select your cloud under the setting `Microsoft-sovereign-cloud: Environment` under `User` settings, then reload the window.

### If a subscription is missing or MFA / token scope errors occur in Azure ML - Remote:

* **Clear cached subscription or tenant prompt state:** Run **Azure ML - Remote: Clear cached data in global storage** and clear **Subscription cache** and/or **Tenant sign-in prompt preferences**, then retry.
* **MFA / Conditional Access (`No claims found in authentication challenges`):** Sign out of your Microsoft account in VS Code, sign back in interactively, and retry.
* **Token scope setting:** Check `azureML - Remote.authenticationScope` (`Default` vs `User Impersonation`) if token audience errors persist.
* See [Azure Account Sign In Issues](https://github.com/microsoft/vscode-tools-for-ai/wiki/Azure-Account-Sign-in-Issues) and [Remote Error Reference and Diagnostic Guide](https://github.com/microsoft/vscode-tools-for-ai/wiki/Remote-error-reference-and-diagnostic-guide) for additional sign-in and 403 troubleshooting.

## Known Issues
* If you are already signed in with an Azure Account, signing in with a new Azure account without signing out from the existing one makes the subscriptions inaccessible from the extensions. See [here](https://github.com/microsoft/vscode-azuretools/issues/1651)
* When changing the `microsoft-sovereign-cloud.environment` setting, the tree view is not refreshed automatically and you have to refresh it manually. Additionally, the Sign In button in the tree view or the Sign In command in the command palette won't work immediately until, you have reloaded the window
* Azure ML extension is unable to pick other Azure extensions' sign in and you have to sign in separately for this extension
