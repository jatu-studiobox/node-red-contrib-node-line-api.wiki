![replytoken-node](https://user-images.githubusercontent.com/43282496/160643579-d2363f30-3d8f-440d-8e0b-43077a77ec8f.png)

NODE-RED node for using connect next to LINE Webhook node. In order to take entry Message Events object, and then extract and pass the Reply Token to next node, such as send Reply Token to LINE Reply Message node for reply message.

LINE replyToken Provider Node is helper functional node (use for easy to reply).

*Remark : If there are Message Events object more than one, LINE ReplyToken Provider Node do loop for extract Reply Token from each Message Event.*

### Usage

Basic use, connected between LINE Webhook node and LINE Reply Message node.

![replytoken-conjunction](https://user-images.githubusercontent.com/43282496/160646770-271539a5-56c8-4adf-917f-44c51be7f6b2.png)

### API Input
Using `msg` object.

| Property   | Type       | Description |
| ---------- |:----------:| ----------- |
| payload    | `JSON`     | Using output Message Events object from [LINE Webhook Node](./LINE-Webhook-Node) |

### API Output
Result from ReplyToken Provider Node by using `msg` object. 

| Property    | Type      | Description |
| ----------- |:---------:| ----------- |
| payload     | `JSON`    | Each Message Event object |
| replyToken  | `string`  | replyToken for using reply message |

### Examples
After install package, see usage examples at Node-RED Import menu at 'node-red-contrib-node-line-api', then 'line-bot-replyToken-provider-examples'. It will be used in conjunction with [LINE Webhook Node](./LINE-Webhook-Node) and [LINE Reply Message Node](./LINE-Message-API-Reply-Message-Node) as well.

### More details
* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#send-reply-message">LINE Messaging API (Send reply message) Document</a>.
* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#webhook-event-objects">Webhook Event Objects</a>.
