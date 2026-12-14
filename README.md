# researchackathon group chat

One public room for the researchackathon. No accounts, no passwords: pick a name and post.

- Static page (this repo) served by GitHub Pages.
- Messages go through a public MQTT broker over WebSockets (`broker.emqx.io`), one retained
  message per chat message, so history reloads for anyone who opens the link.
- The host can delete a message with the moderator passphrase (Alt+Shift+M).

Nothing here is private: anyone with the link can read and post.
