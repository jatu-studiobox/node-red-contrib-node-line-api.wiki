![quick-reply-collector-node](https://user-images.githubusercontent.com/43282496/164002142-16cf3e8b-6fc1-49ef-be17-0f38ad4dc8ab.png)

LINE Quick Reply Collector Node. No need to code. Easy to collect result from Quick Reply Item Node for creation quick reply by user taps a button or an image in a message.

This node uses together with [LINE Messaging API Quick Reply Item Node](./LINE-Message-API-Quick-Reply-Item-Node).

![example-screen](https://user-images.githubusercontent.com/43282496/163993077-d4143fa5-b27a-48a6-b279-7ba6d50f2ee5.png)

### Usage

`1.` Add this node work with LINE Messaging API flow. Connected input by LINE Messaging API Quick Reply Item Nodes.

![add-quick-reply-collector](https://user-images.githubusercontent.com/43282496/164004546-905e5d38-2eea-4952-97bc-c0013c418349.png)

`2.` Setup Node values

![config-collector](https://user-images.githubusercontent.com/43282496/164005621-21bc2e4a-f56b-4fa3-a5e6-af4b00b452fb.png)

 * **Number of items**. Number of items used. Maximum used is 13.

### API Input
Uses `msg` object.

| Property           | Mandatory  | Type             | Description |
| ------------------ |:----------:|:----------------:| ----------- |
| useQuickReplyItem  | No         | `boolean`        | Use/Not use QuickReply Item. <br/>*Remark*: Send value from API takes precedence node setting. |

### API Output
Result from Quick Reply Collector node by using `msg` object. 

| Property          | Type          | Description |
| ----------------- |:-------------:| ----------- |
| quickReplyItems   | `object[]`    | `Array` of Quick Reply Item object (only items whose `Use Quick Reply Item` value is `true`). |

#### Example output

`[
    {
        "type": "action",
        "action": {
            "type": "location",
            "label": "Current location"
        }
    },
    {
        "type": "action",
        "action": {
            "type":"cameraRoll",
            "label":"Camera Roll"
        }
    }
]`

### Examples
After install package, see usage examples at Node-RED Import menu at `node-red-contrib-node-line-api`, then `line-quick-reply-examples`.

### More details

* See more details at <a href="https://developers.line.biz/en/docs/messaging-api/using-quick-reply/" target="_blannk">Using quick replies</a>.
* See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#action-objects">LINE Messaging API: Action Objects</a>.