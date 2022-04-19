![broadcast-node](https://user-images.githubusercontent.com/43282496/160420394-2e881a95-ffbd-478b-afc8-e6f5291c860c.png)

NODE-RED node for broadcast message to LINE Messaging API channel. You can use LINE Messaging API, broadcast message, through this Node.

### Usage

1. Create LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.

2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel (Actually, *LINE Message API Broadcast Message Node* use only *Channel Access Token*, but [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node) requires both *Channel Access Token* and *Channel Secret* for configuration).

3. Add Messaging API Channel to LINE application.

4. Add LINE Message API Broadcast Message Node in Node-RED workspace.

5. Configure LINE Messaging API Channel Access Token and Channel Secret in Broadcast Message Node. See using [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node)

![broadcast-config](https://user-images.githubusercontent.com/43282496/160432170-ff8fcfc7-c881-4f21-8271-31aaface2fd5.png)

6. Setup Node values

![broadcast-setup](https://user-images.githubusercontent.com/43282496/160443116-8eaa5336-6d72-4f08-9e65-5af8dfb7a4e8.png)

 * **Use/Don't use message data from wired node**. If use message data from wired node, it does not use message type and message content from Node Input.
 * **Message Type**, Normal Text (`string`) or Custom Message Format (`JSON`)
 * **Message**, message for broadcast.
 * **Disabled Push Notification**, the user does/doesn't receive push notification when the message is sent.

7. Run workflow.

8. Check result.

### API Input
When setup node values to **'Use message data from wired node'**, it uses `msg` object instead node input.

| Property          | Mandatory                                                 | Type             | Description |
| ----------------- |:---------------------------------------------------------:|:----------------:| ----------- |
| messageType       | No (*Yes, if select 'Use Message data from wired node'*)  | `int`            | `0` : for normal text message for broadcast message.<br />`1` : for custom message format for broadcast message. |
| payload           | No (*Yes, if select 'Use Message data from wired node'*)  | `string`<br/>or<br/>`JSON` | `string` : for normal text message<br/>`JSON` : for custom message format<br/>Payload broadcast message is validated at runtime. |

### API Output
Result from broatcast message by using `msg` object. 

| Property          | Type          | Description |
| ----------------- |:-------------:| ----------- |
| status            | `number`      | Result status code |
| payload           | `string`      | Result status message |

* Output success case
> status = 0
> payload = Broadcast message success: {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}

*Remark : {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"} is result from LINE Messaging API response.*

* Output Fail case
> status = *&lt;Error Number&gt;*
> payload = *&lt;Error message&gt;*

### Examples
After install package, see usage examples at Node-RED Import menu at `node-red-contrib-node-line-api`, then `line-broadcast-message-examples`.

### More details
* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#send-broadcast-message">LINE Messaging API (Broadcast Message) Document</a>.
* See more details about **Custom message format** at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/message-types/">LINE Message Types</a>.
* See more details at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/emoji-list/">List of available LINE emojis</a>.
* Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.