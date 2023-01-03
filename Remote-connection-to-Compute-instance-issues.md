## If you are facing issues with the remote connection to Compute instances, please try one of the following:
* Make sure your network security rules and firewalls are properly setup. [Here's](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-access-azureml-behind-firewall?tabs=ipaddress%2Cpublic
) the instructions on how to configure NSGs and Firewalls for running different Azure ML Services. 
You can specifically looks at the hosts used by VSCode [here](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-access-azureml-behind-firewall?tabs=ipaddress%2Cpublic#visual-studio-code-hosts)

## If you are getting an error like _Unable to install Azure Machine Learning - Remote extension, please retry installing from VS Code Extensions view. Operation timed out._
* Make sure you are not trying to connect to Compute instance from another remote window like WSL, SSH or Codespaces. You are probably attempting to use what we call Remote in Remote which is not a supported scenario in VSCode. The Azure ML - Remote extension is a UI extension and is not available in the Remote workspace.