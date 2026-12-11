Tailscale Windows Server 2022 Deployment

Automated deployment and remote access management for Windows Server 2022 using Tailscale VPN and Remote Desktop Protocol (RDP) through GitHub Actions.

Overview

This GitHub Actions workflow automates the deployment of a Windows Server 2022 environment with secure remote connectivity through Tailscale.

It configures Remote Desktop, creates a dedicated local user, installs and connects Tailscale, verifies network connectivity, and continuously monitors infrastructure health.

The workflow runs on a GitHub-hosted windows-2022 runner.

Features
Automated RDP Configuration
Enables Remote Desktop.
Configures RDP authentication settings.
Configures the Windows Firewall for RDP connectivity.
Restarts the Remote Desktop service.
Local User Management
Creates a dedicated local RDP account.
Adds the account to the required Windows groups.
Configures account expiration settings.
Tailscale Integration
Automatically downloads and installs Tailscale.
Authenticates using a Tailscale authentication key.
Assigns a unique hostname to each workflow run.
Retrieves the assigned Tailscale IPv4 address.
Connectivity Verification
Tests TCP connectivity to port 3389.
Verifies RDP network accessibility over Tailscale.
Infrastructure Health Monitoring
CPU utilization.
RAM utilization.
Disk utilization.
Windows service status.
Network adapter status.
RDP session information.
IP addresses and network interfaces.
Routing table and DNS configuration.
Active TCP connections and listening ports.
Public IP address.
Monitoring Logs
Generates timestamped infrastructure logs.
Uploads logs as GitHub Actions artifacts.
Retains monitoring logs for seven days.
Architecture
text
GitHub Actions
     |
     v
Windows Server 2022 Runner
     |
     +---- Configure Remote Desktop
     |
     +---- Create Local RDP User
     |
     +---- Install Tailscale
     |
     +---- Authenticate with Tailscale
     |
     +---- Retrieve Tailscale IPv4
     |
     +---- Verify RDP Connectivity
     |
     +---- Infrastructure Monitoring
     |          |
     |          +---- CPU / RAM
     |          +---- Disk Usage
     |          +---- Services
     |          +---- Network
     |          +---- RDP Sessions
     |
     +---- Upload Monitoring Logs
                |
                v
          GitHub Artifacts

Requirements

Before running the workflow, ensure you have:

A GitHub repository.
GitHub Actions enabled.
A Tailscale account.
A Tailscale authentication key.
Appropriate GitHub repository permissions.
Configuration
1. Configure Tailscale Authentication

Generate an authentication key from the Tailscale administration console:

https://login.tailscale.com/admin/settings/keys

For production environments, use a short-lived, reusable only when necessary, and appropriately scoped key according to your deployment requirements.

2. Configure GitHub Secrets

Navigate to:

GitHub Repository → Settings → Secrets and variables → Actions

Create the following repository secret:

Secret	Description
TAILSCALE_AUTHKEY	Tailscale authentication key used by the workflow

Never store authentication keys directly inside workflow files.

3. Add the Workflow

Create the following file in your repository:

text
.github/
  workflows/
    Tailscale-Windows-deployment.yml


Paste the deployment workflow into this file and commit your changes.

Running the Workflow
Open your GitHub repository.
Navigate to the Actions tab.
Select srv-2022 tailscale deployment.
Click Run workflow.
Monitor the execution logs.

The workflow automatically performs the deployment and starts infrastructure monitoring.

Connecting to the Windows Server

After successful deployment, retrieve the Tailscale IPv4 address from the workflow logs.

Use a Tailscale-connected client to access the Windows machine.

Connection details:

Parameter	Value
Connection Type	Remote Desktop (RDP)
Protocol	TCP
Port	3389
Network	Tailscale
Host	Assigned Tailscale IPv4
Username	Configured local account

Use Windows Remote Desktop Connection (mstsc.exe) to connect.

Important: The workflow currently uses a demonstration password. Replace this mechanism with secure secret management before deployment.

Infrastructure Monitoring

The monitoring process executes every 60 seconds and collects system health information.

Monitoring Metrics
Component	Monitoring Information
CPU	Average processor utilization
Memory	Physical RAM utilization
Storage	Disk utilization per drive
Tailscale	Service status
RDP	Remote Desktop service status
Network	Adapter status
Sessions	Logged-in user sessions
IP	IPv4 and IPv6 addresses
Routing	Windows routing table
DNS	Configured DNS servers
TCP	Active connections
Ports	Listening TCP ports
Public IP	External IP address
Log Location

Monitoring logs are generated in:

text
%RUNNER_TEMP%\monitoring\


The primary log file is:

text
infrastructure-monitoring.log

Download Monitoring Logs

After the workflow completes:

Open the corresponding GitHub Actions run.
Navigate to the Artifacts section.
Download infrastructure-monitoring-logs.
Extract the archive.
Open infrastructure-monitoring.log.

The artifact retention period is configured to seven days.

Security Considerations

The supplied workflow is intended as a demonstration and testing configuration. Several settings should be hardened before production use.

RDP Authentication: Re-enable Network Level Authentication (NLA) and use secure authentication.
Firewall: Restrict inbound RDP access to the appropriate Tailscale network and authorized devices instead of allowing unrestricted inbound connections.
Credentials: Do not use hardcoded passwords. Generate strong credentials and retrieve them from an appropriate secrets manager.
Administrator Privileges: Avoid granting the RDP account local administrator privileges unless absolutely necessary.
Tailscale Keys: Use short-lived, appropriately scoped authentication keys and rotate them regularly.
TLS Security: Retain secure RDP security settings instead of disabling transport security.
Runner Lifecycle: GitHub-hosted runners are ephemeral. The environment is not a persistent Windows Server instance and normally disappears when the job finishes or is cancelled.
Monitoring: Avoid exposing sensitive network information or credentials in public workflow logs and artifacts.

Important: The current workflow disables NLA, sets the RDP security layer to zero, creates a predictable password, and opens TCP port 3389 without a source restriction. These settings are not suitable for production deployment.

Troubleshooting
Problem	Suggested Solution
Tailscale installation fails	Verify download availability and installer execution permissions.
Authentication fails	Check the TAILSCALE_AUTHKEY repository secret.
Tailscale IP not assigned	Verify authentication and Tailscale service status.
RDP connectivity fails	Check the Remote Desktop service and firewall configuration.
Monitoring service not found	Verify the Windows service name and installation status.
Logs are missing	Check the workflow artifact upload step.
Workflow Configuration
Setting	Value
Workflow Name	srv-2022 tailscale deployment
Operating System	Windows Server 2022
Runner	windows-2022
Execution Trigger	Manual (workflow_dispatch)
Timeout	360 minutes
Tailscale Version	1.82.0
RDP Port	3389
Monitoring Interval	60 seconds
Artifact Retention	7 days
Technologies Used
GitHub Actions
Windows Server 2022
Tailscale
PowerShell
Windows Remote Desktop Services
Windows Defender Firewall
