**Version 0.8.10**
* Update readme file

**Version 0.8.9**
* Update readme file

**Version 0.8.7**
* Fix upload image file on linux

**Version 0.8.6**
* Add emoji picker feature to LINE Notify API node (text message only)
* Update used package @line/bot-sdk from v7.4.0 to v7.5.2 and axios from v0.25.0 to v1.2.2
* New arrangement LINE Notify API node help document

**Version 0.8.5**
* Add Quick Reply operation nodes for Quick Reply feature.
* Add Quick Reply feature to Push, Multicast, Broadcast, Reply Message Nodes.

**Version 0.8.3**
* Add links official LINE Notify and LINE Messaging API to README.

**Version 0.8.2**
* Edited and re-organized documents and helps.

**Version 0.8.1**
* Add new LINE replyToken Provider Node. Easy to reply message after get Message Events from Webhook.

**Version 0.8.0**
* Add new LINE Messaging API Configuration Node for sharing configuration between nodes.
* Modify all LINE Messaging API Nodes to use Messaging API Configuration Node instead of input Channel Access Token and Channel Secret each node.
* Fix all LINE Messaging API Nodes examples to support using Messaging API Configuration Node

**Version 0.7.6**
* Add new LINE Messaging API, Node Reply Message

**Version 0.7.5**
* Add new LINE Webhook Node

**Version 0.7.4**
* Add new LINE Messaging API, Node Broadcast Message
* Fix node help usage
* Fix bug not send parameter disable notifaction in multicast and push node

**Version 0.7.3**
* Add new LINE Messaging API, Node Multicast Message

**Version 0.7.1**
* Edit display nodes in palette
* Edit node desciption in help

**Version 0.7.0**
* Add new LINE Messaging API, Node Push Message
* Re-structures project folder

**Version 0.6.0**
* Fix LINE Notify node. Change to use 'payload' property instead of 'message'.
* Fix LINE Notify node. Properties 'useImageUrl', 'useImageFile' and 'useSticker' change to 'no mandatory'.
* Fix LINE Notify node. Fix examples for support new changing.
* Change help.

**Version 0.5.3**
* Fix upload image, check existing image file
* Add example flows for LINE Notify API
* Add bugs URL supplied
* Add something in package.json
* Fix README 
* Remove none use packages