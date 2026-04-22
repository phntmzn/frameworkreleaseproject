Here’s a solid **Netlify project structure** for promoting a Swift framework with docs, examples, feature pages, and a contact/signup flow.

```text
swift-framework-site/
├── README.md
├── package.json
├── netlify.toml
├── public/
│   ├── favicon.ico
│   ├── og-image.png
│   └── robots.txt
├── src/
│   ├── index.html
│   ├── docs.html
│   ├── examples.html
│   ├── changelog.html
│   ├── pricing.html
│   ├── support.html
│   ├── assets/
│   │   ├── css/
│   │   │   ├── main.css
│   │   │   └── docs.css
│   │   ├── js/
│   │   │   ├── main.js
│   │   │   └── search.js
│   │   └── img/
│   │       ├── hero.png
│   │       ├── diagrams/
│   │       └── screenshots/
│   ├── partials/
│   │   ├── nav.html
│   │   ├── footer.html
│   │   ├── hero.html
│   │   ├── cta.html
│   │   └── code-sample.html
│   ├── data/
│   │   ├── features.json
│   │   ├── testimonials.json
│   │   ├── versions.json
│   │   └── faq.json
│   └── blog/
│       ├── index.html
│       └── posts/
│           ├── getting-started-with-your-framework.html
│           ├── performance-notes.html
│           └── migrating-from-kit-x.html
├── docs/
│   ├── getting-started.md
│   ├── installation.md
│   ├── api-overview.md
│   ├── tutorials/
│   │   ├── first-app.md
│   │   └── advanced-layouts.md
│   └── api/
│       ├── types.md
│       ├── protocols.md
│       └── extensions.md
├── examples/
│   ├── minimal-demo/
│   ├── macos-demo/
│   └── swiftui-demo/
├── netlify/
│   ├── functions/
│   │   ├── waitlist-submit.js
│   │   └── contact-form.js
│   └── edge-functions/
│       └── docs-redirect.ts
└── dist/
```

For **Netlify**, the important pieces are:

- `netlify.toml` for file-based configuration. Netlify uses it to define build settings and routing behavior.  [oai_citation:0‡Netlify Docs](https://docs.netlify.com/build/configure-builds/file-based-configuration/?utm_source=chatgpt.com)
- A **publish directory** such as `dist/`, set under `[build]`. Netlify expects you to define the build command and publish directory when needed.  [oai_citation:1‡Netlify Docs](https://docs.netlify.com/build/configure-builds/overview/?utm_source=chatgpt.com)
- Serverless functions in `netlify/functions/` and edge functions in `netlify/edge-functions/` are the standard layout.  [oai_citation:2‡Netlify Docs](https://docs.netlify.com/build/functions/optional-configuration/?utm_source=chatgpt.com)

Use this `netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[functions]
  directory = "netlify/functions"

[[edge_functions]]
  path = "/docs/*"
  function = "docs-redirect"

[[redirects]]
  from = "/github"
  to = "https://github.com/yourname/YourFramework"
  status = 302

[[redirects]]
  from = "/docs"
  to = "/docs.html"
  status = 200

[[redirects]]
  from = "/examples"
  to = "/examples.html"
  status = 200
```

A simple `package.json` if you want a lightweight static build:

```json
{
  "name": "swift-framework-site",
  "private": true,
  "scripts": {
    "build": "mkdir -p dist && cp -R public/* dist/ && cp -R src/assets dist/assets && cp src/*.html dist/"
  }
}
```

For a **Swift framework promo site**, I’d organize the pages like this:

- `index.html`: hero, tagline, install snippet, screenshots, CTA
- `docs.html`: getting started, install, API summary
- `examples.html`: sample apps, code previews, repo links
- `changelog.html`: version history
- `pricing.html`: only if commercial or dual-license
- `support.html`: contact, issues, sponsorship, consulting

Best content blocks for the homepage:

- one-sentence value prop
- “why this framework”
- install section with Swift Package Manager snippet
- API preview
- screenshots or diagrams
- examples gallery
- GitHub stars / release badges
- quick links to docs, examples, changelog
- email capture or contact form via Netlify Function

If your framework repo and site live together in one repo, Netlify supports building from a subdirectory or monorepo setup using `base` and related settings in build config.  [oai_citation:3‡Netlify Docs](https://docs.netlify.com/build/configure-builds/overview/?utm_source=chatgpt.com)

If you want, I can turn this into a **full starter repo tree with actual page files**, including copy for a Swift framework landing page.

Yes — add a **billing layer** to the site structure so Stripe lives beside your Netlify pages and functions.

Updated structure:

```text
swift-framework-site/
├── README.md
├── package.json
├── netlify.toml
├── .env.example
├── public/
│   ├── favicon.ico
│   ├── og-image.png
│   └── robots.txt
├── src/
│   ├── index.html
│   ├── docs.html
│   ├── examples.html
│   ├── changelog.html
│   ├── pricing.html
│   ├── checkout-success.html
│   ├── checkout-cancel.html
│   ├── support.html
│   ├── assets/
│   │   ├── css/
│   │   │   ├── main.css
│   │   │   ├── docs.css
│   │   │   └── pricing.css
│   │   ├── js/
│   │   │   ├── main.js
│   │   │   ├── pricing.js
│   │   │   └── checkout.js
│   │   └── img/
│   │       ├── hero.png
│   │       ├── diagrams/
│   │       └── screenshots/
│   ├── partials/
│   │   ├── nav.html
│   │   ├── footer.html
│   │   ├── hero.html
│   │   ├── cta.html
│   │   ├── pricing-cards.html
│   │   └── code-sample.html
│   ├── data/
│   │   ├── features.json
│   │   ├── testimonials.json
│   │   ├── versions.json
│   │   ├── faq.json
│   │   └── plans.json
│   └── blog/
│       ├── index.html
│       └── posts/
│           ├── getting-started-with-your-framework.html
│           ├── performance-notes.html
│           └── migrating-from-kit-x.html
├── docs/
│   ├── getting-started.md
│   ├── installation.md
│   ├── api-overview.md
│   ├── licensing.md
│   ├── tutorials/
│   │   ├── first-app.md
│   │   └── advanced-layouts.md
│   └── api/
│       ├── types.md
│       ├── protocols.md
│       └── extensions.md
├── examples/
│   ├── minimal-demo/
│   ├── macos-demo/
│   └── swiftui-demo/
├── netlify/
│   ├── functions/
│   │   ├── create-checkout-session.js
│   │   ├── create-customer-portal-session.js
│   │   ├── stripe-webhook.js
│   │   ├── contact-form.js
│   │   └── waitlist-submit.js
│   └── edge-functions/
│       └── docs-redirect.ts
└── dist/
```

Best places to add Stripe:

- `pricing.html` for plan cards and buy buttons
- `checkout-success.html` and `checkout-cancel.html` for post-checkout redirects
- `netlify/functions/create-checkout-session.js` to create Stripe Checkout Sessions
- `netlify/functions/stripe-webhook.js` to handle `checkout.session.completed` and related events
- `netlify/functions/create-customer-portal-session.js` if you want subscription self-service billing management

That shape matches Stripe’s current Checkout flow: your app creates a **Checkout Session**, sends the customer to Stripe Checkout, then listens for webhook events like `checkout.session.completed` to fulfill access.  [oai_citation:0‡Stripe Docs](https://docs.stripe.com/payments/checkout/how-checkout-works?payment-ui=embedded-form&utm_source=chatgpt.com)

A good `netlify.toml` with Stripe routes:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[functions]
  directory = "netlify/functions"

[[redirects]]
  from = "/buy"
  to = "/.netlify/functions/create-checkout-session"
  status = 200

[[redirects]]
  from = "/billing-portal"
  to = "/.netlify/functions/create-customer-portal-session"
  status = 200

[[redirects]]
  from = "/checkout/success"
  to = "/checkout-success.html"
  status = 200

[[redirects]]
  from = "/checkout/cancel"
  to = "/checkout-cancel.html"
  status = 200
```

Recommended `.env.example`:

```bash
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
STRIPE_PRICE_PRO=price_xxx
STRIPE_PRICE_LIFETIME=price_xxx
SITE_URL=https://your-site.netlify.app
```

Simple Stripe-aware pricing flow:

```text
pricing.html
  -> button click
  -> /.netlify/functions/create-checkout-session
  -> Stripe Checkout hosted page
  -> /checkout/success
  -> stripe-webhook.js grants access / sends license / updates customer record
```

That flow is the easiest one to maintain because Stripe Checkout is the low-code path Stripe recommends for collecting payments, and it supports one-time payments or subscriptions from Checkout Sessions.  [oai_citation:1‡Stripe Docs](https://docs.stripe.com/payments/checkout/how-checkout-works?payment-ui=embedded-form&utm_source=chatgpt.com)

For a **Swift framework**, I’d suggest these sales options:

- **Free tier**: docs + GitHub examples
- **Pro license**: paid one-time purchase
- **Team license**: subscription with updates/support
- **Consulting/support add-on**: separate Stripe price

Useful extra files you may want:

```text
src/
  licensing.html
  account.html
netlify/functions/
  verify-license.js
  download-gated-asset.js
  resend-license-email.js
```

If you want to sell access cleanly, pair Stripe with:

- `licensing.html` for terms and what buyers receive
- `verify-license.js` if downloads or premium docs are gated
- `download-gated-asset.js` for private ZIPs, demo apps, or premium framework builds

Tiny starter function names to include:

```text
create-checkout-session.js
create-customer-portal-session.js
stripe-webhook.js
```

And in `package.json`, you’d usually add Stripe’s server SDK:

```json
{
  "name": "swift-framework-site",
  "private": true,
  "scripts": {
    "build": "mkdir -p dist && cp -R public/* dist/ && cp -R src/assets dist/assets && cp src/*.html dist/"
  },
  "dependencies": {
    "stripe": "^latest"
  }
}
```

One important implementation detail: do **not** create access or fulfill purchases only on the success page redirect. Stripe recommends using webhooks for fulfillment after checkout completes.  [oai_citation:2‡Stripe Docs](https://docs.stripe.com/payments/checkout/how-checkout-works?payment-ui=embedded-form&utm_source=chatgpt.com)

Here’s the cleaner version of the site map with Stripe included:

```text
Home
Docs
Examples
Pricing
Licensing
Support
Checkout Success
Checkout Cancel
```

If you want, I can write the next step as a **full Netlify + Stripe starter tree** with:
- `pricing.html`
- `create-checkout-session.js`
- `stripe-webhook.js`
- `checkout-success.html`
- `netlify.toml`

```bash
#!/bin/bash

set -e

ROOT="swift-framework-site"

mkdir -p "$ROOT"/{
public,
src/assets/css,
src/assets/js,
src/assets/img/diagrams,
src/assets/img/screenshots,
src/partials,
src/data,
src/blog/posts,
docs/tutorials,
docs/api,
examples/minimal-demo,
examples/macos-demo,
examples/swiftui-demo,
netlify/functions,
netlify/edge-functions,
dist
}

touch "$ROOT"/README.md
touch "$ROOT"/package.json
touch "$ROOT"/netlify.toml
touch "$ROOT"/.env.example

touch "$ROOT"/public/favicon.ico
touch "$ROOT"/public/og-image.png
touch "$ROOT"/public/robots.txt

touch "$ROOT"/src/index.html
touch "$ROOT"/src/docs.html
touch "$ROOT"/src/examples.html
touch "$ROOT"/src/changelog.html
touch "$ROOT"/src/pricing.html
touch "$ROOT"/src/checkout-success.html
touch "$ROOT"/src/checkout-cancel.html
touch "$ROOT"/src/support.html

touch "$ROOT"/src/assets/css/main.css
touch "$ROOT"/src/assets/css/docs.css
touch "$ROOT"/src/assets/css/pricing.css

touch "$ROOT"/src/assets/js/main.js
touch "$ROOT"/src/assets/js/pricing.js
touch "$ROOT"/src/assets/js/checkout.js

touch "$ROOT"/src/assets/img/hero.png

touch "$ROOT"/src/partials/nav.html
touch "$ROOT"/src/partials/footer.html
touch "$ROOT"/src/partials/hero.html
touch "$ROOT"/src/partials/cta.html
touch "$ROOT"/src/partials/pricing-cards.html
touch "$ROOT"/src/partials/code-sample.html

touch "$ROOT"/src/data/features.json
touch "$ROOT"/src/data/testimonials.json
touch "$ROOT"/src/data/versions.json
touch "$ROOT"/src/data/faq.json
touch "$ROOT"/src/data/plans.json

touch "$ROOT"/src/blog/index.html
touch "$ROOT"/src/blog/posts/getting-started-with-your-framework.html
touch "$ROOT"/src/blog/posts/performance-notes.html
touch "$ROOT"/src/blog/posts/migrating-from-kit-x.html

touch "$ROOT"/docs/getting-started.md
touch "$ROOT"/docs/installation.md
touch "$ROOT"/docs/api-overview.md
touch "$ROOT"/docs/licensing.md
touch "$ROOT"/docs/tutorials/first-app.md
touch "$ROOT"/docs/tutorials/advanced-layouts.md
touch "$ROOT"/docs/api/types.md
touch "$ROOT"/docs/api/protocols.md
touch "$ROOT"/docs/api/extensions.md

touch "$ROOT"/netlify/functions/create-checkout-session.js
touch "$ROOT"/netlify/functions/create-customer-portal-session.js
touch "$ROOT"/netlify/functions/stripe-webhook.js
touch "$ROOT"/netlify/functions/contact-form.js
touch "$ROOT"/netlify/functions/waitlist-submit.js

touch "$ROOT"/netlify/edge-functions/docs-redirect.ts

echo "Created $ROOT structure."
```

Save as `make_swift_framework_site.sh`, then run:

```bash
chmod +x make_swift_framework_site.sh
./make_swift_framework_site.sh
```

Here’s a version that also adds starter content to the main config files:

```bash
#!/bin/bash

set -e

ROOT="swift-framework-site"

mkdir -p "$ROOT"/{
public,
src/assets/css,
src/assets/js,
src/assets/img/diagrams,
src/assets/img/screenshots,
src/partials,
src/data,
src/blog/posts,
docs/tutorials,
docs/api,
examples/minimal-demo,
examples/macos-demo,
examples/swiftui-demo,
netlify/functions,
netlify/edge-functions,
dist
}

touch "$ROOT"/public/favicon.ico
touch "$ROOT"/public/og-image.png
touch "$ROOT"/src/assets/img/hero.png

cat > "$ROOT/README.md" <<'EOF'
# Swift Framework Site

Marketing and docs site for a Swift framework, deployed on Netlify with Stripe payments.
EOF

cat > "$ROOT/package.json" <<'EOF'
{
  "name": "swift-framework-site",
  "private": true,
  "scripts": {
    "build": "mkdir -p dist && cp -R public/* dist/ && cp -R src/assets dist/assets && cp src/*.html dist/"
  },
  "dependencies": {
    "stripe": "^18.0.0"
  }
}
EOF

cat > "$ROOT/netlify.toml" <<'EOF'
[build]
  command = "npm run build"
  publish = "dist"

[functions]
  directory = "netlify/functions"

[[redirects]]
  from = "/buy"
  to = "/.netlify/functions/create-checkout-session"
  status = 200

[[redirects]]
  from = "/billing-portal"
  to = "/.netlify/functions/create-customer-portal-session"
  status = 200

[[redirects]]
  from = "/checkout/success"
  to = "/checkout-success.html"
  status = 200

[[redirects]]
  from = "/checkout/cancel"
  to = "/checkout-cancel.html"
  status = 200
EOF

cat > "$ROOT/.env.example" <<'EOF'
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
STRIPE_PRICE_PRO=price_xxx
STRIPE_PRICE_LIFETIME=price_xxx
SITE_URL=https://your-site.netlify.app
EOF

cat > "$ROOT/public/robots.txt" <<'EOF'
User-agent: *
Allow: /
EOF

for f in \
  src/index.html \
  src/docs.html \
  src/examples.html \
  src/changelog.html \
  src/pricing.html \
  src/checkout-success.html \
  src/checkout-cancel.html \
  src/support.html \
  src/partials/nav.html \
  src/partials/footer.html \
  src/partials/hero.html \
  src/partials/cta.html \
  src/partials/pricing-cards.html \
  src/partials/code-sample.html \
  src/assets/css/main.css \
  src/assets/css/docs.css \
  src/assets/css/pricing.css \
  src/assets/js/main.js \
  src/assets/js/pricing.js \
  src/assets/js/checkout.js \
  src/data/features.json \
  src/data/testimonials.json \
  src/data/versions.json \
  src/data/faq.json \
  src/data/plans.json \
  src/blog/index.html \
  src/blog/posts/getting-started-with-your-framework.html \
  src/blog/posts/performance-notes.html \
  src/blog/posts/migrating-from-kit-x.html \
  docs/getting-started.md \
  docs/installation.md \
  docs/api-overview.md \
  docs/licensing.md \
  docs/tutorials/first-app.md \
  docs/tutorials/advanced-layouts.md \
  docs/api/types.md \
  docs/api/protocols.md \
  docs/api/extensions.md \
  netlify/functions/create-checkout-session.js \
  netlify/functions/create-customer-portal-session.js \
  netlify/functions/stripe-webhook.js \
  netlify/functions/contact-form.js \
  netlify/functions/waitlist-submit.js \
  netlify/edge-functions/docs-redirect.ts
do
  touch "$ROOT/$f"
done

echo "Created $ROOT structure with starter config files."
```

If you want, I can also give you a second script that fills the HTML, Stripe functions, and CSS with starter boilerplate.

