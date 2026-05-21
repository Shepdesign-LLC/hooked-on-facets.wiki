# hooked on facets

> **Filtering, finally fun.**

The modern facet-filter plugin for WordPress and WooCommerce.

![Release](https://img.shields.io/badge/release-v0.5.0--alpha-violet) ![Status](https://img.shields.io/badge/status-pre--alpha-orange) ![PHP](https://img.shields.io/badge/PHP-8.2%2B-blue) ![WordPress](https://img.shields.io/badge/WordPress-6.4%2B-21759b)

---

> [!NOTE]
> ## 🔑 v0.5.0-alpha — licensing scaffold
>
> The plumbing for selling this plugin via **Easy Digital Downloads Software Licensing** landed. Nothing changes today — soft enforcement is the default and the plugin still works without a key — but the wiring for "buy a license → auto-updates → seat-counted activation" is in place. New **License** admin panel under System; configurable via `HOF_LICENSE_*` constants in `wp-config.php`.
>
> 📦 [**Download v0.5.0-alpha**](https://github.com/Shepdesign/hooked-on-facets/releases/tag/v0.5.0-alpha) · 📝 [Release notes](https://github.com/Shepdesign/hooked-on-facets/releases/tag/v0.5.0-alpha) · 🐛 [Open an issue](https://github.com/Shepdesign/hooked-on-facets/issues/new/choose)
>
> Still pre-alpha — installable but the indexer is demo-grade and WooCommerce integration isn't bulletproofed. Kick the tires, file bugs, don't ship it to a production storefront yet.

---

## what is this

hooked on facets (HOF) is a faceted-search plugin built for the WordPress of today, not the WordPress of 2014.

- ⚡ **Vanilla JS public runtime.** No framework on the storefront. Surgical updates, small payload, no jQuery.
- ⚙️ **React 18 admin SPA.** Built on `@wordpress/components` so the admin feels native.
- 🎨 **CSS variables out of the box.** Theme it without fighting `!important`.
- 🛒 **WooCommerce-first.** Built around products, not bolted on.
- 🪝 **PSR-4, Composer, real namespaces.** A codebase a human can read.
- 🐳 **Dev environment included.** `docker compose up`, you're filtering.

## who's this for

- **Store owners** who want their customers to find things in under three clicks.
- **Developers** tired of plugins that look like they were last touched in 2017.
- **Designers** who need filters that don't break their layouts.

## quick links

| | |
|---|---|
| 🚀 [Getting Started](Getting-Started) | Stand up your first facet in five minutes. |
| 🧠 [Core Concepts](Core-Concepts) | What's a facet, anyway? |
| 🏗️ [Architecture](Architecture) | How HOF is built under the hood. |
| 🗺️ [Roadmap](Roadmap) | What's shipping, when. |
| ⚖️ [Comparison](Comparison) | HOF vs FacetWP vs WP Grid Builder. |
| 🤝 [Contributing](Contributing) | Bring your hooks. |

## current status

> [!WARNING]
> **Pre-alpha — v0.5.0-alpha.** Installable, but the indexer is demo-grade and WooCommerce integration isn't yet a first-class layer. See the [Roadmap](Roadmap) for what's shipped and what's coming next.

---

*hooked on facets is open source. Built by [@Shepdesign](https://github.com/Shepdesign). PRs welcome.*
