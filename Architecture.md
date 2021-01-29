## High Level Architecture

![Architecture](Orbit-WorkBench-Arch.svg "Architecture")

## Components

Orbit Workbench is built through a composition of several components with specific scopes, based on different programming languages and sometimes relying on conflicting dependencies. So, in the end, this repository is a [monorepo](https://en.wikipedia.org/wiki/Monorepo) tying up all components around to deliver a solid and integrated data environment.

| Component | Description | Technologies |
|-----------|-------------|--------------|
| [**CLI**](https://github.com/awslabs/aws-orbit-workbench/blob/main/cli/) | Deploy/destroy the infrastructure and all others components | CDK, Kubectl, Eksctl |
| [**JupyterHub**](https://github.com/awslabs/aws-orbit-workbench/blob/main/images/jupyter-hub/) | JupyterHub application (Server/Hub side)| JupyterHub |
| [**JupyterUser**](https://github.com/awslabs/aws-orbit-workbench/blob/main/images/jupyter-user/) | JupyterHub application (client side) and all Jupyterlab extensions | JupyterLab, React.js |
| [**LandingPage**](https://github.com/awslabs/aws-orbit-workbench/blob/main/images/landing-page/) | Orbit Workbench Landing Page application | React.js |
| [**SDK**](sdk/) | Python package to interact with Orbit Workbench programmatically | Python3 |
