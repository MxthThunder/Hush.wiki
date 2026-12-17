# Replying

You can answer a chat without leaving what you're doing.

## How to reply

1. Hover a card from a chat app and press **Reply**.
2. A reply box opens inside the card. Type your message.
3. Press **Enter** (or click **Send**).

The card shows **Sent ✓** and closes. It usually takes about half a second.

| Key | Does |
|---|---|
| Enter | Send |
| Esc | Cancel |
| Ctrl+V | Paste |
| Ctrl+Backspace | Delete the last word |
| Backspace | Delete a character |

If you click away while the box is empty, the card goes back to normal. While you're typing, the card won't time out.

## Which apps

Reply shows up for chat and mail apps whose Windows notifications have their own reply box, such as WhatsApp, Telegram, Discord, Phone Link (SMS), Teams, Slack, Signal, Messenger, Instagram, Skype and Outlook / Mail.

The app itself has to offer a reply box in its Windows notification. If Notification Center doesn't let you reply to that app, Hush can't either.

## How it works

Windows only lets its own panels use an app's reply box. So when you press Enter, Hush:

1. Opens Notification Center **off-screen**, so you never see it.
2. Finds that notification. It matches by the sender's name first, because apps like WhatsApp keep one entry per chat and swap in the newest message.
3. Opens a collapsed group if needed ("+12 notifications").
4. Puts your text in the reply box and presses its Send button.
5. Gives focus back to the window you were in.

This uses Windows' accessibility interface, the same one screen readers use. Hush only ever presses the "+N notifications", "Expand" and "Send" buttons.

## If it can't send

Notification Center opens normally, with your text **already typed into the reply box**. Check it and press Enter there. Nothing you typed is lost.

Common reasons:
- The notification was cleared from Notification Center before you replied.
- The app updated or removed that notification.
- A future Windows update changed how Notification Center is laid out. See [Troubleshooting](Troubleshooting#reply-doesnt-send).
