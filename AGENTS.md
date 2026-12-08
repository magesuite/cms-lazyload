# MageSuite_CmsLazyload

## Overview

- Module: `MageSuite_CmsLazyload`
- Namespace: `MageSuite\CmsLazyload`
- Package: `creativestyle/magesuite-cms-lazyload`
- GitLab repo: `magesuite/cms-lazyload`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Cms`: `Magento\Cms\Block\Block`, whose output is rewritten
- Admin config: Stores > Configuration > General > Web, group `image_urls_processing` (no own section, no own ACL)
- Config reader: `Helper/Configuration.php`

## Summary

Adds the native `loading="lazy"` attribute to every `<img>` with a `src` in the frontend output of CMS static blocks rendered through `Magento\Cms\Block\Block`, leaving images that already set `loading` untouched. Optionally logs block HTML that cannot be parsed to `var/log/invalid_blocks.log`.

## Features

### 1. Native lazy loading in CMS block HTML

- Why: replaced the former script-based (`data-src`) lazy loading with the native attribute (changelog 1.1.0)
- Entry: `Plugin/Cms/Block/Block/InjectLazyLoadingIntoImages.php`, `afterToHtml` on `Magento\Cms\Block\Block`, `etc/frontend/di.xml`, no sortOrder
- Config: `web/image_urls_processing/lazy_load_images_in_cms_blocks`, default `1` (default scope only)
- Logic:
  - HTML is wrapped in `<html>`, non-ASCII chars converted to numeric entities, parsed with `DOMDocument::loadHTML` (`NOIMPLIED | NODEFDTD | NOERROR`) and serialised back with `saveHTML()`
  - skips `<img>` with empty `src` or any existing `loading` value (e.g. `eager`)
- Gotchas:
  - the whole block is re-serialised by libxml even when it has no images: self-closing tags lose `/`, umlauts come back as named entities (`&uuml;`), malformed markup is "repaired"; compare output, not source, when debugging block HTML
  - `LIBXML_NOERROR` (MGS-5402) is required so HTML5 tags such as `<picture>`/`<source>` do not raise warnings that Magento turns into exceptions
  - only `Magento\Cms\Block\Block` is covered; `Magento\Cms\Block\Widget\Block` (CMS block widget) extends `Template` and CMS page content are not processed
  - escaping `&` before parsing (RK-982) was tried and reverted, because it changed `&` into a full-width ampersand in the output

### 2. Invalid HTML logger (NKD-2879, FZ-543)

- Why: invalid block HTML used to flood `system.log` with base64 dumps
- Entry: virtual logger `Logger/Logger/InvalidBlockLogger.php` + `Logger/Handler/InvalidBlockHandler.php` (`var/log/invalid_blocks.log`, WARNING), injected into the plugin as `logger` in `etc/frontend/di.xml`
- Config: `web/image_urls_processing/lazy_load_images_in_cms_blocks_logger_enabled`, default `1`
- Logic:
  - on an exception from `loadHTML`, logs the base64 of the block HTML and the block ID, then returns the original HTML unchanged
- Gotchas:
  - since `LIBXML_NOERROR` was added, libxml no longer emits warnings, so this branch is practically unreachable and the log stays empty

## Tests

- `Test/Unit/Plugin/Cms/Block/Block/InjectLazyLoadingIntoImagesTest.php` (uses the integration framework's object manager): attribute added, existing `loading` kept, umlauts, multiple images, disabled config
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-cms-lazyload/Test/` (run as in `mgs-cli`)
- Not covered: the logger path

## Known inaccuracies

- the plugin in `etc/frontend/di.xml` has no `sortOrder`
- `i18n/en_US.csv` lacks the logger field label and both comments
