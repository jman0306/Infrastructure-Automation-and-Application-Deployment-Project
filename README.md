# Infrastructure Automation and Application Deployment

An Infrastructure as Code (IaC) project focused on automating infrastructure configuration and Java application deployment using Ansible, VMware, and Linux.

**Technologies:** Ansible · VMware · Linux · Java · Apache Tomcat · YAML · Infrastructure as Code (IaC)

[View Repository](https://github.com/jman0306/Infrastructure-Automation-and-Application-Deployment-Project)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Technology Stack](#technology-stack)
- [Architecture and Workflow](#architecture-and-workflow)
- [Repository Structure](#repository-structure)
- [Key Capabilities](#key-capabilities)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Execution Guide](#execution-guide)
- [Validation and Testing](#validation-and-testing)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)
- [Disclaimer](#disclaimer)

## Project Overview

This project explores how infrastructure provisioning, server configuration, and application deployment can be organized into repeatable automation workflows.

Using Ansible playbooks and YAML-based configuration, the project coordinates infrastructure and application setup tasks in a VMware-based environment. The workflow covers Linux environment configuration, Java installation, Apache Tomcat setup, and application deployment.

The main objective is to reduce repetitive manual administration, improve configuration consistency, and make deployment procedures easier to execute and maintain.

## Objectives

- Apply Infrastructure as Code principles to infrastructure and server configuration.
- Automate administrative tasks using Ansible playbooks.
- Organize deployment parameters using structured YAML configuration files.
- Configure Linux environments for Java application execution.
- Automate Apache Tomcat installation and application deployment.
- Validate configuration and deployment outcomes.
- Improve the repeatability and maintainability of infrastructure workflows.

## Technology Stack

| Technology | Purpose |
|---|---|
| Ansible | Configuration management and task automation |
| VMware | Virtualization environment |
| Linux | Server operating system and application runtime environment |
| Java | Application runtime and execution environment |
| Apache Tomcat | Java web application server |
| YAML | Playbooks and configuration variables |
| Git and GitHub | Source control and project documentation |

## Architecture and Workflow

The project follows an infrastructure automation workflow that connects environment preparation, server configuration, and application deployment.

```mermaid
flowchart TD
    A[Ansible Control Node] --> B[Ansible Playbooks]
    B --> C[VMware Virtualized Environment]
    C --> D[Linux Server]
    D --> E[Java Installation and Configuration]
    E --> F[Apache Tomcat Setup]
    F --> G[Application Deployment]
    G --> H[Deployment Validation]
```

### Workflow Stages

1. **Automation orchestration:** Ansible playbooks define the sequence of infrastructure and application configuration tasks.
2. **Infrastructure environment:** VMware provides the virtualized environment used by the project.
3. **Server configuration:** The Linux environment is prepared to support the target application.
4. **Runtime setup:** Java is installed and configured as required by the application.
5. **Application server configuration:** Apache Tomcat is installed or configured for application execution.
6. **Deployment and validation:** The application is deployed and its resulting state is checked using the validation procedures implemented in the project.

The exact execution order and required parameters depend on the individual playbooks and the target environment.

## Repository Structure

```text
Infrastructure-Automation-and-Application-Deployment-Project/
├── playbooks/
├── group_vars/
├── archivos/
├── Pruebas funcionamiento/
├── .gitignore
└── README.md
```

| Directory or file | Purpose |
|---|---|
| `playbooks/` | Ansible playbooks defining automation tasks |
| `group_vars/` | Group-level variables used to configure automation behavior |
| `archivos/` | Supporting files used by the automation workflows |
| `Pruebas funcionamiento/` | Project validation and functional testing materials |
| `.gitignore` | Files and local configuration excluded from version control |
| `README.md` | Project documentation and usage instructions |

## Key Capabilities

### Infrastructure Automation

Uses Ansible to define repeatable configuration procedures and coordinate tasks across the target environment.

### Configuration Management

Uses YAML-based variables and structured automation files to organize configuration parameters separately from task execution.

### Linux Server Preparation

Automates server configuration required to prepare the target environment for Java-based application deployment.

### Java and Apache Tomcat Deployment

Coordinates runtime and application server setup to support Java web application deployment.

### Validation and Troubleshooting

Includes project testing materials to support verification of the configured environment and deployment workflow.

## Prerequisites

The following components are required or may be needed, depending on the playbook being executed:

- Ansible installed on a supported control node.
- Access to the target VMware environment and the necessary permissions.
- A Linux virtual machine or a supported workflow for provisioning one.
- SSH connectivity and appropriate authentication for remote Linux administration.
- Network access to required software packages and application artifacts.
- Java and Apache Tomcat installation packages, or access to repositories from which they can be installed.
- The application artifact and configuration values required by the deployment playbooks.

**Compatibility note:** Confirm the required versions of Ansible, VMware, Linux, Java, and Apache Tomcat against the modules and configuration files in the repository before execution.

## Configuration

Before running the automation, review the variables and supporting files in the repository.

### 1. Review Group Variables

Inspect `group_vars/` to identify the parameters used by the playbooks, such as target environment settings, installation paths, service configuration, or application-specific values where applicable.

Update the configuration to match your environment.

### 2. Review the Inventory

Ansible needs an inventory that identifies the target hosts or groups. Check whether an inventory is already provided or whether one must be configured separately.

For a simple Linux target, an inventory could follow this general pattern:

```ini
[application_servers]
app-server ansible_host=192.0.2.10 ansible_user=your_user
```

Replace the example host and username with values appropriate to your environment. The example IP address is reserved for documentation and is not a real deployment target.

### 3. Configure Access

Ensure that the Ansible control node can reach the target host and authenticate successfully.

If the workflow interacts directly with VMware, review the playbooks for the required VMware connection settings, permissions, modules, and supporting dependencies.

### 4. Review Application Artifacts

Inspect `archivos/` and the playbooks to identify any required application packages, configuration files, templates, or other deployment resources.

Do not assume that a particular application artifact or configuration file is included without checking the repository contents.

## Execution Guide

The commands below describe the general process. Replace the example filenames and parameters with those present in the repository.

### 1. Clone the Repository

```bash
git clone https://github.com/jman0306/Infrastructure-Automation-and-Application-Deployment-Project.git
cd Infrastructure-Automation-and-Application-Deployment-Project
```

### 2. Inspect the Playbooks

List the available playbooks and review their tasks before execution.

```bash
ansible-playbook --syntax-check playbooks/<playbook_name>.yml
```

Replace `<playbook_name>.yml` with an actual playbook filename.

### 3. Verify Connectivity

If an inventory is configured, test connectivity to the target Linux hosts:

```bash
ansible -i <inventory_file> application_servers -m ping
```

Replace `<inventory_file>` with the path to the actual inventory. This command checks Ansible connectivity; it does not verify application availability.

### 4. Run the Automation

Execute the appropriate playbook using the configured inventory:

```bash
ansible-playbook -i <inventory_file> playbooks/<playbook_name>.yml
```

Use the actual playbook that corresponds to the intended task. If the workflow contains multiple playbooks, follow their dependencies and required execution order.

### 5. Validate the Deployment

Review the Ansible output and the validation procedures included in the project.

Depending on the configured environment, checks may include:

- Successful completion of configuration tasks.
- Java installation and runtime availability.
- Apache Tomcat service status.
- Successful deployment of the application artifact.
- Application accessibility through the configured endpoint.

These checks should be adapted to the actual services, ports, and validation tasks defined by the project.

**Important:** The commands above are execution templates, not a guarantee that the project can be deployed without environment-specific configuration.

## Validation and Testing

The repository includes a `Pruebas funcionamiento/` directory for project testing materials.

Before using the workflow in a shared or production environment, validate the automation in an isolated test environment and confirm that:

- Required configuration values are correct.
- Target hosts are reachable.
- Software dependencies are available.
- Playbooks complete without unexpected errors.
- Java and Apache Tomcat are configured correctly.
- The deployed application behaves as expected.

Documenting test outcomes and known limitations makes the automation easier to troubleshoot and maintain.

## Security Considerations

- Never commit passwords, private keys, access tokens, or other sensitive credentials.
- Use Ansible Vault or an appropriate secrets management solution for sensitive variables.
- Apply least-privilege permissions to service accounts.
- Restrict access to VMware management interfaces and target servers.
- Review playbook operations before running them against shared infrastructure.
- Avoid storing production credentials or internal infrastructure details in public documentation.

## Future Improvements

Potential enhancements include:

- Document the purpose, inputs, and outputs of each playbook.
- Add a detailed architecture diagram showing the actual infrastructure components.
- Document supported software versions and required Ansible collections.
- Separate reusable automation logic into Ansible roles.
- Add explicit pre-deployment checks and post-deployment validation.
- Improve error handling and reporting.
- Make configuration more portable across development, testing, and production environments.
- Add screenshots or execution logs with sensitive information removed.
- Measure deployment time before and after automation using reproducible tests.

## Disclaimer

This repository is an undergraduate educational project focused on infrastructure automation and application deployment. It is intended for learning and portfolio demonstration and is not presented as a production-ready infrastructure management platform.

Execution requires appropriate infrastructure access, compatible software, and environment-specific configuration.
