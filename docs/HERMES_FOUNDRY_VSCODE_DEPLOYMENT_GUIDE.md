# Hermes Foundry Deployment from VS Code

Plain-English deployment guide for `hermes_foundry_deployment`

Repository: https://github.com/bwiley1989/hermes_foundry_deployment
Original Microsoft Build demo: https://github.com/microsoft/Build26-BRK243-claw-and-agent-harness-in-microsoft-foundry
Reference demo video: https://youtu.be/e_ZJy3RsNkg

---

## 1. What this repository is, in plain English

This repository is a Microsoft Build demo showing how an AI agent can run inside Microsoft Foundry instead of only running on your laptop.

The most relevant folder for your Hermes plan is:

`src/Hermes-Foundry`

That folder is a proof-of-concept for running Hermes through Azure AI Foundry.

Think of it like this:

- VS Code is your control center.
- Azure Developer CLI (`azd`) creates the Azure resources.
- Microsoft Foundry hosts the remote agent.
- Docker packages the Hermes agent into a container image.
- Azure Container Registry stores that image.
- Foundry runs the image as a hosted agent.
- Your local Hermes TUI connects to the hosted Foundry agent.
- The actual agent work happens inside the Foundry sandbox, not on your laptop.

In normal Hermes, tools run on the machine where Hermes is installed. In this Foundry version, the tools run inside the Foundry-hosted sandbox. That means files, shell commands, memory, sessions, and generated artifacts live in the Foundry session filesystem.

---

## 2. Important warning before deploying

This repo is Build/demo code, not a polished one-click production installer.

Expect preview behavior because it uses:

- Azure AI Foundry hosted agents
- Azure Developer CLI AI agent extension
- A pinned Hermes submodule branch
- A Dockerized hosted-agent wrapper
- Preview Foundry invocation APIs

You should deploy this first into a test subscription/resource group, not production.

---

## 3. What will be created in Azure

When you run `azd up` from `src/Hermes-Foundry`, the deployment is designed to create or configure:

1. Resource group
   - A container for all Azure resources for this deployment.

2. Azure AI Foundry / AI Services account
   - The AI service backing the Foundry project.

3. Azure AI Foundry project
   - The project where the hosted agent lives.

4. Model deployments
   - Defaults in the repo are `gpt-5.4` and `gpt-5.4-mini` in `westus2` using `DataZoneStandard` capacity.
   - If those are not available in your tenant/region, you must change the model settings before deployment.

5. Azure Container Registry
   - Stores the Docker image containing Hermes and the hosted-agent wrapper.

6. Hosted Foundry agent
   - Runs the Python `agent/main.py` server.
   - That server starts Hermes as a child process when the TUI sends work.

7. Managed identity and role assignment
   - The hosted agent gets its own Azure identity.
   - Post-deploy hooks grant it the `Cognitive Services OpenAI User` role so it can call the model without storing API keys.

---

## 4. Recommended local setup

Best option if you are on Windows:

Use VS Code with WSL Ubuntu.

Why: the Hermes Foundry folder uses bash scripts like `scripts/init-hermes.sh` and `scripts/run-foundry-tui-remote.sh`. These are easiest from Linux/WSL.

You can still use PowerShell for some Azure commands, but WSL will be smoother.

---

## 5. Prerequisites checklist

Install these before starting.

### Required accounts and permissions

You need:

- A GitHub account with access to your copied repo.
- An Azure subscription.
- Permission to create resource groups and Azure AI resources.
- Permission to assign Azure roles, or an admin who can do that part.
- Access/quota for a Foundry chat model in your selected region.

### Local software

Install:

1. VS Code
   - https://code.visualstudio.com/

2. VS Code extensions
   - Azure Resources
   - Azure Developer CLI
   - Docker
   - Python
   - GitHub Pull Requests and Issues, optional
   - Remote Development / WSL, if using Windows

3. Git
   - https://git-scm.com/downloads

4. Azure CLI
   - https://learn.microsoft.com/cli/azure/install-azure-cli

5. Azure Developer CLI (`azd`)
   - https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd

6. Docker Desktop
   - Required locally for some workflows.
   - The repo also uses remote Docker build through Azure for deployment.

7. Python 3.11 or newer

8. Node.js and npm
   - Required for the Hermes React/Ink TUI.

9. `uv` Python package manager
   - Install with:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

10. Azure Developer CLI AI agent extension

```bash
azd extension install azure.ai.agents
```

---

## 6. Clone your copied GitHub repo

Open VS Code.

If using WSL:

1. Open VS Code.
2. Press `Ctrl+Shift+P`.
3. Choose `WSL: New Window`.
4. Open a WSL terminal in VS Code.

Clone the repository with submodules:

```bash
git clone --recurse-submodules https://github.com/bwiley1989/hermes_foundry_deployment.git
cd hermes_foundry_deployment/src/Hermes-Foundry
```

If you already cloned without submodules, run:

```bash
git submodule update --init --recursive
```

Then run the helper script:

```bash
./scripts/init-hermes.sh
```

What this does:

- Makes sure the Hermes source code submodule exists under `third_party/hermes`.
- Checks out the Foundry-specific Hermes branch used by the demo.

---

## 7. Sign in to Azure

Run both sign-ins from the VS Code terminal:

```bash
az login
azd auth login
```

If you have multiple Azure subscriptions, list them:

```bash
az account list --output table
```

Set the subscription you want:

```bash
az account set --subscription "YOUR SUBSCRIPTION NAME OR ID"
```

---

## 8. Create an Azure Developer CLI environment

From this folder:

```bash
cd hermes_foundry_deployment/src/Hermes-Foundry
```

Create/select an azd environment:

```bash
azd env new hermes-foundry-dev
```

Set your Azure region:

```bash
azd env set AZURE_LOCATION westus2
```

The repo defaults to `westus2`. You can use another region, but the model you choose must be available there.

---

## 9. Choose the model before deployment

The repo defaults are:

```bash
AZURE_FOUNDRY_MODEL_DEPLOYMENT_NAME=gpt-5.4
AZURE_FOUNDRY_MODEL_NAME=gpt-5.4
AZURE_FOUNDRY_MODEL_VERSION=2026-03-05
AZURE_FOUNDRY_MODEL_SKU_NAME=DataZoneStandard
AZURE_FOUNDRY_MODEL_SKU_CAPACITY=100

AZURE_FOUNDRY_AUX_MODEL_DEPLOYMENT_NAME=gpt-5.4-mini
AZURE_FOUNDRY_AUX_MODEL_NAME=gpt-5.4-mini
AZURE_FOUNDRY_AUX_MODEL_VERSION=2026-03-17
AZURE_FOUNDRY_AUX_MODEL_SKU_NAME=DataZoneStandard
AZURE_FOUNDRY_AUX_MODEL_SKU_CAPACITY=50
```

If your Azure tenant does not have access/quota for those exact models, deployment may fail.

In plain English: Azure must know what model to deploy, what version, and how much capacity to allocate.

If you want to use a different Foundry model, set these before `azd up`:

```bash
azd env set AZURE_FOUNDRY_MODEL_DEPLOYMENT_NAME "your-deployment-name"
azd env set AZURE_FOUNDRY_MODEL_NAME "your-model-name"
azd env set AZURE_FOUNDRY_MODEL_VERSION "your-model-version"
azd env set AZURE_FOUNDRY_MODEL_SKU_NAME "GlobalStandard"
azd env set AZURE_FOUNDRY_MODEL_SKU_CAPACITY "10"
```

For the first deployment, you can also disable the auxiliary model if you want fewer moving parts:

```bash
azd env set AZURE_FOUNDRY_AUX_MODEL_DEPLOYMENT_NAME ""
```

Recommended first attempt:

- Use the repo defaults if your subscription has quota.
- If not, open Microsoft Foundry model catalog, choose an available chat model, and set the variables above to match that model.

---

## 10. Deploy to Azure

From:

```bash
hermes_foundry_deployment/src/Hermes-Foundry
```

Run:

```bash
azd up
```

What `azd up` does:

1. Reads `azure.yaml`.
2. Provisions Azure resources from the Bicep templates in `infra/`.
3. Creates or connects the Foundry project.
4. Creates model deployments.
5. Renders a Hermes config file into `agent/hermes-defaults/config.yaml`.
6. Builds the Docker image for the hosted agent.
7. Pushes that image to Azure Container Registry.
8. Publishes the Foundry hosted agent.
9. Grants the hosted agent identity access to the AI model.

This can take a while. The container build and Foundry agent publish are usually the slower parts.

---

## 11. How Hermes is installed by this repo

This repo does not install Hermes globally on your laptop in the usual way.

Instead:

- Hermes source code is pulled into `src/Hermes-Foundry/third_party/hermes` as a Git submodule.
- The Dockerfile copies that Hermes source into the hosted-agent image.
- During image build, the Dockerfile runs:

```dockerfile
pip install --no-cache-dir /app/third_party/hermes
```

That means Hermes is installed inside the Foundry-hosted container.

The local TUI uses the same Hermes source folder to render the UI and communicate with the remote Foundry agent.

---

## 12. Run the local Hermes TUI against the remote Foundry agent

After `azd up` succeeds, run:

```bash
az login
./scripts/run-foundry-tui-remote.sh
```

What happens:

- Your laptop starts the Hermes TUI.
- The TUI authenticates to Azure using your `az login` identity.
- It connects to the hosted Foundry Hermes agent.
- Your prompts are sent to Foundry.
- Tool execution happens in the Foundry sandbox.

To create/use a separate named session, pass a name:

```bash
./scripts/run-foundry-tui-remote.sh test-session-1
```

This is useful if a session gets stuck or if you want a clean sandbox.

---

## 13. What the video demo is showing conceptually

The referenced Microsoft Build video is titled:

`Claw and agent harness in Microsoft Foundry | BRK243`

The visible video description says it covers:

- Multi-agent systems built on Microsoft Foundry.
- Claw agent patterns.
- Hosted agents architecture.
- Long-running agents with triggers.
- State management.
- File access in Foundry.
- Coding agents integrating into multi-agent workflows.
- Operating these systems with observability and evaluations.

The Hermes Foundry portion of the repo aligns with those ideas by putting Hermes into a hosted Foundry agent runtime with persistent per-user sessions and remote tool execution.

Note: I could not retrieve the full YouTube transcript from the automation environment because YouTube blocked transcript/video extraction as bot traffic. This guide uses the repository contents plus the public title/description visible on YouTube.

---

## 14. How to confirm deployment worked

### Check azd outputs

```bash
azd env get-values
```

Look for values like:

- `AZURE_AI_PROJECT_ENDPOINT`
- `AZURE_FOUNDRY_BASE_URL`
- `AGENT_HERMES_FOUNDRY_AGENT_ENDPOINT`
- `AGENT_HERMES_FOUNDRY_AGENT_INVOCATIONS_ENDPOINT`
- `AGENT_HERMES_FOUNDRY_AGENT_VERSION`

### Show hosted agent details

```bash
azd ai agent show --output json
```

### Run remote TUI

```bash
./scripts/run-foundry-tui-remote.sh
```

Try a simple prompt:

```text
What environment are you running in, and what is your current working directory?
```

Expected result:

The agent should indicate it is running in a Linux-like remote environment, and shell/file operations should reflect the Foundry sandbox, not your local laptop.

---

## 15. Common problems and fixes

### Problem: `azd: command not found`

Install Azure Developer CLI.

### Problem: `azd ai agent` command not found

Install the AI agent extension:

```bash
azd extension install azure.ai.agents
```

### Problem: model deployment fails

Likely cause:

- The default model is not available in your region.
- Your subscription lacks quota.
- The model version/SKU is not supported.

Fix:

- Open Azure AI Foundry model catalog.
- Pick a model available to your subscription.
- Set `AZURE_FOUNDRY_MODEL_*` values before running `azd up` again.

### Problem: role assignment fails

Likely cause:

You do not have permission to assign Azure roles.

Fix:

Ask an Azure admin to grant your account User Access Administrator or Owner temporarily, or have them run the role assignment step.

### Problem: `third_party/hermes` is empty

Run:

```bash
git submodule update --init --recursive
./scripts/init-hermes.sh
```

### Problem: Docker build says `agent/hermes-defaults/config.yaml is missing`

The config file is generated by azd hooks.

Try:

```bash
azd provision
azd package --all
azd deploy --all
```

Or run:

```bash
./scripts/render-hermes-config.sh
```

But `render-hermes-config.sh` requires azd environment values from provisioning.

### Problem: remote TUI says to run `az login`

Run:

```bash
az login
```

The local proxy uses your Azure login token to identify you and connect to your per-user Foundry session.

### Problem: deployed agent cannot call the model

Likely cause:

The hosted agent managed identity does not have `Cognitive Services OpenAI User` on the AI Services account.

The repo tries to assign this in the post-deploy hook. If it failed, check:

```bash
azd ai agent show --output json
```

Find the hosted agent principal ID, then grant it the role on the AI Services account.

---

## 16. How to update and redeploy after changes

If you change code, config, or model settings:

```bash
azd deploy --all
```

If you changed infrastructure or model deployment settings:

```bash
azd up
```

If you want to tear everything down:

```bash
azd down
```

Be careful: this deletes the Azure resources for the azd environment.

---

## 17. Best first deployment path

If I were deploying this clean from VS Code, I would do this:

```bash
git clone --recurse-submodules https://github.com/bwiley1989/hermes_foundry_deployment.git
cd hermes_foundry_deployment/src/Hermes-Foundry
./scripts/init-hermes.sh
az login
azd auth login
azd extension install azure.ai.agents
azd env new hermes-foundry-dev
azd env set AZURE_LOCATION westus2
azd up
./scripts/run-foundry-tui-remote.sh
```

If the model deployment fails, I would then set a model that is available in your Foundry tenant and rerun:

```bash
azd up
```

---

## 18. Mental model for you as the operator

You are not deploying a normal website.

You are deploying a remote AI worker.

The local VS Code/terminal is only used to:

- Authenticate to Azure.
- Provision the Foundry environment.
- Build/publish the hosted-agent image.
- Start a local TUI that talks to the remote worker.

The agent itself runs in Foundry.

That is the main difference from a normal Hermes install.
