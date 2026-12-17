# Prompt (OTHER STORE transfer): Price Color + Pricing Policy ("Comp value") + Sale badge — another store on the Impact theme (built on uk-dashcam)

Use this to add the feature (built on uk-dashcam) to **another store that runs the Impact theme by Maestrooo** — e.g. another dashcam market store with the same custom theme, or any Impact store. Other stores may have a different Impact version, other fonts/colors, other custom files and other locales, so Claude must **inspect and adapt** (Step 0 + the rules below), not copy blindly.
Open Claude Code in the root folder of the **other store's theme** and paste everything below the line.

> **Before / after Claude runs (do this yourself):**
> 1. Pull that store's theme into its own folder: `shopify theme pull --store <other-store>.myshopify.com` (pick the theme). Best: **Duplicate** the live theme in admin and work on the duplicate, preview, then publish.
> 2. Run this prompt in that folder.
> 3. Push only the files Claude lists: `shopify theme push --theme <id> --only <files...>`. **Never push `config/settings_data.json` or `templates/*.json` to a live store.**
> 4. Theme Editor → Theme settings → **Pricing Policy** → **Enable Pricing Policy** is **on by default** (`"default": true`) — set heading/subheading/content (and translate them for other markets if needed). Check **Colors → Product** (Sale badge colors) and **Colors → Price color**.
> 5. The sale price default is red (#FF0000) and a red **"Sale" badge** appears on product pages and cards — change in Theme settings if this store's brand differs.

## Other-store rules for Claude
- First confirm the theme is **Impact** (`config/settings_schema.json` → `theme_info`). If it is NOT Impact, stop and tell me: the code below depends on Impact's `price-list`, `<compare-at-price>`, `<on-sale-badge>` and `DialogElement`.
- **Fonts and font sizes must follow THIS store's theme architecture:**
  - If the store has the same Roobert `@font-face` setup (one family per weight at the top of its custom stylesheet), use the Roobert families exactly as written below.
  - Otherwise find how the store sets fonts (its custom stylesheet's `@font-face` / `font-family` rules, or Impact's `--heading-font-family` / `--text-font-family` variables) and map: price/heading/subheading = the store's **bold** face, badge = its **semibold** face (or bold), compare-at/"Comp value"/paragraph = its **regular** face. If the store uses the Impact font variables with real weights, use `font-family: var(--text-font-family)` + `font-weight: bold` / `600` instead of the Roobert names. Never add the Roobert font files to a store that doesn't have them.
  - Sizes: keep the design px values (30 / 18 / 12 / 16 / 25px). If the store's custom CSS uses rem, convert (÷16). Use **that store's** mobile breakpoint instead of `max-width: 1199px`.
- Find every snippet with the product page `{%- when 'price' -%}` block (`grep -rn "render 'price-list'" sections snippets`); copies like `product-info-ultra.liquid` may exist — edit each one that the main product section uses.
- **`product-badges.liquid`**: check whether it prints `{{ badges }}` (stock Impact does, inside `<div class="{{ class }}">`). If it **does**, don't use Step 5.3–5.4: instead add a `{%- when 'sale' -%}` branch (the same Liquid as the `sale_badge` capture body) inside the existing `case` before `{%- when 'discount' -%}`. If it **doesn't** (like uk-dashcam), follow Step 5 as written and keep that store's own final output markup.
- Set `colors_price_regular` default to this store's current regular price color (its `config/settings_data.json` → `current.text_color`, or the color its custom CSS gives the product page price) so non-sale prices don't change; use the same value in the `css-variables` fallback.
- Custom CSS/JS: if the store has no custom stylesheet loaded after `theme.css` (e.g. `style.css` / `custom.css`), create `assets/custom.css` and load it right after theme.css with `{{- 'custom.css' | asset_url | stylesheet_tag: preload: true -}}`. If there's no custom JS, create `assets/custom.js` and load it before `</body>` with `<script src="{{ 'custom.js' | asset_url }}" defer="defer"></script>`.
- The store-specific override selectors in Step 8 (`.cusotm-product ...`, `#custom-collection .product-custom-card ...`) only matter if that store has the same classes. Search its custom CSS for rules that set the product page price / compare-at / card price colors and sizes, and make the new selectors beat **those** (higher specificity, not `!important`). Drop the `#custom-collection` block if the class doesn't exist.
- `z-index`: set the popup above that store's highest header/drawer/sticky layer (check its CSS).
- Add the translations to **this store's** locale files (its list may differ from the table — translate missing languages).
---

You are working in a Shopify theme built on **Impact by Maestrooo** (v4.x, uk-dashcam is 4.2.0) with the store's own custom layer. Implement the features below end to end, following **this theme's architecture**:

- Impact's `price-list` snippet with `<sale-price>` / `<compare-at-price>` custom elements (prices are updated by JS on `variant:change`, they are NOT re-rendered; `SalePrice` toggles `text-on-sale`, `CompareAtPrice` only replaces its own `lastChild` and toggles its own `hidden`).
- Impact's `<on-sale-badge>` element and its `DialogElement` popup base class (`customElements.define("dialog-element", …)` in `assets/theme.js.liquid`).
- Impact's CSS variables in `snippets/css-variables.liquid`.
- **The store's custom CSS layer**: `assets/style.css` + `assets/responsive.css` (loaded after `theme.css` in `layout/theme.liquid`), and `assets/custom.js` (loaded in `<head>`, after jQuery).
- **The store's fonts — Roobert, one font-family per weight** (declared with `@font-face` at the top of `assets/style.css`): `'roobertlight'`, `'roobertregular'` (body), `'roobertmedium'`, `'roobertsemibold'`, `'roobertbold'`, `'roobertheavy'` (`.heading`). Every weight is its own family registered as `font-weight: normal`, so **pick the weight with the family and keep `font-weight: normal`** (never `font-weight: bold` on a Roobert family — that makes a faux bold). Always add the Impact variable as fallback, e.g. `font-family: 'roobertbold', var(--text-font-family);`. Font sizes are in **px**, like the store's `style.css`, with the store's mobile breakpoint `max-width: 1199px` (`responsive.css`).

Do not change anything that these features don't need. Keep each file's line endings. When done: validate every JSON file you touched, run `shopify theme check` (no new errors), and give me a short summary + the exact list of changed files for `shopify theme push --only`. Do not commit.

## Design (what it must look like)

Design files: `dash-Option-3.svg` (price row) and `Dash-Pop-up.svg` (popup).

- **Product page price** (`dash-Option-3.svg`, 263×35px), everything vertically centered:
  - sale price **30px** `'roobertbold'`, sale price color **#FF0000**;
  - **12px** gap;
  - a two-line column: crossed-out compare-at price **18px** `'roobertregular'`, **1px** strike, **#686868**; ~2px under it **`Comp value ⓘ`** — **12px** `'roobertregular'`, #686868, a **10px** info circle icon **8px** after the text;
  - **8px** gap;
  - red **Sale** badge **53×31px**, radius **5px**, white **16px** `'roobertsemibold'` text.
  - Without the "Comp value" link (feature off): one line, 30px price + 24px compare-at (2px strike) + badge.
  - Mobile (≤1199px, the store's breakpoint): price **26px**, compare-at **18px** (1px strike); "Comp value" and badge unchanged.
- **Popup** (`Dash-Pop-up.svg`): 25% black overlay; white card **732×377px**, **25px** radius, centered on screen; **63px** side padding, ~64px top padding;
  - heading **"Pricing Policy"** — title case as typed (**not uppercase**), **25px** `'roobertbold'`, line-height 1.2;
  - **24px** gap; subheading **"Comparable Value"** **16px** `'roobertbold'`, 25px line height;
  - **24px** gap; paragraph **16px** `'roobertregular'`, **25px** line height, theme text color;
  - close **X** (12px glyph, 2.5px stroke) top right, centered ~32px from the top / ~33px from the right, 44×44px tap area.
- **Product cards**: keep each card's existing price font family/sizes; apply the price colors; show the same red **Sale** badge in the card badge list (`#custom-collection` cards keep their own "tab" badge shape from `style.css`, only the color/text come from this feature).

## Step 0 — Inspect first

1. Confirm the theme is Impact: `config/settings_schema.json` → `theme_info.theme_name` (and note `theme_version`).
2. `grep -rn "render 'price-list'" sections snippets` and `grep -rn "render 'product-badges'" sections snippets`. In uk-dashcam the main product page price is rendered **only** by the `{%- when 'price' -%}` block of `snippets/product-info.liquid` (used by `main-product.liquid`, `main-product-custom.liquid` with `update_url: true`, and `featured-product.liquid` with `update_url: false`). The other `price-list` calls (sticky add to cart, quick buy, cart, search, cards, feature chart) must NOT get the link.
3. **`snippets/product-badges.liquid` is customized in this store**: it builds the normal badges into `{%- capture badges -%}` but **never prints `{{ badges }}`** — it only prints the custom metafield badge (`product.metafields.custom.custom_badge`) on the collection template, inside a hardcoded `<div class="product-card__badge-list">`. So sold-out/discount badges are hidden on purpose. Do **not** start printing `{{ badges }}`; the Sale badge is printed separately (Step 5).
4. Note the existing price CSS that the new rules must beat (they are written with higher specificity — check, don't use `!important`):
   - `style.css`: `.product-info__price sale-price` (red, bold, 25px), `.cusotm-product .price-list .text-on-sale` (32px #ec0000 roobertbold), `.cusotm-product .price-list .text-subdued` (#A6A6A6 22px roobertsemibold — this is the compare-at on the product page), `.cusotm-product .badge.badge--on-sale { display: none }`, `.cusotm-product .compare-price-custom` (metafield "custom compare price", leave as it is), `#custom-collection .product-custom-card compare-at-price` / `.text-on-sale` / `.badge` / `.product-card__badge-list`.
   - `responsive.css` (≤1199px): `.cusotm-product .price-list .text-on-sale` 26px, `.cusotm-product .price-list .text-subdued` 20px.
   - (The class really is spelled `cusotm-product` in this theme.)
5. Note: the store's current text color is `#1a1a1a` (`config/settings_data.json` → `current.text_color`).

## Step 1 — Theme settings (`config/settings_schema.json`)

Impact's schema uses plain English labels (no `t:` keys) — keep that style.

**1a. Colors group** — append at the end of the `"Colors"` group, after `product_primary_badge_background` ("Custom badge"):
```json
{
  "type": "color",
  "id": "sale_badge_background",
  "label": "Sale badge background",
  "default": "#FF0000"
},
{
  "type": "color",
  "id": "sale_badge_text",
  "label": "Sale badge text",
  "default": "#FFFFFF"
},
{
  "type": "header",
  "content": "Price color"
},
{
  "type": "color",
  "id": "colors_price_regular",
  "label": "Regular price",
  "info": "Used when a product is not on sale.",
  "default": "#1A1A1A"
},
{
  "type": "color",
  "id": "colors_price_sale",
  "label": "Sale price",
  "info": "Used for the discounted price when a product is on sale.",
  "default": "#FF0000"
},
{
  "type": "color",
  "id": "colors_price_compare",
  "label": "Compare-at price",
  "info": "Used for the crossed-out original price and the \"Comp value\" link.",
  "default": "#686868"
}
```

**1b. Product card group** — right after the `discount_mode` select (which follows `show_discount`):
```json
{
  "type": "checkbox",
  "id": "show_sale_badge",
  "label": "Show \"Sale\" badge",
  "info": "Shows a \"Sale\" badge next to the price on product pages and on product cards when the product has a compare-at price. Colors: Theme settings > Colors > Product.",
  "default": true
}
```

**1c. New group "Pricing Policy"** — insert as its own group right before the `"Cart"` group. **`enable_pricing_policy` must default to `true`, and `pricing_policy_alignment` must be a `select` (Left / Center / Right / Justify) that defaults to `justify`** — Shopify's `text_alignment` type has no justify option, so don't use it.
```json
{
  "name": "Pricing Policy",
  "settings": [
    {
      "type": "checkbox",
      "id": "enable_pricing_policy",
      "label": "Enable Pricing Policy",
      "info": "Shows a \"Comp value\" link with a popup under the compare-at price on product pages. Only appears when the product has a compare-at price.",
      "default": true
    },
    {
      "type": "text",
      "id": "pricing_policy_title",
      "label": "Popup heading",
      "info": "Leave blank to use the translated \"Pricing Policy\" text for each language.",
      "visible_if": "{{ settings.enable_pricing_policy }}"
    },
    {
      "type": "text",
      "id": "pricing_policy_subheading",
      "label": "Popup subheading",
      "info": "Shown under the heading. Leave blank to hide.",
      "default": "Comparable Value",
      "visible_if": "{{ settings.enable_pricing_policy }}"
    },
    {
      "type": "richtext",
      "id": "pricing_policy_content",
      "label": "Popup content",
      "default": "<p>Comp. Value represents the price that was previously offered for the product or the estimated market price for comparable items elsewhere. As prices often fluctuate, we cannot guarantee that the comp value price reflects the prevailing market price at any given time.</p>",
      "visible_if": "{{ settings.enable_pricing_policy }}"
    },
    {
      "type": "select",
      "id": "pricing_policy_alignment",
      "label": "Content alignment",
      "info": "Aligns the popup content only. The heading and subheading stay left aligned.",
      "options": [
        {
          "value": "left",
          "label": "Left"
        },
        {
          "value": "center",
          "label": "Center"
        },
        {
          "value": "right",
          "label": "Right"
        },
        {
          "value": "justify",
          "label": "Justify"
        }
      ],
      "default": "justify",
      "visible_if": "{{ settings.enable_pricing_policy }}"
    }
  ]
},
```

## Step 2 — CSS variables (`snippets/css-variables.liquid`)

In `:root`, in the "Product colors" block, insert right **before** `--star-color: ...`:
```liquid
    --sale-badge-background: {{ settings.sale_badge_background | default: '#FF0000' }};
    --sale-badge-text: {{ settings.sale_badge_text | default: '#FFFFFF' }};

    /* Price colors (Theme settings > Colors > Price color) */
    --price-regular-color: {{ settings.colors_price_regular | default: '#1A1A1A' }};
    --price-sale-color: {{ settings.colors_price_sale | default: '#FF0000' }};
    --price-compare-color: {{ settings.colors_price_compare | default: '#686868' }};
```

## Step 3 — `snippets/price-list.liquid` ("Comp value" link)

1. In the header comment, under `* alignment: ...`, document the new parameter:
```
* pricing_policy_id: optional id of the Pricing Policy popup (snippet "pricing-policy-modal"). When set (product page only),
  a "Comp value" link is shown under the compare-at price. It hides itself when the selected variant is not on sale.
```
2. In the **VARIANT CASE** only (`{%- if variant != blank -%}`), wrap the existing `<compare-at-price ...>...</compare-at-price>` (unchanged) in a span and add the button after it, inside the span:
```liquid
    <span class="price-list__compare{% if pricing_policy_id != blank %} price-list__compare--has-comp-value{% endif %}">
      <compare-at-price ...existing attributes and content, unchanged...>
        ...
      </compare-at-price>
      {%- if pricing_policy_id != blank -%}
        <button type="button" class="pricing-policy__button" aria-controls="{{ pricing_policy_id }}" aria-haspopup="dialog" aria-expanded="false">
          {{- 'product.price.comp_value' | t -}}
          <svg class="pricing-policy__icon" aria-hidden="true" focusable="false" width="10" height="10" viewBox="0 0 10 10" fill="none">
            <circle cx="5" cy="5" r="4.5" stroke="currentColor"/>
            <path d="M5 4.25v3" stroke="currentColor" stroke-linecap="round"/>
            <circle cx="5" cy="2.75" r="0.6" fill="currentColor"/>
          </svg>
        </button>
      {%- endif -%}
    </span>
```
Why it works with Impact: `CompareAtPrice` JS only replaces its own `lastChild` and toggles its own `hidden`, so the button outside it is untouched; CSS hides the column when `compare-at-price[hidden]` (variant not on sale) and shows it again for a variant on sale. `aria-controls` is how Impact's `DialogElement` opens a dialog (delegated click on `[aria-controls="<id>"]`). Without `pricing_policy_id` (cards, quick buy, sticky bar, cart) the span is `display: contents`, so nothing changes there.

## Step 4 — Product page price block (`snippets/product-info.liquid`)

In the `{%- when 'price' -%}` block (and in any copy of `product-info` that has the same block — uk-dashcam has only one):

1. Directly after `{%- when 'price' -%}` add:
```liquid
        {%- liquid
          comment
            Pricing Policy ("Comp value" link + popup): main product page only, and only when at least one variant has a
            compare-at price. The link hides itself for variants that are not on sale (see snippet "price-list").
          endcomment
          assign pricing_policy_id = ''
          if settings.enable_pricing_policy and update_url
            for pricing_variant in product.variants
              if pricing_variant.compare_at_price > pricing_variant.price
                assign pricing_policy_id = 'PricingPolicy-' | append: section.id
                break
              endif
            endfor
          endif
        -%}
```
(`update_url` is `true` only for the main product sections, so the Featured product section on the home page does not get it.)

2. Pass the id to the price list, and render the Sale badge right **after** the existing `product-badges` render (`types: 'sold_out, discount'`) inside `.rating-with-text`. Keep the existing `compare-price-custom` metafield block and the rating code as they are:
```liquid
            {%- render 'price-list',
              variant: product.selected_or_first_available_variant,
              form_id: product_form_id,
              size: 'lg',
              block: block,
              pricing_policy_id: pricing_policy_id
            -%}
            {% if product.metafields.custom.custom_compare_at_price.value != blank %}
              ...unchanged...
            {% endif %}
            {%- render 'product-badges', types: 'sold_out, discount', product: product, form_id: product_form_id, class: 'product-info__badge-list' -%}
            {%- render 'product-badges',
              types: 'sale',
              product: product,
              form_id: product_form_id,
              class: 'product-info__sale-badge'
            -%}
```
3. After the closing `</div>` of `<div class="product-info__price">` (still inside the `when 'price'` branch):
```liquid
        {%- if pricing_policy_id != blank -%}
          {%- render 'pricing-policy-modal', id: pricing_policy_id -%}
        {%- endif -%}
```
`enable_pricing_policy` defaults to **true**, so the link + popup show right after push on products with a compare-at price. Note: if the store already saved this setting as off, the saved value wins — tick it in the Theme Editor. The same goes for Content alignment: a saved `left` stays until you pick **Justify**. When the setting is off (or no variant has a compare-at price) nothing is output: no link, no popup markup.

## Step 5 — Sale badge (`snippets/product-badges.liquid`)

This store's `product-badges` only prints the custom metafield badge (see Step 0.3). Add the Sale badge **without** printing the hidden `{{ badges }}`:

1. Header comment: `* types: ... Can be "custom", "sold_out", "discount" or "sale" ...`
2. Default list: `{%- assign badge_types = types | default: 'custom, sold_out, discount, sale' | split: ',' -%}` (product cards call the snippet without `types`, so they get the Sale badge).
3. Right after `{%- endcapture -%}` of `badges`, add the Sale badge capture:
```liquid
{%- comment -%}
"Sale" badge (Theme settings > Product card > Show "Sale" badge; colors in Theme settings > Colors > Product).
Captured on its own because this store's snippet does not print {{ badges }} (only the custom metafield badge).
With a form_id (product page) it follows the selected variant through the theme's <on-sale-badge> element (no
discount-mode attribute, so the "Sale" text is kept). Without it (product card) it uses the same rule as the card
price (snippet "price-list").
{%- endcomment -%}
{%- assign render_sale_badge = false -%}
{%- for badge_type in badge_types -%}
  {%- assign stripped_badge_type = badge_type | strip -%}
  {%- if stripped_badge_type == 'sale' -%}
    {%- assign render_sale_badge = true -%}
  {%- endif -%}
{%- endfor -%}

{%- capture sale_badge -%}
  {%- if render_sale_badge and settings.show_sale_badge -%}
    {%- assign is_on_sale = false -%}

    {%- if form_id != blank -%}
      {%- if variant.compare_at_price > variant.price -%}
        {%- assign is_on_sale = true -%}
      {%- endif -%}
    {%- elsif product.price_varies and product.compare_at_price -%}
      {%- assign cheapest_variant = product.variants | sort: 'price' | first -%}
      {%- if cheapest_variant.compare_at_price > cheapest_variant.price -%}
        {%- assign is_on_sale = true -%}
      {%- endif -%}
    {%- elsif product.compare_at_price > product.price -%}
      {%- assign is_on_sale = true -%}
    {%- endif -%}

    {%- if form_id != blank or is_on_sale -%}
      <on-sale-badge {% unless is_on_sale %}hidden{% endunless %} {% if form_id != blank %}form="{{ form_id }}"{% endif %} class="badge badge--sale">
        {{- 'product.general.sale_badge' | t -}}
      </on-sale-badge>
    {%- endif -%}
  {%- endif -%}
{%- endcapture -%}
```
4. Replace the final output block (the `{%- if product.metafields.custom.custom_badge.value != blank and template.name == 'collection' -%} ... {%- endif -%}`) with this version — same custom badge markup, plus the Sale badge in the **same** list so the two never stack on top of each other on the card:
```liquid
{%- liquid
  assign show_custom_card_badge = false
  if product.metafields.custom.custom_badge.value != blank and template.name == 'collection'
    assign show_custom_card_badge = true
  endif

  assign sale_badge = sale_badge | strip
-%}

{%- if show_custom_card_badge or sale_badge != blank -%}
  <div class="{% if show_custom_card_badge %}product-card__badge-list{% else %}{{ class }}{% endif %}">
    {%- if show_custom_card_badge -%}
      <div class="badge" {{ block.shopify_attributes }} style=" color: {{  product.metafields.custom.custom_badge_text_color.value }}; background: {{  product.metafields.custom.custom_badge_background_color.value }}; ">
        {{- product.metafields.custom.custom_badge.value -}}
      </div>
    {%- endif -%}

    {{- sale_badge -}}
  </div>
{%- endif -%}
```
It reuses Impact's `<on-sale-badge>` element **without** a `discount-mode` attribute: on variant change the theme JS only toggles `hidden`, and the "Sale" text stays. The class is `badge--sale` (not `badge--on-sale`), so the store rule `.cusotm-product .badge.badge--on-sale { display: none }` does not hide it. The existing "discount"/"sold out" badges stay hidden as before.

## Step 6 — Popup snippet (new file `snippets/pricing-policy-modal.liquid`)

Create it with exactly this content (`render 'icon' with 'close'` and `general.accessibility.close` exist in Impact; the close icon is drawn inline here to match the design's 2.5px stroke):
```liquid
{%- comment -%}
----------------------------------------------------------------------------------------------------------------------
PRICING POLICY POPUP ("Comp value")
----------------------------------------------------------------------------------------------------------------------

Popup opened by the "Comp value" link under the compare-at price on the product page (see snippet "price-list",
parameter "pricing_policy_id"). Content comes from Theme settings > Pricing Policy.

It uses the theme's own dialog system: <pricing-policy-modal> extends the theme's DialogElement (assets/custom.js),
so it gets the same focus trap, Esc to close, scroll lock and [aria-controls] toggles as the other theme dialogs.

********************************************
Supported variables
********************************************

* id: the popup id (must match the "pricing_policy_id" passed to the "price-list" snippet)
{%- endcomment -%}

{%- liquid
  assign pricing_policy_title = settings.pricing_policy_title
  if pricing_policy_title == blank
    assign pricing_policy_title = 'product.price.pricing_policy' | t
  endif
-%}

<pricing-policy-modal id="{{ id }}" class="pricing-policy-modal" aria-label="{{ pricing_policy_title | escape }}" tabindex="-1" inert>
  <div class="pricing-policy-modal__overlay" data-pricing-policy-close></div>

  <div class="pricing-policy-modal__content">
    <button type="button" class="pricing-policy-modal__close" data-pricing-policy-close aria-label="{{ 'general.accessibility.close' | t | escape }}">
      <svg aria-hidden="true" focusable="false" width="12" height="12" viewBox="0 0 12 12" fill="none">
        <path d="M1 1l10 10M11 1L1 11" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </button>

    <p class="pricing-policy-modal__heading">{{ pricing_policy_title }}</p>

    {%- if settings.pricing_policy_subheading != blank -%}
      <p class="pricing-policy-modal__subheading">{{ settings.pricing_policy_subheading }}</p>
    {%- endif -%}

    {%- if settings.pricing_policy_content != blank -%}
      <div class="pricing-policy-modal__text prose pricing-policy-modal__text--{{ settings.pricing_policy_alignment | default: 'justify' }}">
        {{- settings.pricing_policy_content -}}
      </div>
    {%- endif -%}
  </div>
</pricing-policy-modal>
```

## Step 7 — Popup JS (append to the end of `assets/custom.js`, after the existing jQuery code)

Impact has no centered modal, only drawers/popovers built on `DialogElement`. Do **not** write a new popup system (no jQuery popup): extend the theme's own `DialogElement` (focus trap, Esc, scroll lock, `[aria-controls]` toggles, `inert` handling all come from the theme). `DialogElement` lives inside the theme.js module (loaded later as `type="module"`), so get it with `customElements.get('dialog-element')` after `whenDefined` — this works even though `custom.js` loads first in `<head>`:
```js
/*
 * Pricing Policy popup ("Comp value" link on the product page, snippet "pricing-policy-modal").
 * Extends the theme's own DialogElement (theme.js), so it gets the theme's focus trap, Esc key, scroll lock and
 * [aria-controls] open/close toggles. Only adds: centered layout with CSS transition, overlay/close-button clicks.
 */
(function () {
  if (!window.customElements || window.customElements.get('pricing-policy-modal')) return;

  window.customElements.whenDefined('dialog-element').then(function () {
    if (window.customElements.get('pricing-policy-modal')) return;

    var DialogElement = window.customElements.get('dialog-element');
    var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    class PricingPolicyModal extends DialogElement {
      connectedCallback() {
        super.connectedCallback();
        this.setAttribute('aria-modal', 'true');

        this.addEventListener('click', (event) => {
          if (event.target.closest('[data-pricing-policy-close]')) {
            event.preventDefault();
            this.hide();
          }
        }, { signal: this._abortController.signal });
      }

      get shouldLock() {
        return true;
      }

      /* Move to <body> while open so no transformed/sticky parent can clip the fixed popup */
      get shouldAppendToBody() {
        return true;
      }

      get initialFocus() {
        return this.querySelector('.pricing-policy-modal__close') || this;
      }

      _showTransition() {
        return new Promise((resolve) => setTimeout(resolve, reduceMotion ? 0 : 300));
      }

      _hideTransition() {
        return new Promise((resolve) => setTimeout(resolve, reduceMotion ? 0 : 300));
      }
    }

    window.customElements.define('pricing-policy-modal', PricingPolicyModal);
  });
})();
```
(If the theme also loads a minified copy such as `custom.min.js`, leave it alone — it is a different file.)

## Step 8 — CSS (append to the end of `assets/style.css`)

`style.css` is the store's custom stylesheet (after `theme.css`; `responsive.css` loads after it, and the rules below beat its price rules by specificity). Fonts are the store's Roobert families with the Impact variable as fallback; sizes in px like the rest of `style.css`.
```css
/* =====================================================================================================================
   PRICE COLOR + PRICING POLICY ("Comp value") + SALE BADGE
   Settings: Theme settings > Colors > Product / Price color, Theme settings > Product card > Show "Sale" badge,
   Theme settings > Pricing Policy. Fonts: the store's Roobert families (one family per weight, so font-weight stays
   normal) with the theme font variables as fallback. Design: dash-Option-3.svg, Dash-Pop-up.svg
   ===================================================================================================================== */

/* ---------- Price color (all price lists) ---------- */
.price-list sale-price {
  color: var(--price-regular-color);
}

.price-list:has(compare-at-price:not([hidden])) sale-price {
  color: var(--price-sale-color);
}

.price-list compare-at-price {
  color: var(--price-compare-color);
}

/* Collection page cards (#custom-collection) hardcode #EC0000 / #A6A6A6 with an id selector */
#custom-collection .product-custom-card .price-list sale-price {
  color: var(--price-regular-color);
}

#custom-collection .product-custom-card .price-list:has(compare-at-price:not([hidden])) sale-price {
  color: var(--price-sale-color);
}

#custom-collection .product-custom-card .price-list compare-at-price {
  color: var(--price-compare-color);
}

/* Compare-at wrapper: invisible everywhere (quick buy, sticky bar...) unless it holds the "Comp value" link */
.price-list__compare {
  display: contents;
}

.price-list__compare--has-comp-value {
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 2px;
}

.price-list__compare--has-comp-value:has(> compare-at-price[hidden]) {
  display: none;
}

/* ---------- "Comp value" link ---------- */
.pricing-policy__button {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin: 0;
  padding: 0;
  background: none;
  border: 0;
  cursor: pointer;
  font-family: 'roobertregular', var(--text-font-family);
  font-size: 12px;
  font-weight: normal;
  line-height: 1.2;
  letter-spacing: 0;
  color: var(--price-compare-color);
  text-decoration: none;
}

.pricing-policy__button:hover {
  opacity: 0.75;
}

.pricing-policy__icon {
  flex-shrink: 0;
  width: 10px;
  height: 10px;
}

/* Variant without compare-at price: hide the link with the price */
compare-at-price[hidden] + .pricing-policy__button {
  display: none;
}

/* ---------- Product page price (design: big price | compare-at + "Comp value" | Sale badge) ----------
   Selectors are (0,3,1) so they beat the store's .cusotm-product .price-list .text-on-sale / .text-subdued (0,3,0)
   and .product-info__price sale-price (0,1,1) in style.css / responsive.css. */
.product-info__price .rating-with-text {
  align-items: center;
  flex-wrap: wrap;
  column-gap: 8px;
  row-gap: 8px;
}

.product-info__price .price-list.price-list--lg {
  align-items: center;
  column-gap: 12px;
}

.product-info__price .price-list.price-list--lg sale-price {
  font-family: 'roobertbold', var(--text-font-family);
  font-size: 30px;
  font-weight: normal;
  line-height: 1;
  letter-spacing: 0;
  color: var(--price-regular-color);
}

.product-info__price .price-list.price-list--lg:has(compare-at-price:not([hidden])) sale-price {
  color: var(--price-sale-color);
}

.product-info__price .price-list.price-list--lg compare-at-price {
  font-family: 'roobertregular', var(--text-font-family);
  font-size: 24px;
  font-weight: normal;
  line-height: 1;
  letter-spacing: 0;
  color: var(--price-compare-color);
  text-decoration-thickness: 2px;
}

.product-info__price .price-list.price-list--lg .price-list__compare--has-comp-value compare-at-price {
  font-size: 18px;
  text-decoration-thickness: 1px;
}

@media only screen and (max-width: 1199px) {
  .product-info__price .price-list.price-list--lg sale-price {
    font-size: 26px;
  }

  .product-info__price .price-list.price-list--lg compare-at-price {
    font-size: 18px;
    text-decoration-thickness: 1px;
  }
}

/* ---------- Sale badge ---------- */
.product-info__sale-badge {
  display: flex;
  align-items: center;
}

.badge.badge--sale {
  justify-content: center;
  background: var(--sale-badge-background);
  color: var(--sale-badge-text);
  border-radius: 5px;
  font-family: 'roobertsemibold', var(--heading-font-family);
  font-weight: normal;
  letter-spacing: 0;
  text-transform: none;
}

/* Product page: 53 x 31px, 16px semibold (design) */
.product-info__sale-badge .badge.badge--sale {
  min-height: 31px;
  padding: 3px 10px;
  font-size: 16px;
  line-height: 25px;
}

/* Product cards: same badge, sized for the card (#custom-collection cards keep their own tab shape from style.css) */
.product-card__badge-list .badge.badge--sale {
  padding: 4px 8px;
  font-size: 14px;
  line-height: 1.2;
}

/* ---------- Pricing Policy popup (design: 732 x 377px white card, 25px corners, 25% black overlay) ---------- */
.pricing-policy-modal {
  position: fixed;
  inset: 0;
  z-index: 100001; /* above the store's highest layer (z-index 100000) */
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  visibility: hidden;
  opacity: 0;
  transition: opacity 0.3s ease, visibility 0s linear 0.3s;
}

.pricing-policy-modal[open] {
  visibility: visible;
  opacity: 1;
  transition: opacity 0.3s ease, visibility 0s linear 0s;
}

.pricing-policy-modal__overlay {
  position: absolute;
  inset: 0;
  background: rgb(0 0 0 / 0.25);
}

.pricing-policy-modal__content {
  position: relative;
  width: 100%;
  max-width: 732px;
  max-height: calc(100vh - 32px);
  max-height: calc(100dvh - 32px);
  overflow-y: auto;
  padding: 56px 24px 40px;
  background: #ffffff;
  color: rgb(var(--text-primary));
  border-radius: 25px;
  text-align: start;
  transform: translateY(16px) scale(0.97);
  transition: transform 0.3s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.pricing-policy-modal[open] .pricing-policy-modal__content {
  transform: none;
}

@media screen and (min-width: 700px) {
  .pricing-policy-modal__content {
    min-height: 377px;
    padding: 64px 63px 56px; /* 63px sides (design) */
  }
}

.pricing-policy-modal__close {
  position: absolute;
  top: 10px;
  inset-inline-end: 11px;
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  padding: 0;
  background: none;
  border: 0;
  color: rgb(var(--text-primary));
  cursor: pointer;
}

.pricing-policy-modal__close:hover {
  opacity: 0.7;
}

.pricing-policy-modal__close svg {
  width: 12px;
  height: 12px;
}

/* Heading: 25px Roobert Bold, title case as typed, always left aligned (design) */
.pricing-policy-modal__heading {
  margin: 0 0 24px;
  font-family: 'roobertbold', var(--heading-font-family);
  font-size: 25px;
  font-weight: normal;
  line-height: 1.2;
  letter-spacing: 0;
  text-transform: none;
  color: rgb(var(--text-primary));
  text-align: start;
}

/* Subheading: 16px Roobert Bold */
.pricing-policy-modal__subheading {
  margin: 0 0 24px;
  font-family: 'roobertbold', var(--text-font-family);
  font-size: 16px;
  font-weight: normal;
  line-height: 25px;
  color: rgb(var(--text-primary));
  text-align: start;
}

/* Paragraph: 16px / 25px Roobert Regular */
.pricing-policy-modal__text,
.pricing-policy-modal__text p {
  font-family: 'roobertregular', var(--text-font-family);
  font-size: 16px;
  font-weight: normal;
  line-height: 25px;
  color: rgb(var(--text-primary));
}

.pricing-policy-modal__text strong,
.pricing-policy-modal__text b {
  font-family: 'roobertbold', var(--text-font-family);
  font-weight: normal;
}

.pricing-policy-modal__text--left,
.pricing-policy-modal__text--left * {
  text-align: left;
}

.pricing-policy-modal__text--center,
.pricing-policy-modal__text--center * {
  text-align: center;
}

.pricing-policy-modal__text--right,
.pricing-policy-modal__text--right * {
  text-align: right;
}

.pricing-policy-modal__text--justify,
.pricing-policy-modal__text--justify * {
  text-align: justify;
}

@media screen and (max-width: 699px) {
  .pricing-policy-modal__heading {
    font-size: 22px;
  }

  .pricing-policy-modal__subheading,
  .pricing-policy-modal__text,
  .pricing-policy-modal__text p {
    font-size: 15px;
    line-height: 23px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .pricing-policy-modal,
  .pricing-policy-modal[open],
  .pricing-policy-modal__content {
    transition: none;
  }
}
```
Notes: `style.css` sets `box-sizing: border-box` globally (the 732×377 card and 53×31 badge rely on it). Check with DevTools that no existing rule beats these selectors on the product page (`.cusotm-product ...`) or on `#custom-collection` cards.

## Step 9 — Storefront translations

Add to **every** storefront locale file (`locales/*.json`, not `*.schema.json`). Insert as text so formatting and line endings stay the same, then check each file still parses:
- under `product.price`, after `from_price_html` (add the comma): `"comp_value"`, `"pricing_policy"`
- under `product.general`, right after `on_sale_badge`: `"sale_badge"`

Skip partial override files that only hold a few keys and fall back to `en.default`. For a locale not in the table, translate the three strings.

| Locale | comp_value | pricing_policy | sale_badge |
|---|---|---|---|
| en.default | Comp value | Pricing Policy | Sale |
| ar | القيمة المرجعية | سياسة التسعير | تخفيض |
| bg / bg-BG | Сравнителна стойност | Ценова политика | Разпродажба |
| cs | Srovnávací hodnota | Cenová politika | Výprodej |
| da | Sammenligningsværdi | Prispolitik | Udsalg |
| de | Vergleichswert | Preisrichtlinie | Sale |
| el | Συγκριτική αξία | Πολιτική τιμών | Έκπτωση |
| es | Valor comparativo | Política de precios | Oferta |
| fi | Vertailuarvo | Hinnoittelukäytäntö | Ale |
| fr | Valeur comparative | Politique tarifaire | Promo |
| he | ערך להשוואה | מדיניות תמחור | מבצע |
| hr / hr-HR | Usporedna vrijednost | Politika cijena | Rasprodaja |
| hu | Összehasonlító érték | Árazási szabályzat | Akció |
| id | Nilai pembanding | Kebijakan harga | Diskon |
| it | Valore comparativo | Politica dei prezzi | Saldi |
| ja | 比較価格 | 価格ポリシー | セール |
| ko | 비교 가격 | 가격 정책 | 세일 |
| lt / lt-LT | Palyginamoji vertė | Kainodaros politika | Išpardavimas |
| lv | Salīdzināmā vērtība | Cenu politika | Izpārdošana |
| nb | Sammenligningsverdi | Prispolicy | Salg |
| nl | Vergelijkingswaarde | Prijsbeleid | Sale |
| pl | Wartość porównawcza | Polityka cenowa | Wyprzedaż |
| pt-BR | Valor comparativo | Política de preços | Promoção |
| pt-PT | Valor comparativo | Política de preços | Promoção |
| ro / ro-RO | Valoare comparativă | Politica de prețuri | Reducere |
| ru | Сравнительная стоимость | Ценовая политика | Распродажа |
| sk / sk-SK | Porovnávacia hodnota | Cenová politika | Výpredaj |
| sl / sl-SI | Primerjalna vrednost | Cenovna politika | Razprodaja |
| sv | Jämförelsevärde | Prispolicy | Rea |
| th | มูลค่าเปรียบเทียบ | นโยบายราคา | ลดราคา |
| tr | Karşılaştırma değeri | Fiyatlandırma politikası | İndirim |
| uk | Порівняльна вартість | Цінова політика | Розпродаж |
| vi | Giá trị so sánh | Chính sách giá | Giảm giá |
| zh-CN | 参考价值 | 定价政策 | 促销 |
| zh-TW | 參考價值 | 定價政策 | 特價 |

(uk-dashcam has: ar, cs, da, de, el, en.default, es, fi, fr, he, it, ja, ko, lt, lv, nb, nl, pl, pt-BR, ro, ru, sk, sl, sv, tr, uk, zh-CN, zh-TW.)

## Final checks

- All touched JSON files parse; `shopify theme check` shows no new errors.
- Fresh install: **Enable Pricing Policy** is ticked by default (schema `"default": true`).
- Pricing Policy **off** → no "Comp value" link and no `<pricing-policy-modal>` in the product page HTML.
- **On** + variant with compare-at price → 30px Roobert Bold red price | 18px grey struck compare-at with `Comp value ⓘ` (12px) right under it | red 53×31 Sale badge (16px Roobert SemiBold); all vertically centered (matches `dash-Option-3.svg`). DevTools: computed `font-family` is the Roobert family and `font-weight` is 400 (no faux bold).
- Switch to a variant **without** compare-at price → compare-at, link and Sale badge disappear, price turns the Regular price color; back to a sale variant → they come back.
- Click `Comp value` → popup fades in centered, 732×377 white card, 25px radius, "Pricing Policy" 25px (title case), bold "Comparable Value", 16px/25px paragraph (matches `Dash-Pop-up.svg`); page behind doesn't scroll; popup is above the header/sticky bar. Closes with X, overlay click and Esc; focus returns to the link.
- Popup heading blank → translated "Pricing Policy"; subheading blank → hidden; Content alignment offers Left / Center / Right / Justify, is **Justify** by default, and changes only the paragraph (the last line of justified text stays left).
- Product cards (incl. `#custom-collection`): price colors applied, red Sale badge in the card badge list next to any custom metafield badge (not on top of it); card font sizes unchanged.
- Product page: the hidden sold-out/discount badges stay hidden; the `compare-price-custom` metafield text still shows where it did.
- Theme settings → Colors → Price color / Sale badge colors change the storefront.
- Home page Featured product section, sticky add-to-cart bar, quick buy and cart do not show the link.
- Give me the changed file list for `shopify theme push --only ...`; do not push `config/settings_data.json` or `templates/*.json` to a live store; do not commit.
