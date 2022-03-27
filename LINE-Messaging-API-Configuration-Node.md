This configuration node is for sharing LINE Messaging API configuration values to LINE Messaging API Node group, while configure values once time. It had be integrated with each LINE Messaging API Nodes.

![configuration1](https://user-images.githubusercontent.com/43282496/160279337-2606c726-6a8f-447d-9705-f09c4292222e.png)

![configuration2](https://user-images.githubusercontent.com/43282496/160279624-e82f86d7-a7cd-427c-ae22-3b9c9bdaa95c.png)

#### Usage
1. Created LINE Messaging API Channel in LINE Developer console.
2. Obtain a Channel Access Token and Channel Secret from your created LINE Messaging API Channel.
3. In Node-RED, add a LINE Messaging API Channel Node in workspace.
4. In each LINE Messaging API Channel Node, there is an integrated LINE Messaging API Configuration Node.
5. Input LINE Messaging API configuration values.
6. If you add more LINE Messaging API Channel Nodes in your workspace, you can suddenly select from configuration list.