# Azure Event Grid – Basic Project

A simple beginner project is:

**Azure Blob Storage → Event Grid → Azure Function**

### Project scenario

Whenever a user uploads a file to an Azure Storage container:

**Blob uploaded → Event Grid detects event → Azure Function executes → Function logs file information**

This teaches the basic idea of **event-driven architecture**.

## Architecture

```text
User
  |
  | Upload file
  v
Azure Blob Storage
  |
  | BlobCreated Event
  v
Azure Event Grid
  |
  | Event Subscription
  v
Azure Function
  |
  v
Log: "New file uploaded"
```

## What is Azure Event Grid?

Azure Event Grid is an **event routing service**.

It connects:

```text
Event Source → Event Grid → Event Handler
```

In our project:

| Component     | Service            |
| ------------- | ------------------ |
| Event Source  | Azure Blob Storage |
| Event         | Blob Created       |
| Event Router  | Azure Event Grid   |
| Event Handler | Azure Function     |

## Step 1 — Create Resource Group

```bash
az group create \
  --name EventGrid-RG \
  --location eastus
```

## Step 2 — Create Storage Account

Storage account names must be globally unique.

```bash
az storage account create \
  --name eventgridstorage12345 \
  --resource-group EventGrid-RG \
  --location eastus \
  --sku Standard_LRS
```

Create a container:

```bash
az storage container create \
  --name uploads \
  --account-name eventgridstorage12345 \
  --auth-mode login
```

The container will act as our **event source**.

## Step 3 — Create Azure Function

For the easiest beginner lab, use the Azure portal:

```text
Azure Portal
   ↓
Create a resource
   ↓
Function App
   ↓
Create
```

Then create an **Event Grid trigger** function.

Conceptually:

```python
import logging
import azure.functions as func

def main(event: func.EventGridEvent):
    data = event.get_json()

    logging.info("Event received")
    logging.info("Event type: %s", event.event_type)
    logging.info("Blob URL: %s", data.get("url"))
```

## Step 4 — Create Event Subscription

Go to your Storage Account:

```text
Storage Account
    ↓
Events
    ↓
+ Event Subscription
```

Configure:

```text
Name:
blob-upload-event

Event Types:
Blob Created

Endpoint Type:
Azure Function

Endpoint:
Your Event Grid Trigger Function
```

Now the connection becomes:

```text
Storage Account
       |
       | BlobCreated
       ↓
   Event Grid
       |
       ↓
 Azure Function
```

## Step 5 — Upload a File

Upload something like:

```text
test.txt
```

to the `uploads` container.

The sequence is:

```text
test.txt uploaded
      ↓
Blob Storage generates BlobCreated
      ↓
Event Grid receives the event
      ↓
Event Grid routes the event
      ↓
Azure Function is triggered
```

## Step 6 — Verify

Check your Function logs / Application Insights.

You should see information similar to:

```text
Event received
Event type: Microsoft.Storage.BlobCreated
Blob URL: https://eventgridstorage12345.blob.core.windows.net/uploads/test.txt
```

### Key concepts to remember

**Event Grid does not normally store and process your application data itself.** It routes **events** about things that happened.

For example:

```text
File uploaded      → BlobCreated
File deleted       → BlobDeleted
Resource created   → Resource event
Custom app action  → Custom event
```

The four important terms for beginners are:

**Event Source** → Who generated the event
**Event** → What happened
**Event Grid** → Routes the event
**Event Handler** → What should respond

For your next practice, a very useful progression is **Blob Storage → Event Grid → Function → send notification/email**, followed by **Custom Event Grid Topic → Webhook/Azure Function**.
