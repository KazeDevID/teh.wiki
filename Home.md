# Teh - API Quick Reference

## Installation & Setup

```javascript
const TelegramBot = require('teh-bot');
const bot = new TelegramBot('YOUR_BOT_TOKEN', { polling: true });
```

## Configuration Options

```javascript
{
  polling: true,              // Enable long polling
  pollingInterval: 1000,      // Polling interval in ms
  pollingTimeout: 30,         // Long polling timeout in seconds
  webhook: false,             // Enable webhook mode
  webhookPort: 3000,          // Webhook server port
  webhookPath: '/webhook',    // Webhook URL path
  requestTimeout: 30000,      // HTTP request timeout in ms
  allowedUpdates: []          // Array of update types to receive
}
```

## Core Methods

### Modern Unified Messaging (Baileys Style) [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L101)
The `sendMessage` method is now unified. You can send text or media by passing an object.

```javascript
// Send text
await bot.sendMessage(chatId, 'Hello world!')

// Send Image
await bot.sendMessage(chatId, { 
  image: './photo.jpg', 
  caption: 'Check this out!' 
})

// Send Video
await bot.sendMessage(chatId, { 
  video: fs.createReadStream('./clip.mp4'),
  caption: 'A cool video'
})

// Send Buffer
await bot.sendMessage(chatId, { 
  document: Buffer.from('hello'), 
  filename: 'test.txt' 
})
```

### Bot Information
```javascript
await bot.getMe()
```

### Sending Messages
- **Text**: `await bot.sendMessage(chatId, 'Hello!', { parse_mode: 'HTML' })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L101)
- **Photo**: `await bot.sendPhoto(chatId, photo, { caption: 'Photo' })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L129)
- **Document**: `await bot.sendDocument(chatId, document)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L137)
- **Audio**: `await bot.sendAudio(chatId, audio)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L133)
- **Video**: `await bot.sendVideo(chatId, video)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L141)
- **Animation**: `await bot.sendAnimation(chatId, gif)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L145)
- **Voice**: `await bot.sendVoice(chatId, voice)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L149)
- **Video Note**: `await bot.sendVideoNote(chatId, videoNote)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L153)
- **Sticker**: `await bot.sendSticker(chatId, sticker)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L157)
- **Location**: `await bot.sendLocation(chatId, lat, lon)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L161)
- **Venue**: `await bot.sendVenue(chatId, lat, lon, title, address)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L170)
- **Contact**: `await bot.sendContact(chatId, phone, firstName)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L181)
- **Poll**: `await bot.sendPoll(chatId, question, ['A', 'B', 'C'])` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L190)
- **Dice**: `await bot.sendDice(chatId, { emoji: '🎲' })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L199)
- **Chat Action**: `await bot.sendChatAction(chatId, 'typing')` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L206)

### Message Management
- **Edit Text**: `await bot.editMessageText(text, { chat_id, message_id })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L231)
- **Edit Caption**: `await bot.editMessageCaption({ chat_id, message_id, caption })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L238)
- **Edit Markup**: `await bot.editMessageReplyMarkup({ chat_id, message_id, reply_markup })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L242)
- **Delete**: `await bot.deleteMessage(chatId, messageId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L246)
- **Forward**: `await bot.forwardMessage(toChatId, fromChatId, messageId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L213)
- **Copy**: `await bot.copyMessage(toChatId, fromChatId, messageId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L222)

### Chat Management
- **Get Chat**: `await bot.getChat(chatId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L268)
- **Get Admins**: `await bot.getChatAdministrators(chatId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L272)
- **Member Count**: `await bot.getChatMemberCount(chatId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L276)
- **Get Member**: `await bot.getChatMember(chatId, userId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L280)
- **Set Title**: `await bot.setChatTitle(chatId, title)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L287)
- **Set Description**: `await bot.setChatDescription(chatId, description)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L294)
- **Pin Message**: `await bot.pinChatMessage(chatId, messageId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L301)
- **Unpin Message**: `await bot.unpinChatMessage(chatId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L309)
- **Unpin All**: `await bot.unpinAllChatMessages(chatId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L316)
- **Leave Chat**: `await bot.leaveChat(chatId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L320)
- **Ban Member**: `await bot.banChatMember(chatId, userId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L324)
- **Unban Member**: `await bot.unbanChatMember(chatId, userId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L332)
- **Restrict Member**: `await bot.restrictChatMember(chatId, userId, permissions)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L340)
- **Promote Member**: `await bot.promoteChatMember(chatId, userId, { can_manage_chat: true })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L349)

### File Handling
- **Get File**: `const file = await bot.getFile(fileId)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L357)
- **Download File**: `await bot.downloadFile(fileId, './path/to/save.ext')` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L361)

### Queries
- **Answer Callback**: `await bot.answerCallbackQuery(callbackQueryId, { text: 'Done!' })` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L253)
- **Answer Inline**: `await bot.answerInlineQuery(inlineQueryId, results)` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L260)

### Webhook & Polling
- **Start Polling**: `await bot.startPolling()` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L413)
- **Stop Polling**: `await bot.stopPolling()` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L453)
- **Set Webhook**: `await bot.setWebhook('https://your-domain.com/webhook')` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L824)
- **Delete Webhook**: `await bot.deleteWebhook()` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L820)
- **Webhook Info**: `await bot.getWebhookInfo()` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L831)

## Command Handling

```javascript
bot.command('start', async (ctx) => {
  await ctx.reply('Hello!')
})

// Multiple aliases
bot.command(['help', 'info'], async (ctx) => {
  await ctx.reply('Help text')
})
```

## Event Handling

```javascript
// All updates
bot.on('update', (update) => {})

// Messages
bot.on('message', (message, ctx) => {})
bot.on('text', (message, ctx) => {})
bot.on('photo', (message, ctx) => {})
bot.on('document', (message, ctx) => {})
bot.on('video', (message, ctx) => {})
bot.on('audio', (message, ctx) => {})
bot.on('voice', (message, ctx) => {})
bot.on('sticker', (message, ctx) => {})
bot.on('location', (message, ctx) => {})
bot.on('contact', (message, ctx) => {})

// Edits
bot.on('edited_message', (message, ctx) => {})

// Channels
bot.on('channel_post', (message, ctx) => {})
bot.on('edited_channel_post', (message, ctx) => {})

// Queries
bot.on('callback_query', (query, ctx) => {})
bot.on('inline_query', (query, ctx) => {})
bot.on('chosen_inline_result', (result, ctx) => {})

// Polls
bot.on('poll', (poll, ctx) => {})
bot.on('poll_answer', (answer, ctx) => {})

// Chat members
bot.on('my_chat_member', (member, ctx) => {})
bot.on('chat_member', (member, ctx) => {})

// System events
bot.on('polling_start', () => {})
bot.on('polling_stop', () => {})
bot.on('polling_error', (error) => {})
bot.on('webhook_start', (port) => {})
bot.on('webhook_stop', () => {})
bot.on('webhook_error', (error) => {})
bot.on('error', (error) => {})
```

## Middleware

```javascript
bot.use(async (ctx, next) => {
  console.log('Before')
  await next()
  console.log('After')
})

// Auth middleware
bot.use(async (ctx, next) => {
  if (authorizedUsers.includes(ctx.from?.id)) {
    await next()
  } else {
    await ctx.reply('Not authorized')
  }
})
```

## Context Object

- **Context Creation**: `bot._createContext` [Implementation](https://github.com/kazedevid/teh/blob/main/index.js#L605)

```javascript
{
  update,              // Full update object
  bot,                 // Bot instance
  message,             // Message object
  callbackQuery,       // Callback query
  inlineQuery,         // Inline query
  chat,                // Chat object
  from,                // User object
  chatId,              // Chat ID

  // Helper methods
  send: async (content, options) => {}, // Unified sender (Baileys style)
  reply: async (text, options) => {},   // Automatic reply-to-message
  replyWithPhoto: async (photo, options) => {},
  editMessageText: async (text, options) => {},
  answerCallbackQuery: async (options) => {},
  deleteMessage: async () => {}
}
```

## Inline Keyboards

```javascript
const keyboard = TelegramBot.InlineKeyboard()
  .text('Button 1', 'callback_1')
  .text('Button 2', 'callback_2')
  .row()
  .url('Website', 'https://example.com')
  .row()
  .switchInline('Search', 'query')
  .build()

await bot.sendMessage(chatId, 'Choose:', { reply_markup: keyboard })
```

### Inline Keyboard Methods
- `.text(text, callbackData)` - Regular button
- `.url(text, url)` - URL button
- `.login(text, loginUrl)` - Login button
- `.switchInline(text, query)` - Switch to inline mode
- `.switchInlineCurrent(text, query)` - Switch to inline in current chat
- `.game(text)` - Game button
- `.pay(text)` - Payment button
- `.row()` - Start new row
- `.build()` - Build keyboard

## Reply Keyboards

```javascript
const keyboard = TelegramBot.ReplyKeyboard()
  .text('Option 1')
  .text('Option 2')
  .row()
  .requestContact('Share Contact')
  .row()
  .requestLocation('Share Location')
  .resize()
  .oneTime()
  .build()

await bot.sendMessage(chatId, 'Choose:', { reply_markup: keyboard })
```

### Reply Keyboard Methods
- `.text(text)` - Regular button
- `.requestContact(text)` - Request contact
- `.requestLocation(text)` - Request location
- `.requestPoll(text, type)` - Request poll
- `.row()` - Start new row
- `.resize(bool)` - Resize keyboard
- `.oneTime(bool)` - One-time keyboard
- `.selective(bool)` - Selective keyboard
- `.placeholder(text)` - Input placeholder
- `.build()` - Build keyboard

## Remove Keyboard

```javascript
await bot.sendMessage(chatId, 'Removed', {
  reply_markup: TelegramBot.RemoveKeyboard()
})
```

## Force Reply

```javascript
await bot.sendMessage(chatId, 'Reply to this:', {
  reply_markup: TelegramBot.ForceReply()
})
```

## Formatting Options

### Parse Modes
```javascript
{ parse_mode: 'Markdown' }
{ parse_mode: 'MarkdownV2' }
{ parse_mode: 'HTML' }
```

### HTML Formatting
```html
<b>bold</b>
<i>italic</i>
<u>underline</u>
<s>strikethrough</s>
<code>code</code>
<pre>preformatted</pre>
<a href="url">link</a>
```

### Markdown Formatting
```
*bold*
_italic_
`code`
```preformatted```
[link](url)
```

## Common Options

```javascript
{
  parse_mode: 'HTML',
  disable_web_page_preview: true,
  disable_notification: true,
  protect_content: true,
  reply_to_message_id: messageId,
  allow_sending_without_reply: true,
  reply_markup: keyboard
}
```

## Chat Actions

```javascript
await bot.sendChatAction(chatId, action)
```

Available actions:
- `typing`
- `upload_photo`
- `record_video`
- `upload_video`
- `record_voice`
- `upload_voice`
- `upload_document`
- `choose_sticker`
- `find_location`
- `record_video_note`
- `upload_video_note`

## Error Handling

```javascript
bot.on('error', (error) => {
  console.error('Bot error:', error)
})

try {
  await bot.sendMessage(chatId, 'Hello')
} catch (error) {
  if (error.code === 403) {
    console.log('Bot blocked by user')
  } else if (error.code === 429) {
    console.log('Rate limited')
  }
}
```

## File Types

### File ID
```javascript
await bot.sendPhoto(chatId, 'AgACAgIAAxkBAAI...')
```

### URL
```javascript
await bot.sendPhoto(chatId, 'https://example.com/image.jpg')
```

### Local Path
```javascript
await bot.sendPhoto(chatId, '/path/to/image.jpg')
```

### Buffer
```javascript
await bot.sendPhoto(chatId, buffer)
```

## Rate Limiting

The bot automatically handles rate limits with smart retry logic. No manual intervention needed.

## Graceful Shutdown

```javascript
process.on('SIGINT', () => {
  bot.stopPolling()
  process.exit(0)
})
```

## TypeScript Support

```typescript
import TelegramBot, { Context, Message } from 'teh-bot'

const bot = new TelegramBot(token, { polling: true })

bot.on('text', (message: Message, ctx: Context) => {
  ctx.reply('Hello!')
})
```

## Performance Tips

1. Use webhooks in production (more efficient than polling)
2. Batch operations when possible
3. Use middleware for common tasks
4. Enable connection pooling (automatic)
5. Set appropriate timeouts

## Best Practices

1. Always handle errors
2. Validate user input
3. Use environment variables for tokens
4. Implement graceful shutdown
5. Use TypeScript for better type safety
6. Log errors and important events
7. Use middleware for authentication
8. Keep bot logic modular
9. Test with real Telegram accounts
10. Monitor rate limits

## Example: Complete Bot

```javascript
const TelegramBot = require('teh-bot')
const bot = new TelegramBot(process.env.BOT_TOKEN, { polling: true })

// Middleware
bot.use(async (ctx, next) => {
  console.log(`[${ctx.from?.username}] ${ctx.message?.text}`)
  await next()
})

// Commands
bot.command('start', async (ctx) => {
  const keyboard = TelegramBot.InlineKeyboard()
    .text('Help', 'help')
    .text('About', 'about')
    .build()

  await ctx.reply('Welcome!', { reply_markup: keyboard })
})

// Events
bot.on('text', async (message, ctx) => {
  await ctx.reply(`You said: ${message.text}`)
})

bot.on('callback_query', async (query, ctx) => {
  await ctx.answerCallbackQuery({ text: 'Received!' })
})

// Error handling
bot.on('error', (error) => {
  console.error('Error:', error)
})

// Graceful shutdown
process.on('SIGINT', () => {
  bot.stopPolling()
  process.exit(0)
})
```

## Resources

- [Telegram Bot API Documentation](https://core.telegram.org/bots/api)
- [GitHub Repository](https://github.com/kazedevid/teh)
- [npm Package](https://www.npmjs.com/package/teh-bot)

---