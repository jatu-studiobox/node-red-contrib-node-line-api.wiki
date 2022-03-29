![webhook-node](https://user-images.githubusercontent.com/43282496/160593948-55bd026a-8d8c-463f-9b78-9607e89f5460.png)

LINE Webhook Node, the endpoint for LINE Messaging API channel. It hooks Message Events from LINE Messaging API channel.

### Usage

1. Create LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.
2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel (Actually, *LINE Webhook Node* use only *Channel Secret*, but [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node) require both *Channel Access Token* and *Channel Secret* for configuration).
3. Add Messaging API Channel to LINE application.
4. Add LINE Webhook Node in Node-RED workspace.
5. Configure LINE Messaging API Channel Access Token and Channel Secret in Webhook Node. See using [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node)

![webhook-config](https://user-images.githubusercontent.com/43282496/160595329-b1178d4f-7b4f-415e-9f6f-74955c0073fe.png)

6. Setup Node values

![webhook-url](https://user-images.githubusercontent.com/43282496/160597550-3f366b97-d259-4735-a0b7-e94973120a23.png)

  * **Webhook URL**. The URL of an *endpoint* on your server that can process webhook events sent by the LINE Platform. e.g. `/TestWebhook`

7. Run workflow.
8. Bind webhook URL at LINE Messaging API Channel in LINE Developer console by using URL LINE Webhook node URL (full URL).



9. Send message from added Messaging API Channel (LINE BOT).
10. Check result.

### Node Input Settings
setup LINE webhook node through UI Node editor.

| Property                         | Mandatory | Description |
| -------------------------------- |:---------:| ----------- |
| LINE Messaging API configuration | Yes       | Configure LINE Messaging API configuration values. |
| Webhook URL                      | Yes       | The URL of an endpoint on your server that can process webhook events sent by the LINE Platform.<br />e.g. /TestWebhook |

#### LINE Webhook Settings
The webhook URL is configured at LINE Messaging API channel in the <a target="_blank" href="https://developers.line.biz/console/">LINE Developers Console</a>.

In your Messaging API channel, to go 'Messaging API' tab, then 'Webhook settings' section.

*Webhook URL must use https protocol*. e.g. Webhook URL "https://Server/TestWebhook"

#### Output
Using *msg* object.

| Property          | Type        | Description |
| ----------------- |:-----------:| ----------- |
| payload           | JSON object | Webhook events and an array of webhook event objects. |

#### More details
This LINE Webhook Node use Channel Secret for accessing security.

Obtain LINE Messaging API Channel Secret at your LINE Messaging API Channel.

See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#webhooks">LINE Messaging API (Webhooks) Document</a>.

See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#webhook-event-objects">Webhook Event Objects</a>.

Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.