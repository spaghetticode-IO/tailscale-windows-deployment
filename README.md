
# Tailscale Windows Server 2022 Deployment

Automated deployment of Tailscale and Remote Desktop Protocol (RDP) on Windows Server 2022 using GitHub Actions.

## Overview

This project automates the deployment and configuration of a Windows Server 2022 environment with remote connectivity through Tailscale.

The workflow uses GitHub Actions to configure RDP, create a local user, install Tailscale, establish a VPN connection, verify connectivity, and monitor infrastructure health.

## Features

- Automated Remote Desktop configuration.
- Local Windows user creation.
- Tailscale automatic installation.
- Tailscale authentication using GitHub Secrets.
- Automatic Tailscale IPv4 address detection.
- RDP connectivity verification.
- CPU and RAM monitoring.
- Disk utilization monitoring.
- Windows service monitoring.
- Network adapter monitoring.
- RDP session monitoring.
- IP address and routing information.
- DNS configuration monitoring.
- Active TCP connection monitoring.
- Listening port monitoring.
- Public IP detection.
- Automatic monitoring log generation.
- GitHub Actions artifact upload.

## Architecture

```text
GitHub Actions
      |
      v
Windows Server 2022 Runner
      |
      +-- Configure RDP
      |
      +-- Create Local User
      |
      +-- Install Tailscale
      |
      +-- Authenticate Tailscale
      |
      +-- Retrieve Tailscale IP
      |
      +-- Verify RDP Connectivity
      |
      +-- Infrastructure Monitoring
      |       |
      |       +-- CPU Usage
      |       +-- RAM Usage
      |       +-- Disk Usage
      |       +-- Windows Services
      |       +-- Network Interfaces
      |       +-- RDP Sessions
      |       +-- TCP Connections
      |
      +-- Upload Monitoring Logs
```

## Requirements

Before using this project, you need:

- A GitHub account.
- A GitHub repository.
- GitHub Actions enabled.
- A Tailscale account.
- A valid Tailscale authentication key.

## Installation

### 1. Create a Tailscale Authentication Key

Open the Tailscale administration console:

https://login.tailscale.com/admin/settings/keys

Generate an authentication key for your deployment.

Use an appropriately scoped and short-lived key whenever possible.

### 2. Configure GitHub Secrets

Navigate to:

GitHub Repository > Settings > Secrets and variables > Actions

Create the following repository secret:

| Secret Name | Description |
|-------------|-------------|
| TAILSCALE_AUTHKEY | Tailscale authentication key |

Never expose your authentication key in workflow files or public repositories.

### 3. Add the GitHub Actions Workflow

Create the following directory structure:

```text
.github/
└── workflows/
    └── Tailscale-Windows-deployment.yml
```

Copy the deployment workflow into:

`.github/workflows/Tailscale-Windows-deployment.yml`

Commit and push your changes.

## Running the Workflow

1. Open your GitHub repository.
2. Navigate to the Actions tab.
3. Select `srv-2022 tailscale deployment`.
4. Click Run workflow.
5. Wait for the deployment steps to execute.
6. Review the workflow logs.

The workflow will automatically configure RDP, install Tailscale, establish connectivity, and start infrastructure monitoring.

## Remote Desktop Connection

After successful Tailscale authentication, retrieve the assigned Tailscale IPv4 address from the workflow logs.

Use the following connection settings:

| Parameter | Value |
|-----------|-------|
| Connection Type | Remote Desktop |
| Protocol | TCP |
| Port | 3389 |
| Network | Tailscale |
| Host | Tailscale IPv4 Address |
| Username | RDP |

Open Windows Remote Desktop Connection:

```powershell
mstsc.exe
```

Enter the Tailscale IP address to initiate the connection.

The client device must also be connected to the appropriate Tailscale network.

## Infrastructure Monitoring

The workflow continuously monitors infrastructure health every 60 seconds.

### System Monitoring

| Component | Description |
|-----------|-------------|
| CPU | Average CPU utilization |
| RAM | Physical memory utilization |
| Disk | Disk usage for available drives |
| Services | Tailscale and Remote Desktop services |
| Network | Network adapter status |
| RDP | Active user sessions |

### Network Monitoring

| Component | Description |
|-----------|-------------|
| Hostname | Windows machine hostname |
| IP Addresses | IPv4 and IPv6 addresses |
| Network Interfaces | Adapter information |
| Routing Table | Windows routing information |
| DNS | Configured DNS servers |
| TCP Connections | Active TCP connections |
| Listening Ports | Open listening TCP ports |
| Public IP | External public IP address |

## Monitoring Logs

Monitoring logs are stored in:

```text
%RUNNER_TEMP%\monitoring\
```

Main log file:

```text
infrastructure-monitoring.log
```

The workflow uploads monitoring logs automatically using:

`actions/upload-artifact@v4`

Artifact name:

`infrastructure-monitoring-logs`

Retention period:

7 days.

### Download Logs

1. Open the completed GitHub Actions workflow run.
2. Scroll down to the Artifacts section.
3. Download `infrastructure-monitoring-logs`.
4. Extract the downloaded archive.
5. Open `infrastructure-monitoring.log`.

## Workflow Configuration

| Setting | Value |
|---------|-------|
| Workflow Name | srv-2022 tailscale deployment |
| Operating System | Windows Server 2022 |
| GitHub Runner | windows-2022 |
| Trigger | workflow_dispatch |
| Timeout | 360 minutes |
| Tailscale Version | 1.82.0 |
| RDP Port | 3389 |
| Monitoring Interval | 60 seconds |
| Artifact Retention | 7 days |

## Security Considerations

The current workflow is designed for testing and demonstration purposes.

Before using it in a production environment, consider the following security improvements:

- Enable Network Level Authentication (NLA).
- Use strong, randomly generated passwords.
- Never hardcode credentials in workflow files.
- Restrict RDP firewall access to authorized Tailscale devices.
- Avoid granting unnecessary administrator privileges.
- Use short-lived Tailscale authentication keys.
- Rotate authentication keys regularly.
- Protect monitoring logs and workflow artifacts.
- Maintain secure RDP transport security settings.

**Important Security Warning:**

The current example disables NLA, disables the RDP security layer, uses a predictable password, and permits unrestricted inbound access to TCP port 3389.

These settings must be corrected before production use.

## Important Notes

GitHub-hosted Windows runners are temporary virtual machines.

This means:

- The runner is not a permanent Windows Server.
- The environment is normally destroyed after the GitHub Actions job finishes.
- Cancelling the workflow terminates the monitoring process.
- RDP access is not guaranteed after the workflow terminates.
- Continuous monitoring keeps the workflow running until its timeout or cancellation.

For persistent remote access, consider using a self-hosted Windows Server with Tailscale installed as a persistent service.

## Technologies Used

- GitHub Actions
- Windows Server 2022
- Tailscale VPN
- PowerShell
- Windows Remote Desktop Services
- Windows Defender Firewall

## Troubleshooting

| Issue | Possible Solution |
|-------|-------------------|
| Tailscale installation fails | Check the download URL and installer execution. |
| Authentication fails | Verify the TAILSCALE_AUTHKEY secret. |
| Tailscale IP is missing | Check Tailscale service status and authentication. |
| RDP connection fails | Verify firewall rules and Remote Desktop service. |
| Monitoring logs are missing | Check the artifact upload step. |
| Workflow stops unexpectedly | Review the GitHub Actions timeout and execution logs. |
