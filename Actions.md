Actions are what can be performed as certain times of the upload process but not directly affect it.


## Actions
Specify what actions you want to perform when the upload completes.
  - **Triggers**: Choose what triggers the action to execute.
  - **When To Execute**: Choose what the condition is for the action to execute.
  - Always
  - Never
  - IfSuccessful
  - IfFailed

### DiscordMessageChannelAction
Use a bot to send a message to a channel on a discord server.
- **App**: Which App/Bot will be sending the message
- **Channel**: What channel in the Discord server to send the message to
- **Server**: What Discord server to send the message to
- **Text**: What text to send
- **Embeds**: A list of embeds to send with the message. This is optional and can be used to format the message nicely.
  - **Color**: The color of the embed in hexidecimal. This is optional.
  - **Description**: The description of the embed. This is optional.
  - **Title**: The title of the embed. This is optional.

### SlackMessageChannelAction
Use a bot to send a message to a channel on a Slack server.
- **App**: Which App/Bot will be sending the message
- **Server**: What server to send the message to
- **Channel**: What channel in the server to send the message to
- **Text**: What text to send
- **Attachments**: A list of attached messages with the message. This is optional and can be used to format the message nicely.
- **ResponseFormatName**: When sending a Slack message we receive a Timestamp of that message. If a formatName is provided then that TS is saved as a string format to be used elsewhere in the Upload Task. eg: editing it as a post action.

### SlackUpdateMessageChannelAction
Use a bot to send a message to a channel on a Slack server.
- **App**: Which App/Bot will be sending the message
- **Server**: What server to send the message to
- **Channel**: What channel in the server to send the message to
- **Text**: What text to update it to
- **Attachments**: A list of attached messages with the message. This is optional and can be used to format the message nicely.
- **Message Timestamp**: The TimeStamp of the message we want to update.

