## Configuring the OpenAI Service

### Step 1 - Setup the Deployment in Azure

**Note**: If you already have an OpenAI deployment in Azure, you can skip to step 2.

[TODO: Work in progress]

### Step 2 - Configure the Demos to Use Your Deployment

You will need to supply 2 pieces of information to the demos in order to use your deployment:

* The URL of your deployment
* The key for your deployment

The simplest way to do this is to add the following lines to the `settings.json` file, substituting your deployment key and URL where appropriate:

```json
{
  "OpenAIClientKey": "your deployment key",
  "ModelConfig": {
    "ModelName": "text-embedding-ada-002", // should already be there
    "SemanticServiceUrl": "https://yourdeployment.azurewebsites.net"
  }
}
```

A more secure approach is to use **User Secrets** by right-clicking on the root of the `ADA2.Embeddings.Test` in Visual Studio, selecting *Manage User Secrets*, and adding the following lines to the `secrets.json` file:

```json
{
  "OpenAIClientKey": "your deployment key",
  "ModelConfig:SemanticServiceUrl": "https://yourdeployment.azurewebsites.net"
}
```
