# WORKSHOP: Observe, Protect & Optimize your AI Agents With Microsoft Foundry Control Plane

## Session Description

This hands-on workshop demonstrates how to build and operate an observable AI agent with Microsoft Foundry. You will create a travel assistant, add tools and agent workflows, capture traces, evaluate quality and safety, and run adversarial red-team scans. The labs use both the Foundry portal and the Azure AI Projects SDK so you can follow the agent lifecycle from setup through iterative improvement.

## Application Scenario

The labs use **Contoso Travel**, a fictional travel agency that wants an AI assistant to answer travel questions and help plan trips. In the code-first path, the assistant uses Python function tools to search the sample flight, hotel, and car-rental data in `labs/data/contoso-travel/`. The workshop focuses on agent behavior and operations; it is not a production travel booking system.

## Getting Started

Start with the [Lab Setup guide](./labs/notebooks/0-setup/lab-00-setup-project.md) to create the Azure resources, then follow the [workshop guide](./labs/README.md) to configure Codespaces and choose a development path.

## Workshop Outline

The workshop has three stages:
1. **Project setup** in the Microsoft Foundry portal (shared by both paths).
1. **Code-first with the Foundry SDK**: follow the notebooks and write the agent workflow yourself.
1. **Code-first with Foundry Skills**: use an AI coding assistant to guide development and exploration.

Complete project setup, then choose either code-first path. The SDK notebooks are the reproducible, step-by-step route; the Skills path is AI-assisted and may be less deterministic.

Both paths use the same Foundry project and focus on prompt agents, tracing, evaluation, and red teaming.

<br/>


### Project Setup - With Foundry Portal

Here's what you'll achieve by completing this lab:

1. Explore the new Foundry UI and onboarding help
1. Experience the streamlined agent creation workflow
1. Create a Foundry project with an agent, model & app insights

Before writing code, use the portal agent to explore the built-in observability features: inspect a trace, run an evaluation, and start a red-team scan.

**Then, it's time to move from plan to prototype** and go code-first!


### Path 1: Code-First - With Foundry SDK

This is the structured, hands-on path. The Python notebooks create a Contoso Travel prompt agent, add local data-backed tools, orchestrate specialist agents, export traces, run evaluations, and perform red-team testing.

See the [Prompt Agents guide](./labs/notebooks/1-prompt-agents/README.md) for the notebook sequence.


### Path 2: Code-First - With Foundry Skills

This path uses Foundry Skills in a coding assistant to guide development and observability tasks. It is an AI-assisted, less deterministic alternative to following each SDK notebook directly.

The Skills path is still evolving and may change with the extension and skill versions.

For environment setup and workshop sequencing, see the [workshop guide](./labs/README.md).

<br/>

## Azure Services and Architecture

| Service | How the workshop uses it |
|---|---|
| **Microsoft Foundry project / Azure AI Services** | Hosts the project endpoint and prompt agents created in the portal and through the Azure AI Projects SDK. |
| **Model deployment in Foundry** | Supplies the language model used by the agents. Deploy a model in the portal and set its deployment name in the local environment configuration. |
| **Foundry evaluations and red teaming** | Evaluates agent outputs for quality and safety, and runs configured adversarial scans against the agent. |
| **Azure Monitor / Application Insights** | Receives OpenTelemetry traces from the tracing lab and lets you inspect agent and tool execution. Link an Application Insights resource to the Foundry project. |
| **Microsoft Entra ID and Azure CLI** | The setup script uses `az login` to discover project settings; the SDK notebooks use `DefaultAzureCredential` for Azure authentication. |

At a high level, the workflow is:

```text
Portal setup and model deployment
        |
        v
Foundry prompt agent <--- Python tools over sample Contoso Travel CSV data
        |
        +--> OpenTelemetry traces --> Application Insights
        +--> Foundry evaluations --> quality and safety results
        +--> Foundry red teaming --> adversarial test results
```

## Implementation and Deployment Workflow

1. **Create the Azure resources.** In the Foundry portal, create a project in a resource group, deploy a supported model, create a starter agent, and link Application Insights. Follow [Lab 00](./labs/notebooks/0-setup/lab-00-setup-project.md).
1. **Prepare the development environment.** Fork the repository and open it in GitHub Codespaces, or use the provided devcontainer locally. The container config installs Python, Azure CLI, Azure Developer CLI, and the VS Code extensions used by the workshop.
1. **Configure access.** In the terminal, run `bash labs/notebooks/setup-env.sh`. Sign in with Azure CLI when prompted and select the resource group containing the Foundry project. The script discovers the project endpoint, model deployment, and (when available) Application Insights settings and writes them to `labs/notebooks/.env`.
1. **Build the agent.** Install dependencies from `requirements.txt` if they are not already installed. Open the notebooks under `labs/notebooks/1-prompt-agents/` and run cells in order. The Azure AI Projects SDK creates and invokes agents in the Foundry project; Python function tools search the checked-in sample CSV data.
1. **Observe and improve.** In the tracing notebook, configure OpenTelemetry and send telemetry to Application Insights. Run the evaluation and red-teaming notebooks, review results in Foundry, then refine the instructions, tools, or workflow and repeat.
1. **Clean up.** When finished, delete the workshop resource group if it is no longer needed and stop the Codespace.

### What gets deployed?

The Azure deployment in this workshop is the **Foundry project, model deployment, and managed prompt agents**. The SDK notebooks run from the Codespace or local Python environment and call the Foundry project. This repository does not include infrastructure-as-code templates, a separately hosted web application/API, or a CI/CD deployment pipeline. The devcontainer's Azure CLI and Azure Developer CLI are developer tools; they do not automatically provision the project.

Keep credentials local. The setup script may place a model API key and telemetry connection string in `labs/notebooks/.env`; this file is git-ignored. Do not copy secrets into notebooks or commit them.

## Repository Layout

| Path | Contents |
|---|---|
| `labs/notebooks/0-setup/` | Portal project setup and Codespaces instructions. |
| `labs/notebooks/1-prompt-agents/` | SDK notebooks for setup, agent creation, tools, workflows, tracing, evaluation, and red teaming. |
| `labs/data/contoso-travel/` | Fictional travel inventory and evaluation samples used in the labs. |
| `.devcontainer/` | Reproducible Codespaces/devcontainer configuration. |
| `requirements.txt` | Python SDK, telemetry, notebook, and agent framework dependencies. |

## Relevant Resources 

The figure below provides a great visual representation of the _Foundry Control Plane_ capabilities. It combines capabilities for _security, compliance, fleet management and observability_ into a unified role-aware management interface accessed through the Microsoft Foundry portal.  

In this workshop, we focus mostly on the _Observability_ features (tracing, evaluations, metrics) and explore _red teaming_ in the context of _adversarial testing_ that aligns with both evaluations (how) and security (why) components of Foundry Control Plane. Use the linked resources to learn more about individual features:

| Resource | Description |
|----------|-------------|
| [Foundry Control Plane Overview](https://learn.microsoft.com/en-us/azure/foundry/control-plane/overview?view=foundry) | Enterprise-wide visibility, governance, and control of AI agents, models & tools |
| [Observability Overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/observability?view=foundry) | Monitor, understand, and troubleshoot your AI agents |
| [Agent Tracing Overview](https://learn.microsoft.com/en-us/azure/foundry/observability/concepts/trace-agent-concept?view=foundry) | OpenTelemetry (OTel) protocols & semantic conventions support in Foundry |
| [Evaluations Overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/built-in-evaluators?view=foundry) | Built-in and custom evaluators for quality, safety & agentic performance |
| [Red Teaming Overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/ai-red-teaming-agent?view=foundry) | Adversarial testing for targeted risk categories & attack strategies |

![FCP](./labs/assets/foundry-control-plane.png)

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit [Contributor License Agreements](https://cla.opensource.microsoft.com).

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft
trademarks or logos is subject to and must follow
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's policies.