# General Questions
## What is the Azure Machine Learning extension?
With the **Azure Machine Learning for Visual Studio Code extension** you can easily build, train, and deploy machine learning models to the cloud or the edge with [Azure Machine Learning service](https://azure.microsoft.com/services/machine-learning-service/) from the Visual Studio Code interface. Earlier versions of this extension were released under the name _Visual Studio Code Tools for AI_.

The Azure Machine Learning extension for VS Code provides a user interface to:

* Manage Azure Machine Learning resources (experiments, virtual machines, models, deployments, etc.)
* Develop locally using remote compute instances
* Train machine learning models
* Debug machine learning experiments locally
* Schema-based language support, autocompletion and diagnostics for specification file authoring

## What is Azure Machine Learning - Remote extension ?
This extension is complementary to the [Azure Machine Learning](https://aka.ms/aml-ext-get-started) extension and is used to seamlessly connect VS Code to a remote Compute Instance.

Once connected to the compute instance, you can:
- Run and debug Python scripts and Notebooks, executing directly on the CI
- Traverse the remote filesystem and mounted fileshare
- Invoke commands in a remote terminal
- Clone and manage git repos

## How to set up Azure Machine Learning extension in VSCode ?
To set up Azure Machine Learning extension in VSCode, follow the instructions [here](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-setup-vs-code)

## How to connect to a Compute instance using Azure ML extensions ?
To connect to a remote Compute instance using Azure ML extension, follow the instructions [here](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-set-up-vs-code-remote)

## How to interactively debug Azure Machine Learning experiments, pipelines, and deployments using Azure ML extensions in VSCode ?
To use interactive debugging in VSCode using Azure ML extension, follow the instructions [here](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-debug-visual-studio-code)

## How to manage Azure Machine Learning resources with the VS Code extension ?
To learn how to manage Azure Machine Learning resources with the VS Code extension, follow the instructions [here](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-manage-resources-vscode)

## How to train an image classification model using TensorFlow and the Azure Machine Learning Extension ?
To learn how to train an image classification model to recognize hand-written numbers using TensorFlow and the Azure Machine Learning Visual Studio Code Extension, follow the instructions [here](https://learn.microsoft.com/en-us/azure/machine-learning/tutorial-train-deploy-image-classification-model-vscode)

## How to install an old version of the extension ?
In case the latest version of the extension is not working for you, please open an issue in our repo. In the meanwhile, you can install a previous version of the extension by following the steps [here](https://code.visualstudio.com/updates/v1_30#_install-previous-versions)

## How to install and set up the CLI (v2) to use with the Azure ML extension ?
To create resources using the Azure ML extension, you need to install the CLI (v2). For setup instructions, see [Install, set up, and use the CLI (v2)](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-configure-cli).

## How to get **Trace** logs for Azure Machine Learning extension ?
* You can enable **Trace** logging by running the command _Developer: Set Log Level_ and then selecting the _Azure ML_ option and then selecting **Trace**

![image](https://github.com/user-attachments/assets/9e08bb96-5bd2-4087-8f51-7028d8f9afcc)
![image](https://github.com/user-attachments/assets/c429660f-3c5d-415a-bb7c-235a0befcd56)
![image](https://github.com/user-attachments/assets/bcb8a30a-f08f-401f-96e6-ae3f2a234a71)

* Then just use the features that you want to capture the logs for, open the **Output Channel** (Ctrl + Shift + U or View -> Output), and select the **Azure ML** output:

![image](https://user-images.githubusercontent.com/44413557/161294326-903c003a-9f2b-4bea-8e60-c9782f749b2f.png)

## How to get **Trace** logs for Azure ML YAML Language Server?

* You can enable **Trace** logging by changing the user setting _azureML.yaml.trace.server_ to **messages**

![image](https://user-images.githubusercontent.com/44413557/209113870-293c2b2a-eb7a-48bc-b357-66069914d716.png)

* Then just use the YAML language features, open the **Output Channel** (Ctrl + Shift + U or View -> Output), and select the **Azure ML YAML Support** output:

![image](https://user-images.githubusercontent.com/44413557/209112170-fff42b7a-dd32-4e8f-9128-ca3fa540ad89.png)

## How to get **Trace** logs for Azure Machine Learning - Remote extension ?
Please refer to the steps below to get trace logs in Azure Machine Learning - Remote extension:

* You can enable **Trace** logging by running the command _Developer: Set Log Level_ and then selecting the _Azure ML - Remote_ option and then selecting **Trace**

![image](https://github.com/user-attachments/assets/9e08bb96-5bd2-4087-8f51-7028d8f9afcc)
![image](https://github.com/user-attachments/assets/1af0fdf5-a0d0-40f5-8fc3-dd8711a1ea80)
![image](https://github.com/user-attachments/assets/2f4dfda1-23ba-471f-9f61-8fa618595d9f)

* Then just try to make a remote connection in the VSCode window and after the connection either succeeds or fails, open the **Output Channel** (Ctrl + Shift + U or View -> Output), and select the **Azure ML - Remote** output:

![image](https://user-images.githubusercontent.com/44413557/161811181-abc0a190-a968-4955-8d5b-e41923898c30.png)

## How to get logs for Azure Machine Learning - Remote (Web) connection in VS Code Web (vscode.dev) ?

Please refer to the steps below to get logs for Azure Machine Learning - Remote (Web) connection in VS Code Web (vscode.dev):

* Connect to VS Code Web using Azure Machine Learning Studio or AI Studio, open the **Output Channel** (Ctrl + Shift + U or View -> Output), and select the **Azure ML - Remote Web** output:

![image](https://github.com/microsoft/vscode-tools-for-ai/assets/44413557/4bd6a282-8f97-4e4a-ab7a-16862ed3696b)

* Now select, vscode.dev output:

![image](https://github.com/microsoft/vscode-tools-for-ai/assets/44413557/b8432b90-87df-46f0-9495-306746b32b69)


## How to install pre-release version of the extension ?
To install a pre-release version of an extension in Visual Studio Code, please follow the instructions [here](https://code.visualstudio.com/updates/v1_63#_pre-release-extensions)

## How to install an extension from VSIX ?
To install an extension from VSIX in Visual Studio Code, please follow the instructions [here](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix)

## How to install an older version of VS Code ?
You can install a previous release of VS Code by uninstalling your current version and then installing the download provided at the top of a specific [release notes](https://code.visualstudio.com/updates) page.

>**Note:** On Linux: If the VS Code repository was installed correctly then your system package manager should handle auto-updating in the same way as other packages on the system. See [Installing VS Code on Linux](https://code.visualstudio.com/docs/setup/linux).
