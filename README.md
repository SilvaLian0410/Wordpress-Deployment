# GitHub Actions WordPress Deployment

This repository contains a GitHub Actions workflow to automate the deployment of a WordPress website to a remote server using SSH.

## Overview

The workflow is triggered automatically whenever code is pushed to the `prod` branch. It uses `rsync` (via the `easingthemes/ssh-deploy` action) to securely transfer files from your GitHub repository to your remote server.

## Prerequisites

1. **WordPress Project**: A GitHub repository containing your WordPress code (e.g., custom themes, plugins, or the entire `wp-content` directory).
2. **Server Access**:
   - SSH access to your hosting server.
   - A user on the server with write permissions to the web root.

## Setup Instructions

### 1. Configure the Workflow File

Ensure the file `deployment_script.yml` is placed in the `.github/workflows/` directory of your repository (e.g., `.github/workflows/deploy.yml`).

Edit the file to match your server details, specifically the `TARGET` path:

```yaml
# ...
with:
  TARGET: /var/www/html/wp-content/  # <--- Update this to your server's path
# ...
```

### 2. Set Up GitHub Secrets

For security, sensitive information is not hardcoded in the script. Go to your repository **Settings** > **Secrets and variables** > **Actions** and create the following repository secrets:

| Secret Name | Description |
|---|---|
| `SSH_KEY` | Your private SSH key (OpenSSH format). Ensure the public key is added to `~/.ssh/authorized_keys` on the remote server. |
| `SSH_USER` | The username for the SSH connection (e.g., `www-data`, `root`, or your specific user). |
| `REMOTE_HOST` (Optional) | You can also store the IP address (e.g., `34.17.80.98`) as a secret if you prefer not to hardcode it. |

### 3. Workflow Details

The workflow is defined as follows:

- **Trigger**: Pushes to `prod` branch.
- **Job**: `web-deploy`
  - **Checkout**: Pulls the latest code.
  - **Deploy**: Connects via SSH and syncs files.
  - **Excludes**: `.git`, `node_modules`, logs, etc., to keep the deployment clean.

### 4. Customizing for WordPress

When deploying WordPress, you typically want to sync only your custom code (themes/plugins) or the `wp-content` directory, rather than the core WordPress files (which are managed by WordPress updates) or the `wp-config.php` file (which contains sensitive database credentials).

**Example: Deploying a Theme Only**

If your repo only contains a custom theme:
```yaml
with:
  TARGET: /var/www/html/wp-content/themes/my-custom-theme/
```

**Example: Deploying the Whole Site (excluding config)**

If your repo tracks the whole site:
1. Ensure `wp-config.php` is in your `.gitignore` so it's not overwritten.
2. Update the `EXCLUDE` list in the YAML file if you have other specific files to ignore.

```yaml
with:
  TARGET: /var/www/html/
  EXCLUDE: ".git*, .github/, node_modules/, wp-config.php"
```

## Troubleshooting

- **Permission Denied**: Ensure `SSH_USER` has ownership or write permissions for the `TARGET` directory on the server.
- **SSH Key Issues**: Verify the private key in secrets matches the public key on the server.
- **Missing Files**: Check the `EXCLUDE` list to ensure you aren't accidentally ignoring important files.
