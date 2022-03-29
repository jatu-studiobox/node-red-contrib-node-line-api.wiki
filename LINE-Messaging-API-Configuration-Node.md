![Configuration Node](https://user-images.githubusercontent.com/43282496/160284601-f08f3ae6-5aa7-40d6-a438-646b72698a93.png)

This configuration node is for sharing LINE Messaging API configuration values to LINE Messaging API Node group, while configure values once time. It had be integrated with each LINE Messaging API Nodes.

### Usage
1. Created LINE Messaging API Channel in LINE Developer console. Use this official document <a href="https://developers.line.biz/en/docs/messaging-api/getting-started/" target="_blank">Getting started with the Messaging API</a> to create your own LINE Messaging API.

2. Obtain a *Channel Access Token* and *Channel Secret* from your created LINE Messaging API Channel.

  * In your LINE Messaging API channel, you can found *Channel Access Token* at *Messaging API* tab, then title *'Channel access token'*.

![messaging-api-tab](https://user-images.githubusercontent.com/43282496/160575411-c9a9868c-1e16-4887-b7ba-2f9f80672133.png)

![channel-access-token](https://user-images.githubusercontent.com/43282496/160589515-9d55cee4-0f8d-4bf1-9be5-a05f092d4874.png)

  * In your LINE Messaging API channel, you can found *Channel Secret* at *Basic settings* tab, then title *'Channel secret'*.

![basic-settings-tab](https://user-images.githubusercontent.com/43282496/160574262-17a95980-056d-4d0e-a511-fc93369e8979.png)

![channel-secret](https://user-images.githubusercontent.com/43282496/160589613-188ab555-9142-483f-ae05-4239e3b56a87.png)

3. In Node-RED, add a LINE Messaging API Channel Node in workspace.

4. In each LINE Messaging API Channel Node, there is an integrated LINE Messaging API Configuration Node.

![Integrated in each LINE Messaging Nodes](https://user-images.githubusercontent.com/43282496/160279863-787a3032-45d4-4559-9fce-4c8b061fa753.png)

5. Input LINE Messaging API configuration values.

![Once configuration](https://user-images.githubusercontent.com/43282496/160279758-4692dcd6-821d-447e-8b8d-f7bddea5a441.png)

6. If you add more LINE Messaging API Channel Nodes in your workspace, you can suddenly select from configuration list.

![shared configuration](https://user-images.githubusercontent.com/43282496/160284779-d614171d-3344-404f-9084-3f5715c85943.png)

### More details
* Node has paste function data from clipboard, so allow paste permmision in browser to able to work paste function.