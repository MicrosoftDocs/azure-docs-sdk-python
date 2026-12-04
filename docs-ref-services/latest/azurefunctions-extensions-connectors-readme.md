---
title: Azure Functions Connectors extension for Python
description: Use the Azure Functions Connectors extension for Python to bind connector trigger payloads to typed models from the Azure Connectors SDK in Azure Functions apps.
keywords: Azure, python, SDK, API, azurefunctions-extensions-connectors, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: python
ms.service: azure-functions
---
# Azure Functions Connectors extension for Python

The Azure Functions Connectors extension provides SDK-type bindings for connector triggers in Azure Functions apps written in Python. Instead of raw JSON, your function receives typed models from the [Azure Connectors SDK](connectors-readme.md) for connectors such as Office 365 Outlook, SharePoint Online, Microsoft Teams, and more.

Key links:

- [Source code](https://github.com/Azure/azure-functions-python-extensions/tree/dev/azurefunctions-extensions-connectors)
- [Package (PyPI)](https://pypi.org/project/azurefunctions-extensions-connectors/)
- [API reference documentation](/python/api/azurefunctions-extensions-connectors/)
- [Azure Functions Python samples](https://github.com/Azure-Samples/functions-connectors-python)

## Getting started

### Prerequisites

- [Supported Python version for Azure Functions](/azure/azure-functions/functions-versions?pivots=programming-language-python#languages).
- An Azure Functions app that uses the Python v2 programming model
- A connector namespace with a connection. For more information, see [Create connections for connector namespaces](/azure/connector-namespace/create-connector-namespace-connection).

### Install the package

For Python 3.13 or later, add the extension and [azure-functions](https://pypi.org/project/azure-functions/) 2.4.0 or later to your function app's `requirements.txt` file:

```text
azure-functions>=2.4.0
azurefunctions-extensions-connectors>=1.0.0
```

You don't need to add `azure-connectors` separately. The extension installs it as a dependency.

For Python 3.10 through 3.12, use `azure-functions>=1.27.0b1` instead, and set the `PYTHON_ISOLATE_WORKER_DEPENDENCIES` app setting to `1`, both locally and in the deployed function app:

```text
azure-functions>=1.27.0b1
azurefunctions-extensions-connectors>=1.0.0
```

## Key concepts

- **SDK-type bindings**: Import binding types from a connector module, such as `azurefunctions.extensions.connectors.office365`, and use them to annotate the trigger parameter. The extension converts the callback payload into the corresponding `azure.connectors` model.
- **Connector modules**: Each connector with typed trigger models has its own module under `azurefunctions.extensions.connectors`. For the modules and models in your installed version, see the [API reference documentation](/python/api/azurefunctions-extensions-connectors/).
- **Cardinality**: Bindings return lists for single-item callbacks and source batches. Both `BindingType` and `List[BindingType]` annotations are accepted.
- **Errors**: Malformed payloads and batch members raise `ValueError` instead of being silently dropped.

## Python example

Handle new Office 365 Outlook email:

```python
import logging
from typing import List

import azure.functions as func
import azurefunctions.extensions.connectors.office365 as office365

app = func.FunctionApp()

@app.connector_trigger(arg_name="messages", connection="OFFICE365_CONNECTION")
def on_new_email(messages: List[office365.GraphClientReceiveMessage]):
    for message in messages:
        logging.info("Subject: '%s'.", message.subject)
```

## Connectors and triggers without typed models

If a connector or trigger doesn't have typed models, use the connector trigger with the raw payload. Annotate the trigger parameter as `str`, `bytes`, or `dict`, or as a `List` of one of these types for batches:

```python
import logging

import azure.functions as func

app = func.FunctionApp()

@app.connector_trigger(arg_name="payload", connection="MY_CONNECTION")
def on_connector_event(payload: str):
    logging.info("Received payload: %s", payload)
```

To call connector actions, such as sending an email or creating a record, use the connector clients in the [Azure Connectors SDK](connectors-readme.md) directly.

## Next steps

- [Connector extension for Azure Functions overview](/azure/azure-functions/functions-bindings-connector)
- [Connector trigger for Azure Functions](/azure/azure-functions/functions-bindings-connector-trigger?pivots=programming-language-python)
- [Use managed connectors in Azure Functions](/azure/azure-functions/functions-connectors-overview)
- [Azure Connectors SDK for Python](connectors-readme.md)
- [Package README](https://github.com/Azure/azure-functions-python-extensions/tree/dev/azurefunctions-extensions-connectors#readme) on GitHub
