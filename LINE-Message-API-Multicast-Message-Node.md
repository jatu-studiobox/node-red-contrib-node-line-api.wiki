![multicast-node](https://user-images.githubusercontent.com/43282496/160457781-c02cc838-0baf-481d-a199-cc85d2422125.png)

NODE-RED node for multicast message to LINE Messaging API channel. You can use LINE Messaging API, multicast message, through this Node.

### Usage

1. Create LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.

2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel (Actually, *LINE Message API Multicast Message Node* use only *Channel Access Token*, but [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node) requires both *Channel Access Token* and *Channel Secret* for configuration).

3. Add Messaging API Channel to LINE application.

4. Find User IDs or Group IDs for multicast message. Go to [How to find User Id, Group Id or replyToken for testing Messaging API](./How-to-find-User-Id,-Group-Id-or-replyToken-for-testing-Messaging-API) for easy finding.

5. Add LINE Message API Multicast Message Node in Node-RED workspace.

6. Configure LINE Messaging API Channel Access Token and Channel Secret in Multicast Message Node. See using [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node)

![multicast-config](https://user-images.githubusercontent.com/43282496/160610485-21e8a7e2-4d21-4853-a428-d5c4f473d25e.png)

7. Setup Node values

![multicast-destination](https://user-images.githubusercontent.com/43282496/160611034-757e46c3-52a5-44c0-b967-f9eb4e6c6a03.png)

 * **Use/Don't use ID list from wired node**. If use ID list from wired node, it does not use destinatin ID list from Node Input.

 * **Desitnation IDs**. Specified destination ID list for multicast message.

![multicast-message-notification](https://user-images.githubusercontent.com/43282496/160611340-c4910436-7f76-4033-9ddb-92dea5436228.png)

 * **Use/Don't use message data from wired node**. If use message data from wired node, it does not use message type and message content from Node Input.
 * **Message Type**, Normal Text (`string`) or Custom Message Format (`JSON`)
 * **Message**, message for multicast.
 * **Disabled Push Notification**, the user does/doesn't receive push notification when the message is sent.

8. Run workflow

9. Check result.

### API Input

When setup node values to **'Use ID list from wired node'**, it uses `msg` object instead node input.

| Property          | Mandatory                                                 | Type           | Description |
| ----------------- |:---------------------------------------------------------:|:--------------:| ----------- |
| destinations      | No (*Yes, if select 'Use ID list from wired node'*)       | `String[]`    | Specified destination ID list for multicast message to  |

When setup node values to **'Use message data from wired node'**, it uses `msg` object instead node input.

| Property          | Mandatory                                                 | Type               | Description |
| ----------------- |:---------------------------------------------------------:|:------------------:| ----------- |
| messageType       | No (*Yes, if select 'Use Message data from wired node'*)  | `int`              | `0` : for normal text message for multicast message.<br />`1` : for custom message format for multicast message. |
| payload           | No (*Yes, if select 'Use Message data from wired node'*)  | `string`<br/>or<br/>`JSON` | `string` : for normal text message<br/>`JSON` : for custom message format<br/>Payload multicast message is validated at runtime. |

### API Output
Result from multicast message by using `msg` object. 

| Property          | Type          | Description |
| ----------------- |:-------------:| ----------- |
| status            | `number`      | Result status code |
| payload           | `string`      | Result status message |

* Output success case
> status = 0
> payload = Multicast message success: {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}

*Remark : {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"} is result from LINE Messaging API response.*

* Output Fail case
> status = *&lt;Error Number&gt;*
> payload = *&lt;Error message&gt;*

### Examples
After install package, see usage examples at Node-RED Import menu at 'node-red-contrib-node-line-api', then 'line-multicast-message-examples'.

### More details
* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#send-multicast-message">LINE Messaging API (Multicast Message) Document</a>.
* See more details about **Custom message format** at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/message-types/">LINE Message Types</a>.
* See more details at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/emoji-list/">List of available LINE emojis</a>.
* Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.