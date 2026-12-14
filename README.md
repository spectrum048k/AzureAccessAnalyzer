![](https://img.shields.io/github/license/spectrum048k/AzureAccessAnalyzer)
![](https://img.shields.io/github/repo-size/spectrum048k/AzureAccessAnalyzer)

# Azure Access Analyzer

This is an IAM Access Analyzer for Azure. It will return all the actions / permissions used by a given user or service principal between two dates at either subscription or resource group scope.

## Installation

This project requires [pipenv](https://pipenv.pypa.io/en/latest/index.html)

## Running locally

The app authenticates with Azure Identity's [`DefaultAzureCredential`](https://learn.microsoft.com/en-us/python/api/azure-identity/azure.identity.defaultazurecredential?view=azure-python). When running locally, you can use your Azure CLI sign-in:

```sh
az login
```

Then run the app as usual. `DefaultAzureCredential` checks multiple credential sources, so a configured source earlier in its chain (such as service-principal environment variables) may be used instead of the Azure CLI session. The selected identity must have the required Azure permissions for the subscription or resource group.

To authenticate with a service principal instead, set these environment variables:

```sh
export AZURE_TENANT_ID="<TENANT_ID>"
export AZURE_CLIENT_ID="<CLIENT_ID>"
export AZURE_CLIENT_SECRET="<CLIENT_SECRET>"
```

```sh
pipenv run python main.py <subscription> <username> <num_hours> <resource_group_name>
```

## Configuration

### Setting log level

App is using [Loguru](https://loguru.readthedocs.io/en/stable/index.html) so all settings are configurable via environment variables.

For example to configure the log level:

```sh
export LOGURU_LEVEL="INFO"
```

```sh
export LOGURU_LEVEL="DEBUG"
```

## Running Tests

```sh
pipenv run pytest -v
```

## Dependency security

GitHub Actions audits the locked Python dependencies nightly at 03:00 UTC and on pushes to `main`. If vulnerabilities are found, it creates or updates an issue assigned to the repository owner and fails the workflow run. Use the **Nightly dependency vulnerability scan** workflow to run the check manually.

## Roadmap

- handle paging
- compare to existing roles
- add management group support

## See Also

Similar projects and services are:

[Permissions.cloud](https://aws.permissions.cloud/), supports AWS, Azure and Google.

[IAM Access Analyzer](https://aws.amazon.com/blogs/security/iam-access-analyzer-makes-it-easier-to-implement-least-privilege-permissions-by-generating-iam-policies-based-on-access-activity/)

[Trailscraper](https://github.com/flosell/trailscraper)

