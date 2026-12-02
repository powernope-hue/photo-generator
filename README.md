# Gold Bracelet Price

A small phone app that works out a fair price for a gold bracelet. It loads the live world gold price (gold-api.com, with goldprice.org as backup) when it opens and shows every step of the calculation:

**gold value** (24K rate × purity × weight) **+ craftsmanship % + shop profit % + 5% UAE VAT**

It supports 10K, 14K, 18K, 20K, 21K, 22K and 24K, compares the shop's asking price with your fair maximum, and works offline once installed.

## Install on your phone
Host this folder on any static host (for example GitHub Pages or Netlify Drop), open the link on your phone, then:
- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** ⋮ menu → Install app / Add to Home screen

## Edit
Change `src/app.html`, then run `./build.sh` to regenerate `index.html`.
