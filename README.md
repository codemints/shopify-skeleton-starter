# Skeleton Shopify Theme
### A bare-bones development starter for Shopify theme development

A minimal starting point for Shopify theme development with only the essential files and structure required to upload and run a theme.

## Purpose

This theme provides the absolute minimum configuration needed for a valid Shopify theme, with basic directory structure in place to facilitate development. It contains no settings, styles, or functionality—just the scaffolding.

## Directory Structure
```
├── assets/
├── blocks/
├── config/
│   ├── settings_data.json
│   └── settings_schema.json
├── layout/
│   └── theme.liquid
├── locales/
├── sections/
├── snippets/
└── templates/
    ├── gift_card.liquid
    └── index.json
```

All directories are included as placeholders for standard theme structure, though not all are required.

## Required Files

Shopify requires only three directories and four files for a valid theme upload:

### `config/`
- **`settings_data.json`** - Empty object: `{}`
- **`settings_schema.json`** - Empty array: `[]`

### `layout/`
- **`theme.liquid`** - Must contain `{{ content_for_header }}` and `{{ content_for_layout }}`

### `templates/`
- **`index.json`** - Must contain:
```json
  {
    "sections": {},
    "order": []
  }
```

## Included Files

### `theme.liquid` & `gift_card.liquid`
Both files contain minimal HTML boilerplate structure:
```liquid
<!doctype html>
<html>
  <head>
    <title>{{ page_title }}</title>
    {{ content_for_header }}
  </head>
  <body>
    {{ content_for_layout }}
  </body>
</html>
```

While this structure isn't required for upload (only the Liquid output tags are necessary), it's included for convenience.

### `gift_card.liquid`
Not technically required, but Shopify expects this template. Included with the same boilerplate as `theme.liquid`.

## Usage

1. Clone or download this repository
2. Upload to Shopify via the admin panel or Shopify CLI
3. Begin building your custom theme

## Technical Notes

- The minimum valid content for layout files is simply: `{{ content_for_header }} {{ content_for_layout }}`
- Template JSON files require the `sections` object and `order` array, even if empty
- This theme will upload and run without errors, though it won't render any visible content until sections are added
- `.gitkeep` files have been added to empty directories to maintain folder structure. These can be deleted as necessary.