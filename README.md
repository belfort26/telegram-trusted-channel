# Trusted Channel badge for Telegram Web A

A free badge for channels that play fair with their readers. The blue check says "this is really them". This badge says "this channel follows the rules", and shows which rules were checked.

[![Watch the demo](preview.jpg)](trusted-channel-demo.mp4)

Concept by [@georgy_belfort](https://t.me/georgy_belfort). Not an official Telegram project.

Base: https://github.com/Ajaxy/telegram-tt, commit `ebbfd41d2f0836ab7667e011b20dcf4677ccf523` (13.0.7). License: GPL-3.0-or-later, same as the client.

## Files

- `trusted-channel.patch`: the feature.
- `offline-demo.patch`: optional sample data, so the feature can be tried without an account. Not for merging.
- `trusted-channel-demo.mp4`: recording of the patched client running on that sample data, placed in a phone frame.

## What the feature adds

- Badge next to the channel name wherever the client shows it with verification icons. It is hidden for channels marked as scam or fake.
- "Trusted Channel" row in the channel profile.
- A window that lists the passed checks and the date of the last check.
- "Report a Violation" with a confirmation, using the existing `reportPeer` action.

## What the server needs to provide

The patch is client-side. Telegram decides who gets the badge. The client expects two fields, which are not in the current API schema:

- `ApiChat.isTrusted`: a flag on the channel.
- `ApiChatFullInfo.trustedInfo`: `checkDate` and `passedChecks`.

`passedChecks` values: `channelAge`, `originalContent`, `noGambling`, `realSubscribers`, `sameOwner`.

Once the schema has them, they need to be mapped in `buildApiChatFromPreview` / `fetchFullChat`, next to `botVerification`.

## Try it

```
git clone https://github.com/belfort26/telegram-trusted-channel.git
git clone https://github.com/Ajaxy/telegram-tt.git
cd telegram-tt
git checkout ebbfd41d2f0836ab7667e011b20dcf4677ccf523
git apply ../telegram-trusted-channel/trusted-channel.patch ../telegram-trusted-channel/offline-demo.patch
npm install --ignore-scripts
TELEGRAM_API_ID=1 TELEGRAM_API_HASH=offline-demo VITE_DEMO=1 npm run dev
```

Open http://localhost:1234. The demo never connects to Telegram, so the API values are placeholders. All channels in it are invented.
