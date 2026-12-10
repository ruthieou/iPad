# Ensemble — personal outfit stylist

Ensemble is a web app that builds outfits for you. Enter your style and your measurements, pick an occasion and the weather, and it puts together complete looks. Each look is drawn as a flat-lay, with a note on why it works for you.

It is a single file (`index.html`) with no build step and no server, and it is designed to run well on an iPad.

## Features

- **Profile**: which section you shop from (womenswear, menswear or both), height (cm or inches), body shape, skin undertone, up to three style types, fit preference, and colours you love or avoid. It also shows a style card with your colours and notes for your shape and height.
- **Looks**: 6 outfits for the occasion you pick (everyday, work, date night, weekend, event, travel) and the weather (hot, warm, mild, cold). Each look shows:
  - a flat-lay drawing and a match score
  - the list of pieces, with a button to swap any single piece
  - notes on why it works (shape, height, colour, occasion)
- **Closet**: add your own clothes with a type, a colour and style tags. Choose whether looks come from the catalogue, mix in your closet, or use your closet only. In closet-only mode, missing pieces are marked as **Gap**.
- **Saved**: save looks you like and copy them as a text list.

Your data stays in the browser's local storage on your device.

## How outfits are chosen

There is no AI service behind it. The app scores pieces with simple rules:

1. **Pieces**: every catalogue piece has style tags, a formality level from 1 to 5, the weather it suits, and fit tags such as `aline`, `wideleg`, `waist` or `vneck`.
2. **Scoring**: a piece scores higher when its style matches yours and its formality matches the occasion. Fit tags add or subtract points depending on body shape (`FIT` table), height and fit preference.
3. **Building a look**: the app picks a dress, or a top and a bottom. It adds a layer depending on the weather, then shoes, a bag and sometimes an accessory. A little randomness keeps "New looks" fresh.
4. **Colour**: each look has a plan of 2–3 neutrals plus one accent colour that suits your undertone. Your loved colours are favoured and avoided colours are skipped.

## Running it

- **On this machine**: open `index.html` in any browser.
- **On an iPad**: host the folder, for example with GitHub Pages (Settings → Pages → deploy from this branch). Open the link in Safari, then tap Share → **Add to Home Screen**. It opens full-screen like an app.

## Ideas for next steps

- Photo upload for closet items, with background removal
- AI styling (for example the Claude API) for written styling advice and trend-aware looks
- Product feeds or affiliate links for the "Gap" pieces
- A weekly outfit planner and a weather API
- A native SwiftUI iPad app built on the same rules engine
