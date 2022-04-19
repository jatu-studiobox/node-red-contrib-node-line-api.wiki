![reply-node](https://user-images.githubusercontent.com/43282496/160627416-1a10c9c6-3816-4d97-9282-68dedb917f56.png)

NODE-RED node for reply message to LINE Messaging API channel.

### Usage

1. Create LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.

2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel (Actually, *LINE Message API Reply Message Node* use only *Channel Access Token*, but [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node) requires both *Channel Access Token* and *Channel Secret* for configuration).

3. Add Messaging API Channel to LINE application.

4. Add LINE Message API Reply Message Node in Node-RED workspace. Normally, LINE Message API Reply Message Node use with [LINE Webhook Node](./LINE-Webhook-Node) for automatic reply when Webhook tricked. Morever, LINE Message API Reply Message Node uses `replyToken` for reply message. So, using LINE Message API Reply Message Node with [LINE Webhook Node](./LINE-Webhook-Node) are easier than use single LINE Message API Reply Message Node.

5. Configure LINE Messaging API Channel Access Token and Channel Secret in Reply Message Node. See using [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node)

![reply-config](https://user-images.githubusercontent.com/43282496/160636198-2f777b33-fdd9-44cb-89ea-638cefa14228.png)

6. Setup Node values

![reply-token](https://user-images.githubusercontent.com/43282496/160636588-acd61da2-9a3b-4944-bdb7-ae77ee1d94bb.png)

 * **Use/Don't Use Reply Token from wired node**. If use reply Token from wired node, it does not use Reply Token from Node Input.<br/>You can find `replyToken` for reply message by go to [How to find User Id, Group Id or replyToken for testing Messaging API](./How-to-find-User-Id,-Group-Id-or-replyToken-for-testing-Messaging-API) at solution NO 2.<br/>*Remark : The replyToken come with the request will only valid for about 30 seconds*. [See reference](https://www.line-community.me/en/question/5ef6f155851f74ab9c188d41/reply-token)

![reply-message-notifacation](https://user-images.githubusercontent.com/43282496/160640059-ee968229-e3fa-4651-8fc0-a584fafa4ffd.png)

 * **Use/Don't use Message data from wired node**. If use message data from wired node, it does not use message type and message content from Node Input.
 * **Message Type**, Normal Text (`string`) or Custom Message Format (`JSON`)
 * **Message**, message for reply.
 * **Disabled Push Notification**, the user does/doesn't receive push notification when the message is sent.

7. Run workflow

8. Check result.

### API Input
When setup node values to **'Use Reply Token from wired node'**, it uses `msg` object instead node input.

| Property       | Mandatory                                                 | Type             | Description |
| -------------- |:---------------------------------------------------------:|:----------------:| ----------- |
| replyToken     | No (*Yes, if select 'Use Reply Token from wired node'*)   | `string`         | Specified Reply Token value for reply message to. |

When setup node values to **'Use message data from wired node'**, it uses `msg` object instead node input.

| Property          | Mandatory                                                 | Type                       | Description |
| ----------------- |:---------------------------------------------------------:|:--------------------------:| ----------- |
| messageType       | No (*Yes, if select 'Use Message data from wired node'*)  | `int`                      | `0` : for normal text message for reply message.<br />`1` : for custom message format for reply message. |
| payload           | No (*Yes, if select 'Use Message data from wired node'*)  | `string`<br/>or<br/>`JSON` | `string` : for normal text message<br/>`JSON` : for custom message format<br/>Payload reply message is validated at runtime. |

### API Output
Result from reply message by using `msg` object. 

| Property          | Type          | Description |
| ----------------- |:-------------:| ----------- |
| status            | `number`      | Result status code |
| payload           | `string`      | Result status message |

* Output success case
> status = 0
> payload = Reply message success: {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}

*Remark : {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"} is result from LINE Messaging API response.*

* Output Fail case
> status = *&lt;Error Number&gt;*
> payload = *&lt;Error message&gt;*

### Examples
After install package, see usage examples at Node-RED Import menu at `node-red-contrib-node-line-api`, then `line-reply-message-examples`. There are using 'function' node for managing events message from LINE Webhook Node too.

### More details
* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#send-reply-message">LINE Messaging API (Send reply message) Document</a>.
* See more details about **Custom message format** at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/message-types/">LINE Message Types</a>.
* See more details at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/emoji-list/">List of available LINE emojis</a>.
* Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.
