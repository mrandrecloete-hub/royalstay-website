# RoyalStay website

The public website of RoyalStay, published free on GitHub Pages:
https://mrandrecloete-hub.github.io/royalstay-website/

The app is at https://app.pesanamibia.com/royalstay/ and its code is in another repository (folder `royalstay/`).

* `index.html`, `css/site.css`, `js/site.js`: the page, with an example front desk, examples of Blaze, a price finder and answers to questions. Nothing is saved or sent.
* `terms.html`, `privacy.html`, `refunds.html`: the same words as the agreements in the app (`royalstay/docs/legal.json` and the privacy agreement in `royalstay/app.js`). When those change, change these.
* The prices stand in `js/site.js` (`PL`) and in `index.html` (the table and two answers). They must be the same as in the app (`PAY_PLANS`).
* The pictures show the real app with an invented lodge.

To publish a change, push to `main`. GitHub Pages updates in about two minutes.
