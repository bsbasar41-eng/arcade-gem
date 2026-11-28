# Temple Run 3D — TBC Rewarded Revive Bridge

## Current state
The game currently refuses to grant revive from a simulated timer. TBC verification must happen server-side / through the configured bot command before a revive is granted.

## Bot commands currently configured
`/revive_ad`:
```javascript
libs.tbcads.reward_ad({
  text: "Watch an ad to revive in Temple Run 3D and keep your run going!",
  buttons: [{ text: "Watch Ad & Revive", callback_data: "watch_revive_ad" }],
  then: "/revive_claim"
});
``

`/revive_claim`:
```javascript
if (!libs.tbcads.claim()) {
  raise ReturnCommand;
}
Bot.sendMessage("Ad verified! Your revive reward has been unlocked.");
```

## Required bridge behavior
The configured TBC ad commands are bot-side commands, not callable directly from a browser game. The bot must provide a trusted signal to the game after successful claim. Never trust a browser-only flag, countdown, or client-sent success message.

### Suggested flow
1. The player reaches Game Over in the web game.
2. Game opens a Telegram bot interaction / sends a revive request using Telegram WebApp supported messaging (only when running inside Telegram).
3. Bot runs the TBC reward-ad command and its claim verification.
4. Bot/backend confirms successful claim with a one-time, server-issued reward token tied to that player and game session.
5. Game consumes the token from a trusted backend endpoint and then performs the revive.
6. Token expires and cannot be reused.

## Telegram WebApp request scaffold (not proof of ad verification)
If the game is running inside Telegram WebApp, this can send a request event to its bot:
```javascript
const tg = window.Telegram?.WebApp;
if (tg) {
  tg.ready();
  tg.sendData(JSON.stringify({ action: "request_revive_ad" }));
}
```
This only sends a request payload to the bot; it does NOT run TBC commands or verify an ad by itself. Bot handler/backend support is still required.

## Required backend details before a live integration
- Bot platform's callback/event handling for `watch_revive_ad`
- A trusted endpoint or bot-to-game notification/polling method
- Secure one-time reward token/session mechanism
- A server endpoint that validates and consumes that token

Do not grant revive until all verification steps are implemented.
