# Prompt (update): Pricing Policy — enabled by default + Justify content alignment

Use this on a store that **already has** the Pricing Policy ("Comp value") popup. For a store that doesn't have it yet, use `pricing-policy-LIVE-transfer.md` or `pricing-policy-OTHER-STORE-transfer.md` instead (both already include this change).
Open Claude Code in the root folder of that store's theme and paste everything below the line.

> **After Claude runs (do this yourself):**
> 1. Push only the files Claude lists: `shopify theme push --theme <id> --only <files...>`. **Never push `config/settings_data.json` to a live store.**
> 2. Defaults only apply while nothing is saved. If the store already saved Theme settings, open Theme Editor → Theme settings → **Pricing Policy**, turn **Enable Pricing Policy** on, set **Content alignment** to **Justify**, and Save.

---

Update the existing Pricing Policy popup in this Shopify theme. Two results are needed:

1. **Enable Pricing Policy** is on by default.
2. **Content alignment** offers **Left, Center, Right and Justify**, with **Justify** as the default.

Find the code first: `grep -rnE "enable_pricing_policy|pricing_policy_alignment|pricing-policy-modal__text" config snippets sections assets`. File names may differ per store (e.g. the CSS may be in `style.css` or `custom.css`). If the feature is missing, stop and tell me. Change only what is listed here and keep each file's line endings and formatting.

## 1. `config/settings_schema.json`

- `enable_pricing_policy`: make sure it has `"default": true`.
- `pricing_policy_alignment`: Shopify's `text_alignment` type only has left / center / right, so replace it with a `select`. Keep the same `id` so saved values keep working, and keep the store's existing `info` and `visible_if`:

```json
{
  "type": "select",
  "id": "pricing_policy_alignment",
  "label": "Content alignment",
  "info": "Aligns the popup content only. The heading and subheading stay left aligned.",
  "options": [
    { "value": "left", "label": "Left" },
    { "value": "center", "label": "Center" },
    { "value": "right", "label": "Right" },
    { "value": "justify", "label": "Justify" }
  ],
  "default": "justify",
  "visible_if": "{{ settings.enable_pricing_policy }}"
}
```

## 2. `snippets/pricing-policy-modal.liquid`

Change the alignment fallback from `'left'` to `'justify'`:

```liquid
<div class="pricing-policy-modal__text prose pricing-policy-modal__text--{{ settings.pricing_policy_alignment | default: 'justify' }}">
```

## 3. The stylesheet with the popup CSS

Right after the `.pricing-policy-modal__text--right` rule add:

```css
.pricing-policy-modal__text--justify,
.pricing-policy-modal__text--justify * {
  text-align: justify;
}
```

If this store applies the alignment another way (inline style or CSS variable), keep its way and only make sure `justify` works.

## Final checks

- `settings_schema.json` parses; `shopify theme check` shows no new errors.
- All four alignments work and change only the popup content; heading and subheading stay left. With Justify, the last line of each paragraph stays left (normal).
- Look in `config/settings_data.json` (read only, don't edit it) for saved `enable_pricing_policy` / `pricing_policy_alignment` values. If one is saved as `false` or anything other than `justify`, tell me to change it in the Theme Editor.
- Give me the changed file list for `shopify theme push --only ...`. Do not commit.
