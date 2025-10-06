## Databricks Model Serving: Self-Enablement Guide (Notebook Companion)

This README accompanies the `Databricks Model Serving.ipynb` notebook and summarizes how to deploy and invoke models using Mosaic AI Model Serving on Databricks. It walks through endpoint creation (UI and SDK), authentication (OAuth and PAT), invocation patterns, and monitoring.

### Who is this for?
- **Data scientists/ML engineers** deploying models as REST APIs
- **Application engineers** integrating with Databricks-hosted models

## Prerequisites
- **Databricks workspace** with Model Serving enabled and Unity Catalog
- **Permissions** to register models and create serving endpoints
- **Authentication**:
  - Service Principal (Client ID/Secret) for OAuth (recommended), or
  - Personal Access Token (PAT) for dev/testing
- **Python packages** (if running programmatically):
  - `mlflow`
  - `databricks-sdk`
  - `requests`

Example installation:
```bash
pip install mlflow databricks-sdk requests
```

## Notebook Contents at a Glance
- **What is Model Serving**: Overview and links
- **Available Models**: Registry, UC models, foundation/external models
- **Create Endpoint**: UI steps and MLflow Deployments SDK example
- **Authentication**: OAuth (SPN) and PAT options
- **Invoke Endpoint**: `requests` and `databricks-sdk` examples
- **Monitoring/Managing**: UI and API references
- **Resources/FAQ**: Key docs and common questions

## Quick Start
1. Open `Databricks Model Serving.ipynb` in your Databricks workspace.
2. Ensure you have a model to serve (MLflow-registered or a supported foundation model).
3. Create a serving endpoint via the UI, or use the SDK example below.
4. Authenticate (OAuth/PAT).
5. Invoke the endpoint and validate responses.

## Create an Endpoint (MLflow Deployments SDK)
The notebook includes a code cell that uses the MLflow Deployments client to create an endpoint. Populate the variables and run the cell.

```python
from mlflow.deployments import get_deploy_client

client = get_deploy_client("databricks")

ENDPOINT_NAME = "llama-4-example-endpoint"  # your endpoint name
ENTITY_NAME = "system.ai.llama-4-maverick"  # catalog.schema.model_or_model_family
ENTITY_VERSION = ""                            # e.g., "1" if applicable; can be empty for families
WORKLOAD_SIZE = "Small"                        # Small | Medium | Large
SCALE_TO_ZERO = True

client.create_endpoint(
    name=ENDPOINT_NAME,
    config={
        "served_entities": [
            {
                "name": ENDPOINT_NAME,
                "entity_name": ENTITY_NAME,
                "entity_version": ENTITY_VERSION,
                "workload_size": WORKLOAD_SIZE,
                "scale_to_zero_enabled": SCALE_TO_ZERO,
            }
        ],
        "traffic_config": {
            "routes": [
                {"served_model_name": ENDPOINT_NAME, "traffic_percentage": 100}
            ]
        },
    },
)
```

Notes:
- For foundation models or model families, versions may be managed by Databricks. Leave `ENTITY_VERSION` empty if the docs instruct so.
- Ensure your workspace has entitlements to use the selected model.

## Authentication

### OAuth with Service Principal (recommended)
- Generate a client ID/secret for your SPN.
- Request a workspace-scoped token.

Using cURL:
```bash
export CLIENT_ID=your-sp-client-id
export CLIENT_SECRET=your-sp-client-secret
curl --request POST \
  --url https://<databricks-workspace-host>/oidc/v1/token \
  --user "$CLIENT_ID:$CLIENT_SECRET" \
  --data 'grant_type=client_credentials&scope=all-apis'
```

Using Python (in a Databricks notebook environment):
```python
import requests, base64

CLIENT_ID = "<client-id>"
CLIENT_SECRET = "<client-secret>"
TOKEN_ENDPOINT_URL = dbutils.notebook.entry_point.getDbutils().notebook().getContext().apiUrl().get().split('/api')[0] + '/oidc/v1/token'

auth_b64 = base64.b64encode(f"{CLIENT_ID}:{CLIENT_SECRET}".encode()).decode()
headers = {"Authorization": f"Basic {auth_b64}", "Content-Type": "application/x-www-form-urlencoded"}
data = {"grant_type": "client_credentials", "scope": "all-apis"}
response = requests.post(TOKEN_ENDPOINT_URL, headers=headers, data=data)
print(response.text)
```

### Personal Access Token (dev only)
Create from User Settings → Access Tokens. Treat tokens like passwords.

## Invoke the Endpoint

### Generic REST invocation with `requests`
```python
import requests

DATABRICKS_HOST = "https://<your-workspace-host>"
ENDPOINT_NAME = "<your-endpoint-name>"
TOKEN = "<oauth-or-pat-token>"

endpoint_url = f"{DATABRICKS_HOST}/serving-endpoints/{ENDPOINT_NAME}/invocations"
headers = {"Authorization": f"Bearer {TOKEN}", "Content-Type": "application/json"}

payload = {
    "dataframe_records": [
        {"feature1": 1.0, "feature2": 2.0}
    ]
}

resp = requests.post(endpoint_url, headers=headers, json=payload)
print(resp.status_code)
print(resp.json())
```

### Chat completion with `databricks-sdk`
```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.serving import ChatMessage, ChatMessageRole
import os

os.environ["DATABRICKS_HOST"] = "https://<your-workspace-host>"
os.environ["DATABRICKS_CLIENT_ID"] = "<service-principal-id>"      # if using OAuth
os.environ["DATABRICKS_CLIENT_SECRET"] = "<service-principal-secret>"

client = WorkspaceClient()
ENDPOINT_NAME = "<your-chat-endpoint>"

response = client.serving_endpoints.query(
    name=ENDPOINT_NAME,
    messages=[
        ChatMessage(role=ChatMessageRole.USER, content="Tell me about Costa Rica."),
        ChatMessage(role=ChatMessageRole.SYSTEM, content="You are a travel agent who explains tourism topics."),
    ],
    max_tokens=250,
)

print(response.choices[0].message.content)
```

## Monitoring and Management
- Track status, logs, and metrics from the workspace "Serving" UI
- Automate via the [Serving Endpoints REST API](https://docs.databricks.com/api/workspace/servingendpoints)

## Troubleshooting
- **401/403 Unauthorized**: Check token validity, scopes, and endpoint ACLs.
- **404 Not Found**: Verify endpoint name and workspace host.
- **Endpoint not Ready**: Wait for status to become Ready; review deployment logs.
- **Model/Permissions**: Confirm Unity Catalog permissions and model availability.
- **Scaling/Latency**: Consider increasing `workload_size` or disabling scale-to-zero if needed.

## Key References
- Deploy models using Mosaic AI Model Serving: [docs](https://docs.databricks.com/aws/en/machine-learning/model-serving/)
- Create/manage endpoints with MLflow Deployments SDK: [docs](https://docs.databricks.com/aws/en/machine-learning/model-serving/create-manage-serving-endpoints?language=MLflow%C2%A0Deployments%C2%A0SDK)
- MLflow Deployments API: [docs](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.deployments.html)
- Serving multiple models: [docs](https://docs.databricks.com/aws/en/machine-learning/model-serving/serve-multiple-models-to-serving-endpoint)
- Route optimization: [docs](https://docs.databricks.com/aws/en/machine-learning/model-serving/route-optimization)
- Inference tables: [docs](https://docs.databricks.com/aws/en/machine-learning/model-serving/enable-model-serving-inference-tables)
- Foundation models APIs: [docs](https://docs.databricks.com/aws/en/machine-learning/foundation-model-apis/)
- External models: [docs](https://docs.databricks.com/aws/en/generative-ai/external-models/)

## Security Notes
- Do not commit tokens or secrets to source control.
- Prefer short-lived OAuth tokens via service principals for production.


