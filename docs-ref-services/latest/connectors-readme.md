---
title: Azure Connectors SDK for Python
description: Use the Azure Connectors SDK for Python to work with connector actions and triggers through Connector Namespace in Python apps.
keywords: Azure, python, SDK, API, azure-connectors, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: python
ms.service: connector-namespace
---
# Azure Connectors SDK for Python

The Azure Connectors SDK provides type-safe, async Python clients for [Azure managed connectors](/connectors/connector-reference/), such as Office 365 Outlook, SharePoint Online, Microsoft Teams, Dataverse, Salesforce, and GitHub. Use it to work with connector actions and triggers through [Connector Namespace](/azure/connector-namespace/connector-namespace-overview) from any Python app.

Key links:

- [Source code](https://github.com/Azure/connectors-python-sdk)
- [Package (PyPI)](https://pypi.org/project/azure-connectors/)
- [API reference documentation](/python/api/azure-connectors/)
- [Release notes](https://github.com/Azure/connectors-python-sdk/blob/main/CHANGELOG.md)
- [SDK samples](https://github.com/Azure/connectors-python-sdk/tree/main/samples/sample_connector_usage)
- [Azure Functions Python samples](https://github.com/Azure-Samples/functions-connectors-python)

## Getting started

### Prerequisites

- [Python](https://www.python.org/downloads/) 3.10 or later
- An Azure subscription and a connector namespace with a connection. For more information, see [Create reusable connections for connector namespaces](/azure/connector-namespace/create-connector-namespace-connection).

### Install the package

```bash
pip install azure-connectors
```

For Azure Functions apps, add the [Azure Functions Connectors extension](azurefunctions-extensions-connectors-readme.md) to `requirements.txt` instead. It installs `azure-connectors` as a dependency.

## Key concepts

- **Connector clients**, such as `Office365Client`, expose typed async methods for each connector action. Import clients and models from `azure.connectors.<connector>`, for example `azure.connectors.office365`.
- **Connection URL**: Each client is created with the runtime URL of a connector connection.
- **Authentication**: Clients accept a caller-owned async Azure Identity credential from `azure.identity.aio`, or an Azure Core `AzureKeyCredential`.
- **Errors**: Failed connector operations raise `ConnectorException`, a subclass of Azure Core `HttpResponseError` that includes the status code and response body.

## Python example

Send an email with the Office 365 Outlook connector:

```python
import asyncio

from azure.identity.aio import DefaultAzureCredential
from azure.connectors.office365 import Office365Client, SendEmailInput


async def main():
    async with DefaultAzureCredential() as credential:
        async with Office365Client("<connection-runtime-url>", credential) as client:
            await client.send_email(
                input=SendEmailInput(
                    to="recipient@example.com",
                    subject="Hello from Azure Connectors",
                    body="<p>Sent with the Azure Connectors SDK.</p>",
                )
            )


asyncio.run(main())
```

## Next steps

- [What is Connector Namespace?](/azure/connector-namespace/connector-namespace-overview)
- [Use managed connectors in Azure Functions](/azure/azure-functions/functions-connectors-overview)
- [Azure Functions Python samples](https://github.com/Azure-Samples/functions-connectors-python) for Office 365, SharePoint, Teams, and other connectors
- [Package documentation](https://azure.github.io/connectors-python-sdk/) for connection setup, authentication options, configuration, and migration from preview versions
