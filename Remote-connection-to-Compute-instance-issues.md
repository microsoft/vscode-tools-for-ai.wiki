## If you are facing issues with the remote connection to Compute instances, please try one of the following:
* Make sure your network security rules and firewalls are properly setup. [Here's](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-access-azureml-behind-firewall?tabs=ipaddress%2Cpublic
) the instructions on how to configure NSGs and Firewalls for running different Azure ML Services. 
You can specifically looks at the hosts used by VSCode [here](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-access-azureml-behind-firewall?view=azureml-api-2&tabs=ipaddress%2Cpublic#scenario-visual-studio-code)
* You can also try to run the following commands in your Azure ML terminal to test your connection to the Visual Studio Code CDN:
> 1. wget --connect-timeout=7 --dns-timeout=7 -O -v -d vscode-server.tar.gz https://update.code.visualstudio.com/commit:8b3775030ed1a69b13e4f4c628c612102e30a681/server-linux-x64/stable
> 2. curl --connect-timeout 7 -L -v https://update.code.visualstudio.com/commit:8b3775030ed1a69b13e4f4c628c612102e30a681/server-linux-x64/stable --output vscode-server.tar.gz -w "%{http_code}"

## If you are getting an error like _Unable to install Azure Machine Learning - Remote extension, please retry installing from VS Code Extensions view. Operation timed out._
* Make sure you are not trying to connect to Compute instance from another remote window like WSL, SSH or Codespaces. You are probably attempting to use what we call Remote in Remote which is not a supported scenario in VSCode. The Azure ML - Remote extension is a UI extension and is not available in the Remote workspace.