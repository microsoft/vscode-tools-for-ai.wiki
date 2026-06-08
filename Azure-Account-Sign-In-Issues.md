## Issue description
* Azure Machine Learning Remote extension encountered 403 error when connect to remote Compute instance or Job and the login panel display every time even when we just click login before.
* Azure Machine Learning extension always shows `Sign in to Azure...` even when we just click it and sign in before.

## Solution: please try one of the following:

* Update the extension/VS Code to the latest version and then try again.
* Switch your _Microsoft-authentication: Implementation_ between __msal__ and __msal-no-broker__ in Microsoft Account settings.
* If it still doesn't work, try to manually sign in by running the command `Azure: Sign In`. Note: To run a command, click `Ctrl/Cmd + Shift + P`

## If you are using non-public clouds (e.g. AzureUSGovernment, AzureChina, AzureGermanCloud):
* Open VS Code [settings](https://code.visualstudio.com/docs/configure/settings)
* Navigate to `User -> Extensions -> Microsoft account -> Microsoft Sovereign Cloud`
* Alternatively, you can search for setting `Microsoft-sovereign-cloud.Environment` in the settings search bar
* Select your cloud under the setting `Microsoft-sovereign-cloud: Environment`

## Switch Authentication Implementation between __msal__ and __msal-no-broker__
* Open VS Code [settings](https://code.visualstudio.com/docs/configure/settings)
* Navigate to `User -> Extensions -> Microsoft account -> Microsoft`
* Alternatively, you can search for setting `Microsoft.authentication.implementation` in the settings search bar
* Switch between __msal__ and __msal-no-broker__ under the setting `Microsoft-authentication: Implementation`

## Additional Troubleshooting Steps
_For additional troubleshooting steps, please refer to the Azure Account Troubleshooting Guide [here](https://github.com/microsoft/vscode-azure-account/wiki/Troubleshooting)_

