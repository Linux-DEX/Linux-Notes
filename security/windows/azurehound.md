# Introduction

+ AzureHound is the official Azure data collector for BloodHound Community Edition (CE) and BloodHound Enterprise.
+ It collects objects from Microsoft Azure and Entra ID (Azure AD): tenants, subscriptions, users, groups, service principals, roles, key vaults, virtual machines, and more.
+ The output is JSON. You upload it to BloodHound to see attack paths in Azure and Entra ID.
+ AzureHound is the Azure partner of the on-premises collectors in `bloodhound.md`.
+ Use it only on tenants that you own, or that you have written permission to test.

# How it works

```
 Azure / Entra ID  <---- read API calls ----  AzureHound  ---->  JSON files  ---->  BloodHound
 (tenant, users, roles, apps, resources)                      (one or more)        (attack paths)
```

+ You give AzureHound an account with permission to read the tenant. The account can be a user, a service principal, or an existing Azure CLI token.
+ AzureHound writes JSON. Upload the JSON in the BloodHound CE UI. BloodHound then connects the Azure objects to the Active Directory objects.

# Commands

1. **Install on Kali:**
```bash
$ sudo apt install azurehound
```

2. **Show the help:**
```bash
$ AzureHound -h
$ azurehound -h
```
+ Both names are installed. They point to the same program.

3. **Collect all Azure tenant data with a username and password:**
```bash
$ azurehound list -u "user@tenant.onmicrosoft.com" -p 'PASSWORD' -t "TENANT-ID-OR-DOMAIN"
```
+ With no `-o`, the JSON goes to standard output.

4. **Write the result to a file:**
```bash
$ azurehound list -u "user@tenant.onmicrosoft.com" -p 'PASSWORD' -t "TENANT-ID-OR-DOMAIN" -o mytenant.json
```

5. **Reuse the token from the Azure CLI:**
```bash
$ JWT=$(az account get-access-token --resource https://graph.microsoft.com | jq -r .accessToken)
$ azurehound list --jwt "$JWT" -o mytenant.json
```
+ This saves you from typing the password again. The token expires, so collect soon after you get it.

6. **Collect with a refresh token:**
```bash
$ azurehound list --refresh-token "$REFRESH_TOKEN"
```

7. **Submit the data to BloodHound:**
+ Open the BloodHound CE web UI. Select **Administration -> Data Collection -> Upload File**. Choose the JSON file.

8. **Check the token in the current Azure CLI session:**
```bash
$ az account show
$ az account get-access-token --resource https://graph.microsoft.com
```
+ You can also query objects by hand with `az` or `Get-MgUser` from the Microsoft Graph PowerShell module.

## Options

+ `-u, --username <user>` — the Azure account name.
+ `-p, --password <password>` — the password for the account.
+ `-t, --tenant <tenant>` — the tenant ID or tenant domain.
+ `-o, --output <file>` — write the JSON result to this file.
+ `--jwt <token>` — use an access token that you already have.
+ `--refresh-token <token>` — use a refresh token.
+ `--proxy <url>` — send requests through an HTTP proxy.
+ `--json` — write logs as JSON.
+ `--log-file <file>` — write logs to this file.
+ `-v, --verbosity <n>` — log level, from `-1` to `2`.
+ `-c, --config <file>` — config file. The default is `~/.config/azurehound/config.json`.

## Notes

+ Kali: `sudo apt install azurehound`.
+ Arch: use the release binary from `github.com/SpecterOps/AzureHound/releases`, or check the AUR.
+ The account needs read access to the objects that you want to collect. A low-privilege user gives useful data, but the result is not complete.
+ `azurehound configure` and `azurehound start` set up the continuous collection service for BloodHound Enterprise. For CE, use `azurehound list`.
+ A large tenant gives a large JSON file. Limit the collection to the tenant that is in scope.
+ AzureHound only reads data through the API. It does not change objects in the tenant.
+ The Azure CLI token has the permissions of the logged-in account. Do not use a privileged admin account if a normal user is enough for the test.
