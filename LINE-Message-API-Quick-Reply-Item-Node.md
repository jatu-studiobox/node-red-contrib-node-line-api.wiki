![quick-reply-item-node](https://user-images.githubusercontent.com/43282496/163945146-12998c22-3208-4998-bdb6-27554d6e1b2e.png)

LINE Quick Reply Item Node. No need to code. Easy to create Quick Reply item for quick reply by user taps a button or an image in a message.

This node uses with LINE Quick Reply Collector Node [LINE RMessaging API Quick Reply Collector Node](./LINE-Message-API-Quick-Reply-Collector-Node).

### Usage

1. Create LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.

2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel (Actually, *LINE Message API Push Message Node* use only *Channel Access Token*, but [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node) requires both *Channel Access Token* and *Channel Secret* for configuration).

3. Add Messaging API Channel to LINE application.

4. Find User IDs or Group IDs for push message. Go to [How to find User Id, Group Id or replyToken for testing Messaging API](./How-to-find-User-Id,-Group-Id-or-replyToken-for-testing-Messaging-API) for easy finding.

5. Add LINE Message API Push Message Node in Node-RED workspace.

6. Configure LINE Messaging API Channel Access Token and Channel Secret in Push Message Node. See using [LINE Messaging API Configuration Node](./LINE-Messaging-API-Configuration-Node)

![push-config](https://user-images.githubusercontent.com/43282496/160619414-272c9aa1-c3b6-4143-bf57-c0456157eb06.png)

7. Setup Node values

![push-destination](https://user-images.githubusercontent.com/43282496/160624831-75adf22a-0ddc-4e14-9dd3-59d0cb6e54c5.png)

 * **Use/Don't use ID data from wired node**. If use ID from wired node, it does not use ID from Node Input.

 * **Desitnation ID**. Specified destination ID for push message.

![push-message-notifacation](https://user-images.githubusercontent.com/43282496/160619919-4330f222-0f03-4430-a317-18acc4d4aa7b.png)

 * **Use/Don't use Message data from wired node**. If use message data from wired node, it does not use message type and message content from Node Input.
 * **Message Type**, Normal Text (`string`) or Custom Message Format (`JSON`)
 * **Message**, message for push.
 * **Disabled Push Notification**, the user does/doesn't receive push notification when the message is sent.

8. Run workflow

9. Check result.

### API Input
When setup node values to **'Use ID data from wired node'**, it uses `msg` object instead node input.

| Property          | Mandatory                                                 | Type             | Description |
| ----------------- |:---------------------------------------------------------:|:----------------:| ----------- |
| destinationId     | No (*Yes, if select 'Use ID data from wired node'*)       | `string`         | Specified destination ID for push message to |

When setup node values to **'Use message data from wired node'**, it uses `msg` object instead node input.

| Property          | Mandatory                                                 | Type                       | Description |
| ----------------- |:---------------------------------------------------------:|:--------------------------:| ----------- |
| messageType       | No (*Yes, if select 'Use Message data from wired node'*)  | `int`                      | `0` : for normal text message for push message.<br />`1` : for custom message format for push message. |
| payload           | No (*Yes, if select 'Use Message data from wired node'*)  | `string`<br/>or<br/>`JSON` | `string` : for normal text message<br/>`JSON` : for custom message format<br/>Payload push message is validated at runtime. |

### API Output
Result from push message by using `msg` object. 

| Property          | Type          | Description |
| ----------------- |:-------------:| ----------- |
| status            | `number`      | Result status code |
| payload           | `string`      | Result status message |

* Output success case
> status = 0
> payload = Push message success: {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}

*Remark : {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"} is result from LINE Messaging API response.*

* Output Fail case
> status = *&lt;Error Number&gt;*
> payload = *&lt;Error message&gt;*

### Examples
After install package, see usage examples at Node-RED Import menu at 'node-red-contrib-node-line-api', then 'line-push-message-examples'.

### More details

* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#send-push-message">LINE Messaging API (Push Message) Document</a>.
* See more details about **Custom message format** at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/message-types/">LINE Message Types</a>.
* See more details at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/emoji-list/">List of available LINE emojis</a>.
* Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.
