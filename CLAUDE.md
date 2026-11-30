# Hidden Gibbon MTG website: notes for Claude

Weston (the owner) is not an experienced programmer. Explain things in plain language and give click-by-click steps.
Work on a branch and open a pull request; Weston merges it. Nothing goes live until he merges.

## Where things live
- **Main website** (this repo, root `index.html`): GitHub Pages at https://thehiddengibbonmtg.github.io/Hidden-Gibbon-MTG-Website/
- **Hidden Gibbon Command web app** (`app/` folder only): Cloudflare Worker `hiddengibbon`, served at **https://hiddengibbon.com**
  (also https://hiddengibbon.hiddengibbonmtg.workers.dev). `wrangler.jsonc` tells Cloudflare to serve just `app/`.
  Cloudflare redeploys automatically when `main` changes.
- **Windows / Android downloads**: GitHub Releases in `TheHiddenGibbonMTG/Hidden-Gibbon-MTG-Apps`, tag `command-vX.Y.Z`.
  GitHub turns underscores in uploaded file names into dots (`6_17_0` → `6.17.0`). Check the real asset names before linking.
  Claude can't create releases from its session. Weston publishes them; give him a prefilled `releases/new?tag=…&title=…&body=…` link.
- **Commander Spellbook relay**: Cloudflare Worker `hidden-gibbon-spellbook` at
  https://hidden-gibbon-spellbook.hiddengibbonmtg.workers.dev. It forwards `/find-my-combos` and `/estimate-bracket` with CORS.
- Automations: `.github/workflows/` refresh `showcase-data.json` (YouTube) and `historical-cards/` + `historical-cards.json`
  (from Google Drive) every 6 hours. Don't break those file formats.

## When Weston sends a NEW Command HTML file
His source copy may not include the web-only changes below. Copy his file to `app/index.html`, then re-apply ALL of these:

1. **Commander Spellbook relay** (otherwise combo checks fail in browsers with "Failed to fetch"):
   rename his `async function sbPost(cmdN,main){` to `async function sbPostDirect(cmdN,main){` and put this right before it:
   ```js
   const HG_SB_RELAY='https://hidden-gibbon-spellbook.hiddengibbonmtg.workers.dev';
   async function sbPost(cmdN,main){
     if(HG_SB_RELAY&&!sbNative()){
       try{const r=await sbFetchOne(HG_SB_RELAY.replace(/\/$/,'')+'/find-my-combos',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({commanders:cmdN.map(n=>({card:n,quantity:1})),main})});
         if(r.ok||r.status<500)return r}
       catch(e){if(e&&e.name==='AbortError')throw e}
     }
     return sbPostDirect(cmdN,main)}
   ```
   If his file already calls the relay (search for `hidden-gibbon-spellbook`; since 6.17.1 his own copy has `const SB_RELAY=…`
   and tries Commander Spellbook directly, then the relay), skip this. Still test it (see step 6).
   If `sbPost`/`sbFetchOne`/`sbNative` were renamed, find the Commander Spellbook POST and route browser requests through the relay the same way.
2. **Install-to-home-screen tags**: right after `<title>…</title>` add the manifest link, theme-color, apple-touch-icon
   (`icon-192.png`) and apple-mobile-web-app meta tags; before `</body>` add the service worker registration
   (only on `https:`). See the current `app/index.html` for the exact lines.
3. **Version**: set `HG_VERSION` to the new version, make sure the top-bar chip uses `'v'+HG_VERSION` (not a hard-coded number),
   and bump the cache name in `app/sw.js` (`hg-command-vX.Y.Z`) so people get the update.
4. **Privacy wording**: the privacy list should say that, in a web browser, card names pass through the Hidden Gibbon relay on
   Cloudflare, which forwards them and keeps nothing.
5. Then update the homepage (`index.html`): version text, the two download links (new release tag and real asset names),
   and file sizes.
6. Test locally (serve the folder, load `/app/`, check there are no page errors, and check that `HG_VERSION` and the top-bar chip match;
   block `backend.commanderspellbook.com` and mock the relay in Playwright, then call `sbPost` and confirm it reaches the relay),
   open a pull request, and give Weston the merge link. After he merges, check that https://hiddengibbon.com shows the new version.
