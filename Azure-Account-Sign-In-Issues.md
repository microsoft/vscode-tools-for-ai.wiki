## Issue Overview
* The Azure Machine Learning Remote extension is displaying a 403 error when connecting to a remote Compute instance or Job, and the login panel appears repeatedly even after logging in.
* The Azure Machine Learning extension consistently shows `Sign in to Azure...` despite having already clicked and signed in.



## Recommended Solutions:



* Update the extension or VS Code to the latest version and retry.
* Change your __Microsoft-authentication: Implementation__ setting between __msal__ and __msal-no-broker__ in Microsoft Account settings.
* If the issue persists, manually sign in by running the command `Azure: Sign In` (use `Ctrl/Cmd + Shift + P` to access the command palette).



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