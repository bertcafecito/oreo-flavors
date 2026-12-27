# Contributing

Thanks for helping build the Oreo flavor checklist! 🍪

The original repository contains an unchecked catalog. Your fork is your personal tasting checklist.

## Suggest a flavor

Open a **New Oreo Flavor** issue with the product name, country or region, release year (if known), and a credible source.

## Add or correct a flavor via pull request

1. Fork the repository.
2. Create a clean branch based on the latest upstream `main`, not your personal tasting commits. Git users can run `git fetch upstream` and `git switch -c add-flavor upstream/main` after adding the original repository as the `upstream` remote. If you're not comfortable doing this, submit an issue instead.
3. Search [`flavors.md`](flavors.md) for duplicate names and alternate spellings.
4. Add the new entry to the best category using `- [ ] Flavor Name — Country/Region (if outside the U.S.) — Year (if known)`. Omit unknown details. Use an unchecked box; never submit personal checkmarks.
5. Add a supporting source link in the relevant section. Official product pages, announcements, retailer listings, or credible food reporting are welcome. A photo of packaging can also be included as evidence in your PR.
6. Open a pull request against upstream `main`. Explain the product, region, known release details and sources.

## Catalog guidelines

- Treat materially different flavors, fillings, wafers and selected formats as separate entries.
- Avoid counting packaging sizes, artwork-only editions or repeat releases of an identical recipe as distinct flavors.
- Distinguish genuinely different regional recipes when supported by evidence.
- Never infer current availability from an older product listing.
- Keep one flavor addition per PR when practical, and keep all personal tasting notes in your own fork.

Maintainers may correct names, formatting, duplicates or request evidence. Thank you for contributing!
