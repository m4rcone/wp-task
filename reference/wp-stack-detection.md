# WordPress stack detection

Guide to identifying how a WP site was built. Go from the cheapest signal
(folder structure) to the most expensive (reading file contents). Stop as soon as
you are sure of the dominant method — sites often mix approaches, so identify the
main one and note the secondary ones.

## Where the customization actually lives

First of all, find the **child theme**. On well-built sites, all theme customization
lives in the child (`functions.php`, `style.css`, overridden templates).
Editing the parent theme is almost always wrong — it disappears on the next update.

- `wp-content/themes/*/style.css` with a `Template:` header → it is a child theme;
  the `Template:` value points to the parent.
- Custom logic may also live in: a custom in-house plugin
  (`wp-content/plugins/<client-name>/`), `wp-content/mu-plugins/`, or a snippets
  plugin (Code Snippets, WPCode) — in that case the code may be in the database,
  not on the filesystem; warn the user.
- If you find `dev` and `trunk` folders in the theme, always read the `trunk` folder (the production version).

## Elementor

Signals:

- `wp-content/plugins/elementor/` and frequently `elementor-pro/`.
- "Hello Elementor" theme (`themes/hello-elementor/`).
- `_elementor_data` meta in the database (page content is JSON in the DB, **not** in
  PHP files).

Implications for the plan:

- Page content/layout is edited **in the Elementor editor**, not in files.
  Searching for the page text in PHP is pointless.
- Custom CSS: the widget/page/site "Custom CSS", or a child theme file
  enqueued. PHP/hook changes go in the child's `functions.php` or a plugin.
- Custom widgets live in code (search for `Widget_Base`, `register_widgets`).
- Caution: regenerating Elementor CSS (Tools > Regenerate CSS) may be necessary.

## Gutenberg / Block editor

Signals:

- Post content with `<!-- wp:... -->` comments (block markup).
- `theme.json` at the theme root → block support / global settings.
- Block patterns in `patterns/`, block templates in `templates/` and `parts/`
  (Full Site Editing).
- Custom blocks: `block.json`, `register_block_type`, a `build/` folder with
  compiled JS, `src/` with JSX.

Implications:

- **FSE (block theme)**: header, footer, and templates are edited in the Site Editor
  (saved to the DB) or in the `templates/*.html` and `parts/*.html` files.
  `theme.json` controls global colors, typography, and spacing — much of the
  "styling" is resolved there, not in CSS.
- Custom block: changing markup/behavior requires editing `src/` and **rebuilding**
  (`npm run build`). Editing only the `build/` is fragile.

## ACF (Advanced Custom Fields)

Signals:

- `wp-content/plugins/advanced-custom-fields(-pro)/`.
- `acf-json/` in the theme (field groups versioned as JSON — great, it is the right
  place).
- `get_field()`, `the_field()`, `have_rows()` in the PHP templates.
- ACF blocks: `acf_register_block_type`, templates in a per-block `template.php`.

Implications:

- Fields can be defined via the UI (DB) or via `acf-json`/PHP. If there is an
  `acf-json/`, field changes should go through it to be versioned.
- Where the field appears on the front end: search for `get_field('name')` in the
  templates.

## Page builders (non-Elementor)

- **WPBakery (Visual Composer)**: `[vc_row]` shortcodes, `js_composer` plugin.
- **Divi**: `Divi`/`et_builder` theme/plugin, `[et_pb_*]` shortcodes.
- **Bricks**: `bricks` theme, data in `_bricks_page_content_2` in the DB.
- **Oxygen**: `oxygen` plugin, `ct_builder_shortcodes` meta, usually disables
  the theme — caution, the normal PHP template may not be in use.
- **Beaver Builder**: `bb-plugin`, `_fl_builder_data` meta.

For all of them: the layout lives in the builder/DB. Edit it in the builder; custom
code via hooks in the child theme or the builder's own additional CSS.

## Classic theme (PHP templates)

Signals:

- Classic hierarchy: `index.php`, `single.php`, `page.php`, `header.php`,
  `footer.php`, `functions.php`, `template-parts/`.
- Little or no sign of a builder/blocks.

Implications:

- Here editing is indeed direct in the (child) theme's PHP/CSS/JS. It is the
  simplest case to map: the template that renders the page generally follows the
  WP hierarchy.

## Headless / decoupled

Signals:

- A separate frontend (Next.js, Nuxt, etc.) consuming WP via REST (`/wp-json`) or
  WPGraphQL (`wp-content/plugins/wp-graphql/`).
- The site folder may be just the frontend, with WP elsewhere.

Implications:

- A visual change is probably in the frontend JS, not in WP. Confirm where the
  code that renders what the task describes lives.

## Asset build

Look at how the CSS/JS is generated, because editing the compiled output is wrong:

- `package.json` (`build`/`dev` scripts), `webpack.config.js`, `vite.config.*`,
  `gulpfile.js`, `tailwind.config.*`, `.nvmrc`.
- `composer.json` → PHP dependencies / autoload.
- `src/` folders (source) vs `build/`/`dist/`/`assets/` (compiled).

If there is a build, the plan should point to the **source file** and mention the
rebuild step, not the compiled file.

## Quick exit checklist

By the end, you should be able to answer:

1. What is the active theme and is there a child theme?
2. Where does the content of the page in question come from: builder (which one?), blocks, ACF, or PHP?
3. Where does this project's custom logic/styling live?
4. Is there an asset build step?
