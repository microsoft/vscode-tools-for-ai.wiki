## What is happening ?

The Azure ML and Azure ML - Remote extensions have undergone an authentication update to improve security and flexibility. The old flow, which eventually depended on the Azure Account extension to obtain authentication tokens has been replaced with native VSCode authentication providers. 

## Why this is happening ?

The native VSCode authentication has multiple benefits:
* It removes our dependency on Azure Account extensions.
* It removes the dependency of remote connections on Azure ML extension, enabling us to support MSAL authentication provider in both the extension.
* It allows the user to reuse the VSCode sign in sessions for all the extensions i.e. if you are already signed in to your account (e.g. for settings sync), you can use the same for your extensions.

## However, this also means that there are some new configurations in place. So, here are some important troubleshooting steps based on your scenario:

### If you are on an old version of VSCode or the extension:
* Make sure you have the latest version of VSCode installed.
* Make sure you have the Azure ML and Azure ML - Remote extension's version updated to a minimum of `0.44.0`.

### If your subscription is associated with a tenant/directory other the default tenant/directory

* Open VS Code and ensure you are signed into your account. You may sign in using the `Azure ML: Sign In` command (accessible via the [command palette](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette)).
* Run `Azure ML: Sign In to Directory`.
* Select a tenant from the list of displayed tenants.
* Complete MFA if required.

### If you are using non-public clouds (e.g. AzureUSGovernment, AzureChina etc...):

* Open VSCode [settings](https://code.visualstudio.com/docs/getstarted/settings)
* Navigate to `Workspace -> Extensions -> Microsoft Sovereign Cloud`.
* Alternatively, you can search for setting `microsoft-sovereign-cloud.environment` in the settings search bar.
* Select your cloud under the setting `Microsoft-sovereign-cloud: Environment` under `Workspace` settings.
