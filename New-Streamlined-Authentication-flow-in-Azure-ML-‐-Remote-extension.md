## What is happening ?

The Azure ML and Azure ML-Remote extensions have undergone an authentication update to improve security and flexibility. The old flow, which eventually depended on the Azure Account extension to obtain authentication tokens has been replaced with native VSCode authentication providers. 

## Why this is happening ?

The native VSCode authentication has multiple benefits:
* It removes our dependency on Azure Account extension. 
* It removes the dependency of remote connections on Azure ML extension, enabling us to support MSAL authentication provider in both the extension
* It allows the user to reuse the VSCode sign in sessions for all the extensions i.e. if you are already signed in to your account (e.g. for settings sync), you can use the same for your extensions

## However, this also means that there are some new configurations in place. So, here are some important troubleshooting steps based on your scenario:

### If you are on an old version of VSCode or the extension:
* Make sure you have the latest version of VSCode installed
* Make sure you have the Azure ML and Azure ML - Remote extension's version updated to a minimum of 0.44.0

### Non-Default Tenant/Directory

* Run `Azure ML: Sign In to Directory`
* Select non-default tenant/directory.
* Complete MFA if required.

### If you are using non-public clouds (e.g. AzureUSGovernment, AzureChina, AzureGermanCloud):

* Open VSCode [settings](https://code.visualstudio.com/docs/getstarted/settings)
* Navigate to `User -> Extensions -> Azure configuration`
* Alternatively, you can search for setting `azure.cloud` in the settings search bar
* Select your cloud under the setting `Azure: Cloud`

By following these troubleshooting steps, users can smoothly transition to the updated authentication flow in the Azure ML and Azure ML-Remote extensions.
