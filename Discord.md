# Sending a Message
Sending a (plain) message can be done using the `sendMessage` function.
`webhookUrl`: The URL of your Discord webhook.
`message`: The content of the message.

# Sending an Embed
To send an embed, use the `sendEmbed` function.
`webhookUrl`: The URL of your Discord webhook.
`title`: The title of the embed
`description`: The description of the embed. Can be empty.
`color` (optional): The color to use for the embed, represented by a decimal value. Examples: 3066993 (green), 15158332 (red), 16776960 (yellow).
`fields` (optional): Fields to include in the header, represented by an array of a two-string array (title and value). Example: `[['Title', 'Value'], ['Title2', 'Value2']]`.
`footer` (optional): The embed's footer.
`url` (optional): The URL that the embed's title links to.

# Sending Files
Sending files can be done using the `sendFiles`-function.
`webhookUrl`: The URL of your Discord webhook.
`files`: An array of the paths of files to send.
`message` (optional): The content of the message.