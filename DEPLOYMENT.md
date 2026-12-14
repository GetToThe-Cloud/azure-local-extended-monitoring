# Deployment guide

This repository offers two deployment paths:

- **PowerShell script (recommended):** checks prerequisites, validates the parameter file, shows an Azure what-if, handles the first deployment in two phases, and can configure the cluster nodes.
- **Deploy to Azure button:** opens the Azure portal with the compiled ARM JSON template. The standard button does not load a remote Bicep file directly; `main.json` is generated from `main.bicep`.

The portal button deploys Azure resources only. It does not run the PowerShell preflight checks or configure cluster nodes. For a first deployment, the PowerShell script is the simplest path.

## Deploy from the Azure portal

1. Select **Deploy to Azure** in the [README](README.md) and sign in to Azure.
2. Select the subscription and the monitoring resource group. Create the resource group first if it does not exist.
3. Enter the template parameters:

   | Parameter | Value |
   |---|---|
   | `workspaceResourceId` | Full resource ID of the Log Analytics workspace used by Azure Local Insights. |
   | `clusterResourceGroupName` | Resource group containing the Azure Local clusters and their Arc resources. |
   | `clusterSubscriptionId` | Set this only when the cluster resource group is in a different subscription from the monitoring deployment. |
   | `clusters` | Array of cluster resource names and their node Arc machine names; see the example below. |
   | `emailReceivers` | Array of action group receiver names and email addresses. |
   | `alertNamePrefix` | Optional. Keep this unique for each independent deployment that targets the same workspace; for example, use `azl-cl02` for a second cluster stack. It defaults to `namePrefix`. |
   | `maintenanceWindow` | Optional. Omit it for no suppression window, or enter a weekly schedule. |

   Example for `clusters`:

   ```json
   [
     {
       "name": "cluster01",
       "nodeNames": ["node01", "node02"]
     }
   ]
   ```

   Example for `emailReceivers`:

   ```json
   [
     {
       "name": "Operations",
       "emailAddress": "ops@example.com"
     }
   ]
   ```

4. For the **first deployment**, set `deployLogAlertRules` to `false`. Select **Review + create**, then **Create**. This deploys the alert identity and role assignments before the log search rules.
5. Wait 5 to 10 minutes for the role assignments to propagate. Open the Deploy to Azure button again, enter the same values, set `deployLogAlertRules` to `true`, and deploy. This creates the log search alert rules.
6. For later updates, deploy with `deployLogAlertRules` set to `true`. If Azure reports insufficient access while saving a log search alert rule, wait a few minutes and retry.

The repository is public so the portal can fetch `main.json` from its `main` branch. The optional `maintenanceWindow` defaults to `null` (no suppression window). Other parameters have defaults in the template and can be changed in the portal form when needed.

If each cluster is deployed separately to the same Log Analytics workspace, set a different `alertNamePrefix` for each stack. Existing stacks can keep their current prefix; redeploy them once with this template so their queries are restricted to their configured node names. For a single deployment that includes multiple clusters, list all clusters together and use one `alertNamePrefix` for that deployment.

Clusters that share one cluster resource group should be listed together in one deployment. The VM Resource Graph alert and Arc bridge health alert are scoped to the resource group, so separate deployments against the same cluster resource group would monitor the same resources twice.

## Deploy with PowerShell

The script is the recommended deployment path, especially for a new environment. It checks Azure Local and Log Analytics prerequisites, compiles the Bicep and parameter files, shows what-if changes, and waits for role assignments during a first deployment.

### 1. Prepare the parameter file

Edit `main.bicepparam` and replace the example values with your environment's values:

- `workspaceResourceId`: the Azure Local Insights Log Analytics workspace resource ID;
- `clusterResourceGroupName`: the cluster resource group;
- `clusters`: each cluster resource name and its node Arc machine names;
- `alertNamePrefix`: use a unique value for each independent monitoring deployment that shares the workspace; the provided cluster 02 configuration uses `azl-cl02`;
- `emailReceivers`: the people or team that should receive alerts.

Do not deploy the example workspace ID, cluster name, or email address unchanged.

### 2. Install tools and sign in

Use a management workstation with PowerShell, the Bicep CLI, and these Az modules:

```powershell
Install-Module -Name Az.Accounts, Az.Resources, Az.OperationalInsights -Scope CurrentUser
az bicep install
Connect-AzAccount
Set-AzContext -SubscriptionId '<monitoring-subscription-id>'
```

`Az.OperationalInsights` is used by the script's data-flow checks. The account needs Contributor on the monitoring and cluster resource groups, Monitoring Contributor on the workspace, and permission to create the alert identity's role assignments. See [Prerequisites in the README](README.md#prerequisites) for the full permission requirements.

### 3. Review the deployment

From the repository folder, run:

```powershell
.\Deploy-AzLocalMonitoring.ps1 -ResourceGroupName 'rg-monitoring' -WhatIf
```

Add `-SubscriptionId` if the monitoring resource group is in a different subscription from the current Az context. Add `-Location 'westeurope'` if the script needs to create the monitoring resource group and the workspace region is not the desired location.

The script checks the inputs and existing Azure resources, then shows the Azure what-if. `-WhatIf` makes no changes. Resolve any **Fail** results and review the proposed resources before deploying.

### 4. Deploy

Run without `-WhatIf`. The script asks for confirmation after the what-if:

```powershell
.\Deploy-AzLocalMonitoring.ps1 -ResourceGroupName 'rg-monitoring'
```

For a first deployment, the script deploys the identity and role assignments first, waits for propagation, and then creates the log search alert rules. If the role assignments already exist, it skips the initial wait. If you have reviewed the what-if and want a non-interactive deployment, add `-Force`.

### 5. Configure the cluster nodes (optional)

The Azure deployment cannot change Windows settings on the nodes. To configure Health Service thresholds and install the clustered VM state task over PowerShell remoting, run:

```powershell
.\Deploy-AzLocalMonitoring.ps1 `
  -ResourceGroupName 'rg-monitoring' `
  -ConfigureClusterNodes `
  -NodeDnsSuffix 'corp.contoso.com'
```

WinRM connectivity and credentials that can administer the nodes are required. If the current account cannot connect, pass `-NodeCredential (Get-Credential)`.

If the account cannot create role assignments, the script deploys the resources it can, prints the role assignment commands for an Owner or RBAC administrator, and stops before deploying the log search alert rules. Have an administrator create the roles, then run the script again.

## Keep the portal template in sync

Whenever `main.bicep` or one of its Bicep modules or loaded query files changes, rebuild and commit `main.json` so the button deploys the current source:

```powershell
bicep build main.bicep --outfile main.json
```

The button reads `main.json` from the repository's `main` branch, so it reflects changes after they are pushed to that branch. The JSON is a generated ARM template; make source changes in the Bicep files.

See Microsoft's [Deploy to Azure button documentation](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-to-azure-button) for the portal button format.
