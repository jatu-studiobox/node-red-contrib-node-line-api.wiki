This configuration node is for sharing LINE Messaging API configuration values to LINE Messaging API Node group, while configure values once time. It had be integrated with each LINE Messaging API Nodes.

![Integrated with each LINE Messaging API Configuration Node](https://user-images.githubusercontent.com/43282496/160279337-2606c726-6a8f-447d-9705-f09c4292222e.png)

![Once configuration](https://user-images.githubusercontent.com/43282496/160279758-4692dcd6-821d-447e-8b8d-f7bddea5a441.png)

#### Usage
1. Created LINE Messaging API Channel in LINE Developer console.
2. Obtain a Channel Access Token and Channel Secret from your created LINE Messaging API Channel.
3. In Node-RED, add a LINE Messaging API Channel Node in workspace.
4. In each LINE Messaging API Channel Node, there is an integrated LINE Messaging API Configuration Node.
5. Input LINE Messaging API configuration values.
6. If you add more LINE Messaging API Channel Nodes in your workspace, you can suddenly select from configuration list.