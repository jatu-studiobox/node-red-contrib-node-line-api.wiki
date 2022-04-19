![quick-reply-item-node](https://user-images.githubusercontent.com/43282496/163945146-12998c22-3208-4998-bdb6-27554d6e1b2e.png)

LINE Quick Reply Item Node. No need to code. Easy to create Quick Reply item for quick reply by user taps a button or an image in a message.

This node uses with LINE Quick Reply Collector Node [LINE Messaging API Quick Reply Collector Node](./LINE-Message-API-Quick-Reply-Collector-Node).

![example-screen](https://user-images.githubusercontent.com/43282496/163993077-d4143fa5-b27a-48a6-b279-7ba6d50f2ee5.png)

### Usage

`1.` Add this node work with LINE Messaging API flow. 

![add-quick-reply](https://user-images.githubusercontent.com/43282496/163980184-d83e0de7-5576-4e2d-a4c6-a62ca1e4bafb.png)

`2.` Setup Node values

![config1](https://user-images.githubusercontent.com/43282496/163984513-24659775-11fd-44ce-bc4a-36649135ea58.png)

 * **Use/Don't use Quick Reply Item**. Use for need to use this Quick Reply Item, the other hand not use if don't need to use this Quick Reply Item. Default value is 'Use'.
 * **Action**. Types of actions for bot to take when a user taps a button or an image in a message. There are `Postback`, `Message`, `URI`, `Datetime picker`, `Camera`, `Camera roll` and `Location`.
 * **Image URL**. *(Optional)* Icon for displaying on Quick Reply buttons. Icon URL must use https, file type PNG and aspectRatio 1:1 (or rectangle).
 * **Label**. Label on quick reply buttons. Max character limit: 20.

`2.1` Additional configuration for `Message` Action 

![config2](https://user-images.githubusercontent.com/43282496/163987817-cf775650-1757-4a8d-86b3-edca31ff4d94.png)

 * **Text**. Text sent when the action is performed. Max character limit: 300.
 
`2.2` Additional configuration for `URI` Action 

![config3](https://user-images.githubusercontent.com/43282496/163990501-97a5db7a-2eb9-4e53-b0fb-748bcedde25e.png)

 * **URL**. URL opened when the action is performed. Max character limit: 1000.
 * **URL Desktop**. *(Optional)* URL opened on LINE for macOS and Windows when the action is performed. Max character limit: 1000.

The available schemes are `http`, `https` and `tel`.
<br/>Ex1. http://www.domainname.com
<br/>Ex2. https://www.domainname.com
<br/>Ex3. tel:0909990099 [9-10 digits]
<br/><a href="https://developers.line.biz/en/docs/messaging-api/using-line-url-scheme/" target="_black">See Using LINE features with the LINE URL scheme</a>

`2.3` Additional configuration for `Postback` Action 

![config4](https://user-images.githubusercontent.com/43282496/163991893-33d273f1-3bea-4cac-a964-f4e9b2b98a3e.png)

 * **Data**. String returned via webhook in the `postback.data` property of the <a href="https://developers.line.biz/en/reference/messaging-api/#postback-event" target="_blank">postback event</a>. Max character limit: 300.
 * **Display Text**. Text displayed in the chat as a message sent by the user when the action is performed. Max character limit: 300.

`2.4` Additional configuration for `Datetime picker` Action 

![config5](https://user-images.githubusercontent.com/43282496/163993955-2d62cd17-24ea-49d4-90f0-056426800577.png)

 * **Data**. String returned via webhook in the `postback.data` property of the <a href="https://developers.line.biz/en/reference/messaging-api/#postback-event" target="_blank">postback event</a>. Max character limit: 300.
 * **Mode**. Action mode.<br />
`Date`: Pick date<br />
`Time`: Pick time<br />
`Datetime`: Pick date and time
 * **Initial**. *(Optional)* Initial value of date or time.
 * **Min**. *(Optional)* Smallest date or time value that can be selected. Must be less than the `Max` value.
 * **Max**. *(Optional)* Largest date or time value that can be selected. Must be greater than the `Min` value.

The available schemes are `Min ≤ Initial ≤ Max`

Date format is `dd/mm/yyyy`. Time format is `hh:mm`. Use 24h time.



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
