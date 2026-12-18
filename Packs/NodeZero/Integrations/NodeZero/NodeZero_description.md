## NodeZero

Fetches [NodeZero](https://www.horizon3.ai/nodezero/) weakness series as incidents: one incident per weakness on an asset, kept up to date as later pentests find it again.

### Obtain an API Key

The API key must have **read** access to weakness series. To start 1-Click Verify pentests, it must belong to a NodeZero user with the Org Admin or User role who has accepted the Terms & Conditions, and 1-Click Verify must be enabled on the NodeZero account. If NodeZero refuses the key, see **Troubleshooting** in the integration README.

1. Log in to the [Horizon3.ai Portal](https://portal.horizon3ai.com/).
2. Navigate to **Settings** > **My Settings** > **API Keys**.
3. Click **Generate API Key** and copy the key value.
4. Paste the key into the **API Key** parameter when configuring the integration instance.

If your Horizon3.ai Portal isn't `https://portal.horizon3ai.com`, set **Server URL** to the API URL for your region: `https://api.horizon3ai.eu` (EU), `https://api.horizon3ai.au` (Australia) or `https://api.gateway.gov-horizon3ai.com` (US FedRAMP High).
