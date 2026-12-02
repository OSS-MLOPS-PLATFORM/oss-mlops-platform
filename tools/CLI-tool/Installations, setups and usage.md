# Installations, setups and usage

**🚀 [Checking all necessary pre-installments](#step-0-checking-all-necessary-pre-installments)**   

**🚧 [Clone the main project repository](#clone-the-main-repository-to-your-local-folder)**

**⚙️ [Step 1: Installing local ML-OPS Platform](#step-1-installing-local-ml-ops-platform)**  
*Troubleshooting the local cluster:* ([link](#some-problem-solving-with-the-local-cluster))

**🔌 [Step 2: Portforwarding the Kubeflow Ports](#step-2-portforwarding-the-kubeflow-ports)**  
*And start the Jupyter Notebook:* ([link](#start-the-jupiter-notebook))

**📁 [Step 3: Creating repositories & Setting up the CI/CD Pipeline](#step-3-creating-the-repositories-and-setting-up-the-cicd-pipeline-with-the-tool)**

**🤖 [Step 4: Setting up GitHub Actions with ARC](#step-4-setting-up-github-actions-with-arc-and-optional-local-runner)**

**🏁 [Step 5: Starting the run on local ML-OPS Platform](#step-5-starting-runs-on-the-ml-ops-platform-instances)**  
*Including Possible Problems:* ([link](#possible-problems))
******

![MLOps platform Setup diagram](../resources/diagrams/MLOpsPlatformSetup.png)

## Step 0: Checking all necessary pre-installments:

### Pre-installments for each OS

<details>
  <summary>For Windows - before Ubuntu installation</summary>

  - Windows 10 or higher
  - At least 20GB of free disk space  
  - **Enable WSL & Install Ubuntu in order of following steps:**
    
- **Verify WSL is Enabled:**

  <aside>
  
  ***Ubuntu runs on top of WSL***
  
  If WSL isn't enabled, installing Ubuntu won't work as intended - 
  verify that WSL is enabled and properly configured ***before*** installing Ubuntu
  
  </aside>

  - **Check if WSL is enabled**

    Open Command Prompt or PowerShell

    ```bash
    wsl -l -v
    ```

    - If a list of Linux distributions with their version number is displayed (e.g., Ubuntu 2)
      
      ***If version is 2*** - WSL is enabled and you have a distribution installed
      
      ***If version is 1*** - upgrade version to 2, because WSL 2 is required for Docker Desktop
      
      ```bash
      wsl --set-version <DistributionName> 2
      ```

    - If a list of Linux distributions with their version number is ***not*** displayed

      Start button - type PowerShell - right-click Windows PowerShell - Run as administrator

      - Run the following commands

        ```bash
        dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
        dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
        ```

      - Restart computer

  - **Check if Ubuntu is installed**

    Open Command Prompt or PowerShell

    ```bash
    wsl -l -v
    ```

    - If Ubuntu appears in the list, Ubuntu is installed correctly
      
      ***If version is 2*** - Ubuntu install & version is correct - proceed to next step
      
      ***If version is 1*** - upgrade version to 2, because WSL 2 is required for Docker Desktop
      
      ```bash
      wsl --set-version Ubuntu 2
      ```

    - If Ubuntu does not appear in the list
      1. Open Microsoft Store
      2. Search for Ubuntu - Install  
  Your Ubuntu installation **must be at least version 24 LTS**.  
    _If your current version is older, please upgrade to meet this minimum requirement._  
      4. Launch the distribution from the Start Menu
      5. Complete the initial setup by creating a UNIX username and password

  - **Install Docker Desktop**

    - **Check if Docker Desktop is installed**

      Look for the Docker icon in the system tray
      
      ***or***
      
      Open Command Prompt / PowerShell

      ```bash
      docker --version
      ```

      - If Docker version is displayed
        
        Docker is installed - skip installation (skip the next step)
        
      - If Docker version is not displayed
        
        Docker is not installed - proceed to installation (proceed to the next step)

    - ***Install Docker for Windows***

      Open the following link in your browser: [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
      
      - During installation ***select the WSL 2 based engine***

  - **Configure Docker for WSL**

    Open Docker Desktop
    
    Proceed to **Settings - General Tab**
    
    - Ensure that the option "Use the WSL 2 based engine" is selected
    
    Proceed to **Settings - Resources - WSL Integration**
    
    - Configure which WSL 2 distros you want to access Docker from - ***select both options***
      - Enable integration with my default WSL distro
      - Ubuntu
    
    Proceed to **Settings - Resources - Advanced** 
    
    <aside>
    
    Since Docker Desktop with the WSL 2 backend is used, ***resource limits*** (such as memory, CPU, and swap size) are ***managed by Windows via a configuration file instead of Docker Desktop's built-in settings***
    
    </aside>
    
    - The `.wslconfig` file is located in the Windows user's home directory.
      
      This file is read by WSL 2 on startup to apply resource limits and other configurations globally, ***regardless of where Docker Desktop itself is installed***
    
    - **Check if `.wslconfig` file exists**

      ```bash
      dir C:\Users\<YourUsername>\.wslconfig
      ```
      
  - **If `.wslconfig` file exists:**
    1. Open the `.wslconfig` file located in `C:\Users\<YourUsername>\.wslconfig`.
    2. Add or update the resource allocations by including the following lines:

       ```bash
       [wsl2]
       memory=10GB
       # Limits the WSL 2 VM to 10 GB of RAM *** (adjust as needed) ***
       ```

  - **If `.wslconfig` file does not exist:**
    1. Create a `.wslconfig` file in your Windows home directory in PowerShell with:
      ```bash
        notepad $env:USERPROFILE\.wslconfig
      ```    
    2. Open the newly created `.wslconfig` file and add the following configuration:
       ```bash
       [wsl2]
       memory=10GB
       # Limits the WSL 2 VM to 10 GB of RAM *** (adjust as needed) ***
       ```      
    3. You can check the that the config file is working by using the following command on the Linux terminal and reading the `Mem total` cell:
       ```bash
       free -h
       ```

  Continue with the Linux installation beneath after this.
  
</details>
  
<details>
  <summary>For Linux - Ubuntu (and WSL)</summary>
    
  - **Important:** Your Ubuntu installation **must be at least version 24 LTS**.  
    _If your current version is older, please upgrade to meet this minimum requirement._

  - **Check if Git is installed:**

    - Open your WSL shell or Ubuntu terminal.
    
    ```bash
    git --version
    ```
    - If a version is displayed, Git is installed – proceed to the next step.
    - If not, install Git by running:

      ```bash
      sudo apt update
      sudo apt install git -y
      ```
      
- **Install Additional Tools - Run all of the following commands in your WSL (Ubuntu) terminal**

  - **Ensure curl is installed**
    
      ```bash
      sudo apt update
      sudo apt install curl apt-transport-https -y
      ```
    
  - **Install GitHub CLI (gh):**
 
      ```bash
      sudo apt update
      sudo apt install gh -y
      ```

  - **Install Python (3.11 or later) & pip:**

      ```bash
      sudo apt update
      sudo apt install python3 python3-pip -y
      ```

      Verify the installations:

      ```bash
      python3 --version
      pip3 --version
      ```

  - **Install Kubernetes CLI (kubectl):**

    Version of atleast 1.28 of Kubernetes needed.

      ```bash
      # Download the latest Kubectl
      curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
      
      # Make it executable
      chmod +x ./kubectl
      
      # Move it to your user's executable PATH
      sudo mv ./kubectl /usr/local/bin/
      ```

  - **Install Kind and kustomize (as of Feb 2025 the platform setup fails with this for Linux and a manual install is recommended):**
   
      ```bash
      curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.14.0/kind-linux-amd64
      chmod +x ./kind
      sudo mv ./kind /usr/local/bin/kind
      ```

      ```bash
      curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash -s -- 5.2.1
      chmod +x ./kustomize
      sudo mv ./kustomize /usr/local/bin/kustomize
      ```
      You can verify the installation:

      ```bash
      kind version
      kustomize version
      ```

  - **Install Jupyter Notebook using pip:**

      ```bash
      pip3 install notebook
      ```

      Verify the installation:

      ```bash
      jupyter notebook --version
      ```
</details>

<details>
<summary>For MacOs </summary>
  
- macOS 10.13 or higher
- At least 20GB of free disk space
- Homebrew 
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- Git 
```
brew install git
```
- GitHub CLI (gh) 
```
brew install gh
```
- Python (3.11 or later)
```
brew install python
```
Verify installation: 
```
python3 --version
pip3 --version
```

- Kubernetes CLI (atleast 1.28 required)

```
brew install kubectl
```

- Docker  https://docs.docker.com/desktop/setup/install/mac-install/

1. Open Docker Desktop 
2. Go to settings 
3. Go to resources 
4. Increade the disk usage to 20GB


- Jupiter Notebook
```
pip3 install notebook
```
Verify installation: 
```
jupyter notebook --version
```

</details>


### Clone the main repository to your local folder

```
git clone https://github.com/OSS-MLOPS-PLATFORM/oss-mlops-platform.git
```


### Set your GitHub credentials (leave in the quotation marks they are required)
```
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Authenticate with GitHub
```
gh auth login
```
> Choose: 
> 1. GitHub.com
> 2. HTTPS
> 3. Yes 
> 4. Login with a web browser 
> 5. Copy the code from the terminal and paste it to the Github 

******

## Step 1: Installing local ML-OPS platform

### Run the setup script in the main repository's folder:

```
./setup.sh
```
> Choose: 
>   1. [5] Standalone KFP and Kserve
>   2. Install local Docker registry? - no
>   3. Install Ray? (It requires ~4 additional CPUs) - no 
>   4. Use recommended Kubernetes version
  

**The installation will take time and some of the pods can get stuck.** 

Checking the status of the pods:

```
kubectl get pods --all-namespaces
```

![Pods running](../resources/screenshots/podsRunning.png)

Ideally all the pods should be running

### Some problem solving with the local cluster


1. Deleting a pod incase of it getting stuck in a crash loop or an error:
```
kubectl delete pod -n <namespace> <pod_name>
```

The guides for this are scattered in here ./oss-mlops-platform/tree/main/tutorials/local_deployment but they predate the installer which is prefered to be used.


2. The run might fail at deploy-model step due to wine-quality inference service being already running. This can be solved by deleting the service:

```
kubectl delete inferenceservice wine-quality -n kserve-inference
```

<em><strong>Once you get all the pods running they should start up correctly each time you start the cluster again.</strong></em>

******

## Step 2: Portforwarding the Kubeflow ports

Every time you start up the cluster you have to portforward the ports from inside the containers so they can be accessed from for example your browser.

### Forward the ports

Run in the same terminal window: 
```
kubectl -n mlflow port-forward svc/mlflow 5000:5000
```

Open a new terminal window and run:

```
kubectl -n kubeflow port-forward svc/ml-pipeline-ui 8080:80
```

After this step you should be able to connect to the Kubeflow interface from http://localhost:8080/

### Default credential 
email address is `user@example.com` and the default password is `12341234`.

At this point you can test the cluster with the pipeline in a notebook for the stand alone kfp installation. Separate installation of Jupyter Notebook environment work for running the notebook. Jupyter Notebook installation guide: https://jupyter.org/install

Notebook location:
https://github.com/OSS-MLOPS-PLATFORM/oss-mlops-platform/blob/main/tutorials/demo_notebooks/demo_pipeline_standalone_kfp/demo-pipeline.ipynb


### Start the Jupiter Notebook

For MacOs and Windows (WSL):
```
jupyter notebook
```

A bit of notebook troubleshooting. Depending on the environment you are running the notebook from the environment might not recognize bash in the very first cell and you might want to try to delete the '%%bash' and add '!' in front of the 'pip install...':

```
!pip install kfp~=1.8.14
```

******

## Step 3: Creating the repositories and setting up the CI/CD pipeline with the tool

### How it works

The tool supports both **GitHub** and **GitLab** as CI/CD platforms. At the start of the tool, you will be asked to select your preferred platform. The tool then creates the configuration repository locally and pushes it to the selected platform. When creating the configuration repository the tool also asks for environmental variables which are set up as secrets. The working repository is then created from the local configuration repository.

> **Note:** You need an organization (GitHub) or a group (GitLab) where you have permissions to create and modify repositories and add secrets (Owner role for example). If you don't have the configuration repository created by the tool locally, you need to clone it to the local folder where you are trying to run the tool from.

### Run the tool on the terminal

- Navigate to the same level where the oss-mlops-project folder (but have to be outside of a repo folder) is on and run

- REASON: The tool will create repos in the folder you run the command in and you don't want to create git tracked folders within git tracked folder
    
```
oss-mlops-platform/tools/CLI-tool/create_gitrepo_devops_for_ml_work.sh
``` 

1. **Select your platform** — choose `1` for GitHub or `2` for GitLab
2. Enter the organisation/group name (you can find the exact group name inside that GitLab Group URL)
3. Enter the name for configuration repository 
   - Please use a naming convention for config repo and working repos (f.ex. `confJames` and `workJames`) 
4. Create both configuration and working repositories (option 4) 
5. Interactively create config (option 1)
6. Use default Kubeflow endpoint
7. Use default Kubeflow username
8. Use default Kubeflow password
9. You can leave remote private key empty 
10. You don't have to specify remote cluster IP
11. You can leave remote cluster username empty 
12. GitHub/GitLab asks for pasting secrets, you can skip these with `enter` if you were leaving previous steps empty 
13. Enter the name for working repository

### Configuration File

The setup script asks you about configuring secrets using a config.yaml file. You can choose from options:

1. Create a new configuration file interactively. (Steps 5-12 above)
2. You can use an existing config.yaml inputed by giving a path to it. (For example one interactively and modified by hand)

Example config.yaml:
```
KUBEFLOW_ENDPOINT: "http://localhost:8080"
KUBEFLOW_USERNAME: "user@example.com"
KUBEFLOW_PASSWORD: "12341234"
REMOTE_CLUSTER_SSH_PRIVATE_KEY_PATH: "your/ssh/key/file/path"
REMOTE_CLUSTER_SSH_IP: "192.168.1.1"
REMOTE_CLUSTER_SSH_USERNAME: "user"
```

The scripts sets the secrets on the organization/group level. You can set repository-level secrets that take precedent over organization-level ones if needed.
If a non-exact path for the SSH key file is passed, the script will search for the file containing the SSH key across the entire user home directory. This can be very slow on a populated drive (e.g. running the install script on bare metal Linux or MacOS).

******

## Step 4: Setting up GitHub Actions with ARC and Optional Local Runner

### Option A: GitHub Actions with ARC (recommended)

ARC (Actions Runner Controller) runs GitHub Actions jobs inside the Kubernetes cluster installed in Step 1. This is the recommended setup for the generated GitHub development workflows, which use the `arc-mlops` runner scale set.

Before installing ARC:

1. Make sure the local Kubernetes cluster from Step 1 is running.
2. Set `GITHUB_CONFIG_URL` in `config.env` to the GitHub organization or working repository that will run the workflows. For example:

   ```bash
   GITHUB_CONFIG_URL="https://github.com/<OWNER>/<WORKING_REPOSITORY>"
   ```

   The value in `config.env` currently points to the platform repository; change it if your working repository is elsewhere. You can also override it for one installation by running `GITHUB_CONFIG_URL="https://github.com/<OWNER>/<WORKING_REPOSITORY>" ./setup.sh`.
3. Have a GitHub **classic personal access token (PAT)** ready with the required access to manage runners for that repository or organization. The setup prompts for it without echoing it and does not save the token in the configuration file. Do not commit or share the token.
4. Choose one of these installation methods:

   - **During a fresh platform installation (recommended):** Run `./setup.sh` from the platform repository root. Choose the desired platform deployment and answer **yes** to **“Install the in-cluster GitHub Actions runner (ARC)?”**. Enter the PAT when prompted. The setup installs Helm if needed and installs ARC after the Kubernetes platform.
   - **On an existing cluster:** Make sure `kubectl` is connected to the cluster and Helm is installed, then run the dedicated installer from the platform repository root. It prompts for the PAT without echoing it:

     ```bash
     read -s -p "GitHub classic PAT: " GITHUB_PAT
     echo
     export GITHUB_PAT
     GITHUB_CONFIG_URL="https://github.com/<OWNER>/<WORKING_REPOSITORY>" ./scripts/install_arc_runner.sh
     unset GITHUB_PAT
     ```

     The installer reads the ARC scale-set settings from `.platform/.config` when present, otherwise from `config.env`. The `GITHUB_CONFIG_URL` environment value shown above overrides the configured URL for this invocation. The PAT is passed to Kubernetes as a Secret and is not written to either configuration file.

The default runner scale set name is `arc-mlops`, matching the generated development workflows. To use a different name, update `ARC_RUNNER_SCALE_SET_NAME` in `config.env` and set the same value in the working repository's development workflows (`runs-on`).

Check that the controller and runner are ready:

```bash
kubectl get pods --namespace arc-system
kubectl get pods --namespace arc-runners
```

In GitHub, open the working repository's **Actions** tab to see job status and logs. The runner scale set only accepts jobs from the repository configured in `GITHUB_CONFIG_URL`, or from repositories in the configured organization if you used an organization URL.

### Optional: GitHub self-hosted runner on your local machine

Use this instead of ARC if you prefer to run a GitHub Actions runner directly on your computer. It is not required when ARC is installed.

1. In GitHub, open your working repository's **Settings > Actions > Runners**.
2. Select **New self-hosted runner**, choose the appropriate Linux x64 image, and follow the displayed commands in your WSL/Ubuntu terminal if you are on Windows.
3. Keep the runner process running while you want it to accept jobs. After a restart, go to the `actions-runner/` directory and run:

   ```bash
   ./run.sh
   ```

The runner is registered to the repository or organization selected during setup. To move it, remove it from that location in GitHub and register it again for the new target.
The generated development workflows use `runs-on: arc-mlops`; if you choose this local runner instead of ARC, change `runs-on` to `self-hosted` (or to the label you assigned) in those workflows in the working repository.

---

### Option B: GitLab CI/CD with a Kubernetes runner (recommended)

GitLab's equivalent to GitHub ARC is **GitLab Runner with the Kubernetes executor**. It runs GitLab CI jobs as temporary pods in the Kubernetes cluster, so the jobs can reach Kubeflow through its in-cluster service address. Install it after Step 1, while the cluster is running.

#### 1. Create a GitLab project runner

1. In your working project on GitLab, open **Settings > CI/CD > Runners** and select **New project runner**.
2. Add the tag `kubernetes` and allow untagged jobs, then create the runner.
3. Copy the runner authentication token (`glrt-...`). Treat it as a secret; do not commit it or share it.

The generated development pipeline requires the `kubernetes` tag. The generated staging and production pipelines are untagged, so enable **Run untagged jobs** on the project runner if it should also run those pipelines.

#### 2. Install GitLab Runner in Kubernetes

From the platform repository root, run the installer while your Kubernetes cluster is running:

```bash
./scripts/install_gitlab_runner.sh
```

When prompted, paste the runner authentication token (`glrt-...`) from GitLab. The token is entered without echo and stored in a Kubernetes Secret, not in a Helm values file or the repository. The installer uses the official GitLab Runner Helm chart (version `0.94.3` by default) and the Kubernetes executor. Runner tags and the untagged-job setting are controlled by the project runner settings in GitLab, so make sure the runner has the `kubernetes` tag and enable **Run untagged jobs** if it should also run staging and production pipelines.

For self-managed GitLab, set `GITLAB_URL` before running the script:

```bash
GITLAB_URL="https://gitlab.example.com" ./scripts/install_gitlab_runner.sh
```

The script can also receive the token through `GITLAB_RUNNER_TOKEN`, but prompting is preferred to avoid exposing it in shell history. The chart version, namespace, release name, and Secret name can be changed with `GITLAB_RUNNER_CHART_VERSION`, `GITLAB_RUNNER_NAMESPACE`, `GITLAB_RUNNER_RELEASE`, and `GITLAB_RUNNER_SECRET`.

Verify that the runner pod is ready:

```bash
kubectl get pods --namespace gitlab-runner
```

#### Optional: Run GitLab Runner locally with the Shell executor

Use this instead of the Kubernetes runner only if you specifically want CI jobs to run directly on your computer. With the Shell executor, jobs use the host's Python environment; the provided staging and production pipelines require Python 3.8.

Install Python 3.8 on Ubuntu/WSL:

```bash
sudo apt-get install software-properties-common -y
sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt-get update
sudo apt-get install python3.8 python3.8-venv python3.8-distutils -y
python3.8 --version
```

Install the GitLab Runner binary and set it up as a user service:

```bash
sudo curl -L --output /usr/local/bin/gitlab-runner \
  "https://s3.dualstack.us-east-1.amazonaws.com/gitlab-runner-downloads/latest/binaries/gitlab-runner-linux-amd64"
sudo chmod +x /usr/local/bin/gitlab-runner
gitlab-runner install --user-service --working-directory="$HOME"
```

In the GitLab project, create a project runner as above, then register it with the authentication token:

```bash
gitlab-runner register --url https://gitlab.com --token <RUNNER_AUTH_TOKEN>
```

When prompted for the executor, enter `shell`. Run the runner in a terminal while you want it to accept jobs:

```bash
gitlab-runner run
```

The generated development pipeline has the `kubernetes` tag. For this local runner, configure that same tag on the runner in GitLab (or change the pipeline tag to match). Enable untagged jobs if you also want to run the generated staging and production pipelines.

---

**Post setup**

![Tooling diagram](../resources/diagrams/toolingDiagram.png)

The repository and CI/CD pipelines look like this after the default configuration installation. The staging branch is identical to the production branch. The default files can be found and changed in [CLI-tool/files/](./files/) folder.

******

## Step 5: Starting runs on the ML-OPS platform instances 

To test the notebook-based pipelines: 
- Make a commit that modifies a file in the notebook folder on the choosen branch
- The pipeline will start by executing the notebook-based workflow

To test the source code-based pipelines:
- Make a commit in a scr folder that modifies Python files on the choosen branch
- The pipeline will start by executing the source code-based workflow


> If the change is made on the development branch, it will trigger a run on the local installation  
> If the change is on the staging or production branch, it will trigger a run on the full installation

If everything is in order, pushing a change to your working repository starts the configured runner: GitHub ARC or GitLab's Kubernetes executor runs jobs in the local Kubernetes cluster. The optional GitHub self-hosted runner or GitLab Shell executor runs jobs directly on your computer.

### Verifying the run and debugging

1. **Checking CI/CD UI:**

   - **GitHub Actions:** Open the working repository and click on the `Actions` tab. Find the latest run and check if it has started successfully. If the run failed, open it to check the logs and debug.

   - **GitLab CI/CD:** Open the working repository and click on `Build > Pipelines` from the left sidebar. Find the latest pipeline and check its status. If it failed, click into the job to view logs and debug.

   ![GitHub Actions tab](../resources/screenshots/GitHubActionSuccess.png)

2. **Checking Kubeflow Pipeline UI:**
    - Open the Kubeflow instance on [localhost:8080](http://localhost:8080/)
    - Navigate to the runs tab and find the pipeline run triggered by your latest commit
    - Monitor the execution and logs to confirm it is running as expected
  
   ![Kubeflow Pipeline UI](../resources/screenshots/succesfulRun.png)

3. **If the run hasn't started:**
    - Verify that the commit was pushed to the correct branch
    - Ensure the CI/CD workflow is configured correctly
    - Check the logs in GitHub Actions / GitLab CI UI and Kubeflow UI for error messages
    - **GitHub with ARC:** Check that the ARC controller and runner pods are ready in the `arc-system` and `arc-runners` namespaces.
    - **Optional local GitHub runner:** Make sure the `./run.sh` process is running in the `actions-runner/` directory.
    - **GitLab Kubernetes runner:** Check that the runner pod is ready in the `gitlab-runner` namespace; also check for job pods in that namespace. If it is not installed yet, run `./scripts/install_gitlab_runner.sh` from the platform repository.
    - **Optional local GitLab runner:** Make sure the `gitlab-runner run` process is still running in your terminal.

### Possible problems

**GitHub Actions:** If commit fails due to the wrong python version, go to `.github/workflows` → `run-notebook-in-development-environment.yml`, and delete this part of the code: 
```yaml
  with:
      python-version: 3.8
```

**GitLab CI/CD with the local Shell executor:** If the runner fails with `externally-managed-environment` when installing pip packages, verify that Python 3.8 is installed and available to the runner. See [the optional local GitLab runner setup](#optional-run-gitlab-runner-locally-with-the-shell-executor).