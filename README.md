# CS TEMA Skinai 3D

**Every CS2 skin in 3D, right in your browser: [skins.cstema.lt](https://skins.cstema.lt)**

Free, nothing to download, no Steam login.

## What you can do

- **Look at any skin up close.** Every gun, knife and pair of gloves, plus agents, stickers, charms, pins and patches. Turn it, zoom in, look at the other side.
- **Real float and pattern.** Set the float and the pattern seed (1-1000) and the wear and pattern change the way they do in game.
- **Paste an inspect link.** The float, pattern, stickers and charm come with it.
- **Stickers and charms on the gun**, where they sit on that weapon.
- **Agents** with their patches, and the gloves and weapon you give them.
- **The inspect animation**, and first person view on knives.
- **Share it.** A short link to exactly what you are looking at, or an image card to post.

## Put it on your own site

The 3D view is a free embed: one `iframe`, and the URL says what to show.

```html
<iframe
  src="https://skins.cstema.lt/embed/?def=7&paint=282&float=0.05&bg=transparent"
  width="960" height="540" style="border:0" allow="fullscreen"></iframe>
```

You can change the float, pattern, view and more with `postMessage`, without reloading. Every option and message is listed on the API page, which also has a live playground: **[skins.cstema.lt/api](https://skins.cstema.lt/api)**.

Any site can use it for free. A small CS TEMA SKINAI 3D mark sits in the corner of the view and on pictures taken through the API.

## Who made it

[CS TEMA](https://cstema.lt) runs Lithuanian CS2 community servers. Come say hi on [Discord](https://discord.gg/MRvcJgZWuN).

This repository is the project's public page and holds no source code.

---

**LT:** Visi CS2 skinai 3D tiesiog naršyklėje: ginklai, peiliai, pirštinės, agentai, lipdukai ir pakabukai su tikru float ir raštu. Nemokamai, be atsisiuntimų: [skins.cstema.lt](https://skins.cstema.lt).
