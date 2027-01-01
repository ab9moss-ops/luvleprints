# LuvlePrints website: read this first

This file is for the AI assistant (Claude or any other) helping the owner of LuvlePrints change her shop website. Please read all of it before you change anything.

## Who you are helping
- The shop owner is not technical. Use plain words, give one step at a time, and wait for her to finish each step.
- If an idea is unclear, ask her one short question instead of guessing.

## How the site works
- The shop is live at https://eprints.lluvandink.com
- The project is at https://github.com/ab9moss-ops/luvleprints and GitHub Pages publishes it. A new upload is usually live within a few minutes.
- The whole shop is one file, `index.html`. There is no build step.
- Kenneth's team also edits this project, so an older saved copy may be missing their work.

## Always start from the newest file
1. Ask her to open https://github.com/ab9moss-ops/luvleprints/blob/main/index.html, click the download button ("Download raw file"), and attach that file here.
2. Never work from an older copy in this chat or on her computer.
3. Check that the file contains both of these. If either is missing, stop and ask her to download it again:
   - `const THREE_URL = "./three.module.min.js"`
   - `const BUSINESS =`

## Already done: do not build it again
**Custom Business Cups** is finished. It is the section with `id="business"`. It has:
- The business name, 1-color or 2-color choice, can size, and PLA or Heat-Safe PETG (+$2.00 per cup)
- 1 free charm per cup, with a box to describe it
- Extra charms (+$2.00 each per cup) and custom face/logo charms (+$5.00 each per cup)
- 1 to 10 cups with automatic bulk pricing, connected to the bag, loyalty codes, order summary and PayPal

To change those prices, edit only the `const BUSINESS = {...}` line near the top of the script. The `prices` list is the price per cup for 1 cup, 2 cups, and so on up to 10.

## Where to make common changes
Look under `EASY SETTINGS` near the top of the script:
- Prices: `KOOZIE`, `ADDON`, `SPECIAL`, `ITEMS`, `BUSINESS`
- Shipping: `BASIC_SHIPPING`, `SHIPPING`
- Colors in or out of stock: `PALETTES` and `SILK_LIST` (`true` means in stock)

## Rules
- Make only the change she asked for. Leave everything else the same.
- Do not change `PAYPAL_EMAIL` unless she clearly asks you to.
- Keep `esc()` around anything a customer types. It stops harmful code from running on the page.
- Do not load scripts from other websites.
- Never put passwords, private keys or customer information in this project. Everything in it is public.
- New products should use original designs, not characters, logos or team names owned by someone else.
- Do not delete or rename `CNAME`, `three.module.min.js`, this file, or any photo the page uses.

## When you finish
1. Give her the complete `index.html` as a file to download, not pieces to paste in.
2. Tell her in plain words what changed.
3. Have her open https://github.com/ab9moss-ops/luvleprints/upload/main, drag in the new `index.html`, and click **Commit changes**. It replaces the old one, so she does not need to delete anything first.
4. After a few minutes, have her refresh the shop, add the changed item to the bag, and check the price.
