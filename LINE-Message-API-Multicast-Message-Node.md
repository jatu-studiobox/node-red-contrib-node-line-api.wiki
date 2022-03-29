![multicast-node](https://user-images.githubusercontent.com/43282496/160457781-c02cc838-0baf-481d-a199-cc85d2422125.png)

NODE-RED node for multicast message to LINE Messaging API channel. You can use LINE Messaging API, multicast message, through this Node.

### Usage

1. Create LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.
2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel (Actually, LINE Message API Broadcast Message use only *Channel Access Token*, but [Configuation Node](./LINE-Messaging-API-Configuration-Node) require both *Channel Access Token* and *Channel Secret* for configuration).
3. Add Messaging API Channel to LINE application.
4. Find destination ID list for multicast message to. By Default, after you created LINE Messaging API Channel, there is *your LINE account's user ID* to use this to send yourself test messages with the Messaging API. 
   * Doing so requires you to add your channel as a friend on LINE by scanning the QR code on the *Messaging API* tab.

![messaging-api-tab](https://user-images.githubusercontent.com/43282496/160575411-c9a9868c-1e16-4887-b7ba-2f9f80672133.png)

![qrcode](https://user-images.githubusercontent.com/43282496/160576077-d79a599d-c24c-4d17-90f4-9e6967ac5d22.png)

   * Found your LINE account's user ID at *Basic Settings* tab

![basic-settings-tab](https://user-images.githubusercontent.com/43282496/160574262-17a95980-056d-4d0e-a511-fc93369e8979.png)




There is an easy way to find it by using the Webhook Node to help. See [Example-get-User-Id-or-Group-Id-from-Message-Events](../Example-get-User-Id-or-Group-Id-from-Message-Events).
5. Configure LINE Messaging API Channel Access Token and Channel Secret in Multicast Message Node.
6. Setup Node mode
* Use/Don't use message data from wired node.
* Use/Don't use destination ID list from wired node.
7. Setup other notify options
8. Run workflow
9. Check result.

#### Input
Using *msg* object.

| Property          | Mandatory                                                 | Type           | Description |
| ----------------- |:---------------------------------------------------------:|:--------------:| ----------- |
| destinations      | No (*Yes, if select 'Use ID list from wired node'*)       | String []      | Specified destination ID list for multicast message to |
| messageType       | No (*Yes, if select 'Use Message data from wired node'*)  | int            | *0* : for normal text message for multicast message.<br />*1* : for custom message format for multicast message. |
| payload           | No (*Yes, if select 'Use Message data from wired node'*)  | string or JSON | Type *string* for normal text message<br/>Type *JSON* for custom message format<br/>Node multicast message check payload type at runtime |

#### Output
Using *msg* object.

Output success - status = 0, payload = Multicast message success: {"x-line-request-id":"xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}

Output Fail - status = *&lt;Error Number&gt;*, payload = *&lt;Error message&gt;*

| Property          | Type        | Description |
| ----------------- |:-----------:| ----------- |
| status            | number      | Result status code |
| payload           | string      | Result status message |

#### More details
Obtain LINE Messaging API Channel Access Token at your LINE Messaging API Channel.

See more details at <a target="_blank" href="https://developers.line.biz/en/reference/messaging-api/#send-multicast-message">LINE Messaging API (Multicast Message) Document</a>.

Custom message format can see more details at <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/message-types/">LINE Message Types</a>.

For more information, see <a target="_blank" href="https://developers.line.biz/en/docs/messaging-api/emoji-list/">List of available LINE emojis.</a>

Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.