Group Chat Wrapped (installable web app)

1. Put this whole folder online over HTTPS. Easiest free options:
   - Netlify Drop (app.netlify.com/drop): drag the folder in. You get a link in seconds.
   - GitHub Pages or Cloudflare Pages.
2. Open the site link on your phone.
   - Android Chrome: menu > Install app (or Add to Home screen).
   - iPhone Safari: Share > Add to Home Screen.
3. Share the same link with friends. Everyone exports their own chat and opens it in the app.
   - Android bonus: after installing, WhatsApp > Export chat > pick "Wrapped" from the share list.
   - iPhone: the exported .zip can be picked directly, no unzipping.

Chats are read on the device only. Nothing is uploaded.

When you edit index.html, change CACHE in sw.js (wrapped-v3, v4...) so installed copies update.
