## Install Python3

Install Python3 3.12 from the [Python downloads page](https://www.python.org/downloads/).

> [!IMPORTANT]  
> Python 3.13 has an issue with some of the dependencies (see [here](https://github.com/explosion/spaCy/issues/13658)). You must use Python 3.12.

Linux users should install Python using their distribution's package manager.

Windows users need to enable some optional settings:

![image](https://github.com/user-attachments/assets/f91d5e81-f052-49d4-ab8d-eb0fcb8feac5)

![image](https://github.com/user-attachments/assets/ba017fb9-f865-45ef-84b0-0305e5c33313)

You need to turn off `App Installer` from App execution aliases:

![image](https://github.com/user-attachments/assets/81d76e11-acfb-4cc6-9368-61c770f3eb3d)

Windows users will also need to install the Visual Studio build tools from [here](https://visualstudio.microsoft.com/downloads/?q=build+tools), selecting `Desktop development with C++`:

![image](https://github.com/user-attachments/assets/16dd1385-96e7-4265-8f18-1e38604bdf1e)


## Clone the repo
```
git clone https://github.com/OctopusSolutionsEngineering/OctopusCopilot.git
cd OctopusCopilot
```

## Create a virtual environment

Virtual environments provide an isolated space for project dependencies. 

```
python3 -m venv .venv
```

## Enter the virtual environment

### Linux and macOS
```
source .venv/bin/activate
```

### Windows

```
.venv/Scripts/Activate.ps1
```

## Install the dependencies

```
pip3 install -r requirements.txt
```

## Download Octoterra

Octoterra is a service used to convert Octopus resources to HCL. The HCL is then passed to an LLM as context to describe the configuration of the Octopus instance.

* Download the latest release from [GitHub](https://github.com/OctopusSolutionsEngineering/OctopusTerraformExport/releases) for your operating system, choosing the artifact that includes `_azure` in the name. For example, if your operating system is Windows, download the `octoterra_windows_amd64_azure.exe` version.
* Extract the zip file

## Run Octoterra

Octoterra must be run listening on port 8081. The port is determined by the environment variable `FUNCTIONS_CUSTOMHANDLER_PORT`.

### Linux
```
FUNCTIONS_CUSTOMHANDLER_PORT=8081 ./octoterra_linux_amd64_azure
```
### macOS
```
FUNCTIONS_CUSTOMHANDLER_PORT=8081 ./octoterra_macos_arm64_azure
```

### Windows

```
$env:FUNCTIONS_CUSTOMHANDLER_PORT=8081
./octoterra_windows_amd64_azure.exe
```

## Download Octolint

Octolint may also be required, depending on the prompts you create or test. Octolint is a service used to run checks against an Octopus instance. The service runs in a separate Azure function that Octopus Copilot calls when needed.

* Download the latest release from [GitHub](https://github.com/OctopusSolutionsEngineering/OctopusRecommendationEngine/releases) for your operating system, choosing the artifact that includes `_azure` in the name. For example, if your operating system is Windows, download the `octolint_windows_amd64_azure.exe` version.
* Extract the zip file

## Run Octolint

Octoterra must be run listening on port 8082, which is determined by the environment variable `FUNCTIONS_CUSTOMHANDLER_PORT`.

### Linux
```
FUNCTIONS_CUSTOMHANDLER_PORT=8082 ./octolint_linux_amd64_azure
```
### macOS
```
FUNCTIONS_CUSTOMHANDLER_PORT=8082 ./octolint_macos_arm64_azure
```

### Windows

```
$env:FUNCTIONS_CUSTOMHANDLER_PORT=8082
./octolint_windows_amd64_azure.exe
```

## Configure environment variables

There are a number of environment variables capturing secrets required to run the Copilot backend.

Octonaughts can ping @matthew.casperson in #project-github-copilot to access the shared password containing the values for these variables.

The shared password is called `Octopus Copilot OpenAI`.

### Linux and macOS

Linux users can place the following code snippet into `/etc/environment` or `~/.profile`. macOS users can place the code in `~/.zshenv'`:

```
export OCTOPUS_CLI_API_KEY=API-xxxx
export OCTOPUS_CLI_SERVER=https://yourinstance.octopus.app
export OPENAI_ENDPOINT=https://xxx.openai.azure.com/
export OPENAI_API_KEY=xxx
export OPENAI_API_DEPLOYMENT=gpt4o
export APPLICATION_OCTOTERRA_URL=http://localhost:8081
export APPLICATION_OCTOLINT_URL=http://localhost:8082
```

### Windows

Windows users should define the environment variables in System Properties.

## Do a query

The CLI interface is for local testing. We don't distribute the CLI for any production usage.

### Linux and macOS

```
python3 main.py --query "Show the projects from the Default space"
```

### Windows

```
python main.py --query "Show the projects from the Default space"
```

## IDE Config

Enable the Black tool in Pycharm and configure it to run on save and reformat:

![image](https://github.com/user-attachments/assets/48e14084-6a2d-4756-aeb2-875692d9f860)

## Run azure-storage azurite for tests

If you are running end-to-end tests, in addition to [[Octoterra|Configuring-the-Development-Environment#run-octoterra]] above, you also need to run the Azure storage container in docker:

```bash
docker run -d -p 10000:10000 -p 10001:10001 -p 10002:10002 mcr.microsoft.com/azure-storage/azurite
```