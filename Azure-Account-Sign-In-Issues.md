## If you are having trouble signing in to Azure using the Azure Machine Learning extension, please try one of the following:

* Update the extension to the latest version and then try again.
* Make sure your _Authentication Library_ is set to __ADAL__ in Azure Account settings. You can set it by following the steps [here](https://github.com/microsoft/vscode-tools-for-ai/wiki/Azure-Account-Sign-In-Issues/_edit#set-your-authentication-library-to-adal) 
* If it still doesn't work, try to manually sign in by running the command `Azure: Sign In`. Note: To run a command, click `Ctrl/Cmd + Shift + P`

## If you are using non-public clouds (e.g. AzureUSGovernment, AzureChina, AzureGermanCloud):
* Open VSCode [settings](https://code.visualstudio.com/docs/getstarted/settings)
* Navigate to `User -> Extensions -> Azure configuration`
* Alternatively, you can search for setting `azure.cloud` in the settings search bar
* Select your cloud under the setting `Azure: Cloud`

## Set your Authentication Library to ADAL
* Open VSCode [settings](https://code.visualstudio.com/docs/getstarted/settings)
* Navigate to `User -> Extensions -> Azure configuration`
* Alternatively, you can search for setting `azure.authenticationLibrary` in the settings search bar
* Select __ADAL__ under the setting `Azure: Authentication Library`

## Additional Troubleshooting Steps
_For additional troubleshooting steps, please refer to the Azure Account Troubleshooting Guide [here](https://github.com/microsoft/vscode-azure-account/wiki/Troubleshooting)_

