![notify-node](https://user-images.githubusercontent.com/43282496/160648474-3f77214a-cf24-45ec-b1ed-81ec68887ac0.png)

NODE-RED node for publish message notification to LINE Notify. You can use LINE notify API through this Node, include uploading image file.

Three types of messages can be sent.
1. Text
2. Images
3. Sticker

Two modes of usage node can be set.
1. [Manual input data](#manual-input-data-mode)
2. Use data from flow

## Initial usage
1. Create and obtain an Access Token at <a href="https://notify-bot.line.me/" target="_blank">LINE Notify</a> official website.

2. Add LINE Notify Node in Node-RED workspace.

## Node settings
Configure nodes before use.

1. Setup Access Token at LINE Notify API Node.

![Access token](https://user-images.githubusercontent.com/43282496/212538733-0613dda9-306e-4131-9ece-75b1bf7773a1.png)

2. Determined that user doesn't receive or receives Push Notification at LINE Notify when the message is sent.

![line push notification](https://user-images.githubusercontent.com/43282496/212540183-8798b4e7-3556-4e2c-87d6-0222a348608c.png)

![setting push notification](https://user-images.githubusercontent.com/43282496/212538981-f3841684-788d-45b5-a790-c259702b3000.png)

* **Check** : user doesn't receive Push Notification
* **Uncheck** : user receives Push Notification

3. Choose usage data from flow or manual input data.

![select mode](https://user-images.githubusercontent.com/43282496/212539240-58252b43-be19-4911-affa-49d5f4f22814.png)

* **Check** : Use data from flow
* **Uncheck** : Use data from manual input (default)

## Manual input data mode
Default mode. Using data from manual input for publish message to LINE Notify.

### Inputs

#### Tab [ Message ]

![input message](https://user-images.githubusercontent.com/43282496/212542844-9d3b27d8-6e4f-4865-a3c3-04af3b108ce2.png)

| Inputs          | Mandatory                                     | Type          | Description |
| --------------- |:---------------------------------------------:|:-------------:| ----------- |
| Message         | Yes                                           | `string`      | message to publish. 1000 characters max |

#### Tab [ Image ]

![image tab](https://user-images.githubusercontent.com/43282496/212543142-1c31562a-02b1-48ec-83e5-9c01b543455d.png)

| Inputs          | Mandatory                                     | Type          | Description |
| --------------- |:---------------------------------------------:|:-------------:| ----------- |
| Not use         | Yes                                           | `boolean`     | Not use image with LINE Notify. |
| Image URL       | Yes                                           | `boolean`     | Use image URL with LINE Notify. |
| Upload Image    | Yes                                           | `boolean`     | Use upload a image file to the LINE server. Should be an absolute path to upload image file, e.g. `C:\folder\image.jpg` <br/>*Remark : Support `.png` and `.jpg`* |


 * **Not use**. Not use image with LINE Notify.

 * **Image URL**. Use image URL with LINE Notify.

   * **Fullsize URL**. Image URL of full size image. Maximum size of 2048×2048px JPEG

   * **Thumbnail URL**. Image URL of thumbnail image. Maximum size of 240×240px JPEG

 * **Upload Image**. Use upload a image file to the LINE server. Should be an absolute path to upload image file, e.g. `C:\folder\image.jpg` <br/>*Remark : Support `.png` and `.jpg`*

![notify-sticker](https://user-images.githubusercontent.com/43282496/160658565-02fd50f9-a1a4-4444-adeb-45b1e130133d.png)

 * **Use/Don't use Sticker**. Use or don't use sticker with LINE Notify..

   * **Package ID**. LINE Package Id of sticker Id

   * **Sticker ID**. LINE Sticker Id

6. Run workflow

7. Check result.

### API Input
When setup node values to **'Use external data'**, it uses `msg` object instead node input.

| Property          | Mandatory                                     | Type          | Description |
| ----------------- |:---------------------------------------------:|:-------------:| ----------- |
| payload           | Yes                                           | `string`      | Notification message. 1000 characters max. |
| useImageUrl       | No (*If not send, automated set to `false`*)  | `boolean`     | `true` : Use image URL with LINE Notify. Additional `imageFullsizeUrl` and `imageThumbnailUrl` must be specified.<br />`false` : Not use image URL with LINE Notify. |
| imageFullsizeUrl  | No (*Yes, if useImageUrl is `true`*)          | `string`      | Image URL. Maximum size of 2048×2048px JPEG.  |
| imageThumbnailUrl | No (*Yes, if useImageUrl is `true`*)          | `string`      | Image URL. Maximum size of 240×240px JPEG.    |
| useImageFile      | No (*If not send, automated set to `false`*)  | `boolean`     | `true` : Upload a image file to the LINE server. Additional `imageFile` must be specified.<br />`false` : Not upload a image file to the LINE server.|
| imageFile         | No (*Yes, if useImageFile is `true`*)         | `string`      | Should be an absolute path to upload image file, e.g. `C:\folder\image.jpg` (Support `.png` and `.jpg`)<br />If you specified all `imageFullsizeUrl`, `imageThumbnailUrl` and `imageFile`. The `imageFile` takes precedence. See more detail at <a href="https://notify-bot.line.me/doc/en/" target="_blank">LINE Notify API Document</a> |
| useSticker        | No (*If not send, automated set to `false`*)  | `boolean`     | `true` : Use sticker with LINE Notify. Additional `stickerPackageId` and `stickerId` must be specified.<br />`false` : Not use sticker with LINE Notify. |
| stickerId         | No (*Yes, if useSticker is `true`*)           | `number`      | LINE Sticker Id. See more details at <a href="https://developers.line.biz/en/docs/messaging-api/sticker-list/" target="_blank">LINE List of available stickers</a> |
| stickerPackageId  | No (*Yes, if useSticker is `true`*)           | `number`      | LINE Package Id of sticker Id. See more details at <a href="https://developers.line.biz/en/docs/messaging-api/sticker-list/" target="_blank">LINE List of available stickers</a> |

### API Output
Using `msg` object. 

| Property          | Type          | Description           |
| ----------------- |:-------------:| --------------------- |
| status            | `number`      | Result status code    |
| payload           | `string`      | Result status message |

### Examples
After install package, see usage examples at Node-RED Import menu at `node-red-contrib-node-line-api`, then `line-notify-examples`.

### More details
* See more details at <a href="https://notify-bot.line.me/doc/en/" target="_blank">LINE Notify API Document</a>.
* See more details about Sticker ID and Package ID at <a href="https://developers.line.biz/en/docs/messaging-api/sticker-list/" target="_blank">LINE List of available stickers</a>.