# Dubai Gold Counter

A mobile-first fair-price and negotiation calculator for buying gold jewellery in Dubai.

Live app: https://powernope-hue.github.io/photo-generator/

- **Target price:** karat + board rate, net weight, jewellery type, making charge (% and AED/g kept in sync) → receipt with raw gold value, making charge, 5% VAT, out-the-door total and a negotiation zone bar.
- **Check a quote:** reverse-engineers the salesperson's out-the-door price (÷ 1.05 → − gold value = implied making charge), grades it against the fair range, and suggests an opening counter-offer and a walk-away ceiling.
- Tourist mode (estimated 85% VAT refund for purchases ≥ AED 250), stone-weight deduction, VAT exemption for 24K bullion, optional live world gold price.

Edit `src/app.html`, then run `./build.sh` to regenerate `index.html`. Pushing to the branch redeploys GitHub Pages.
