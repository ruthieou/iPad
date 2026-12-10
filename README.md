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

- **Shopping (built around SHEIN)**: every catalogue piece has a SHEIN button that opens SHEIN search results for that exact piece. In closet-only mode, missing pieces get a "Gap: find it" link. The search uses:
  - your colour, for example *camel*, *light wash* or *dark wash*
  - your section (*women* or *men*)
  - *plus size* if your usual size is 0XL or above
  - *petite* or *tall* for bottoms and dresses, based on your height

  You set the country and your usual size in Profile. You can also paste a product link when you add a closet item, and "Copy list" includes the shop links.

Your data stays in the browser's local storage on your device.

## How outfits are chosen

There is no AI service behind it. The app scores pieces with simple rules:

1. **Pieces**: every catalogue piece has style tags, a formality level from 1 to 5, the weather it suits, and fit tags such as `aline`, `wideleg`, `waist` or `vneck`.
2. **Scoring**: a piece scores higher when its style matches yours and its formality matches the occasion. Fit tags add or subtract points depending on body shape (`FIT` table), height and fit preference.
3. **Building a look**: the app picks a dress, or a top and a bottom. It adds a layer depending on the weather, then shoes, a bag and sometimes an accessory. A little randomness keeps "New looks" fresh.
4. **Colour**: each look has a plan of 2–3 neutrals plus one accent colour that suits your undertone. Your loved colours are favoured and avoided colours are skipped.

## Stores

Store support is a small adapter in `index.html` (`STORES`), so other retailers can be added later. Each store entry has:

| Field | Purpose |
| --- | --- |
| `name` | Shown on buttons and in Profile |
| `regions` | Country label and site address, e.g. `us: ['United States','https://us.shein.com']` |
| `plus(size)` | Whether a size counts as plus, which adds "plus size" to searches |
| `url(query, region)` | Builds the search link; SHEIN uses `/pdsearch/<query>/` |
| `ref` | Optional affiliate or tracking query string added to every link |

To add a store, add another entry. It then shows up in the Profile store picker.

Notes on SHEIN:
- SHEIN has no public product API, so the app links to search results instead of showing live products and prices.
- The search format was checked on `us.shein.com`. The Canada, UK, Australia and "Other country" addresses follow the same pattern but haven't been verified.
- To earn commission, join SHEIN's affiliate programme and put your tracking parameter in `ref`.

Ensemble is independent and not affiliated with SHEIN.

## Running it

- **On this machine**: open `index.html` in any browser.
- **On an iPad**: host the folder, for example with GitHub Pages (Settings → Pages → deploy from this branch). Open the link in Safari, then tap Share → **Add to Home Screen**. It opens full-screen like an app.

## Ideas for next steps

- Photo upload for closet items, with background removal
- AI styling (for example the Claude API) for written styling advice and trend-aware looks
- Live SHEIN product results and prices through an approved affiliate feed or data provider, via a small backend
- Trend styles from SHEIN's range (e.g. Y2K, coquette) as extra style options
- A weekly outfit planner and a weather API
- A native SwiftUI iPad app built on the same rules engine
