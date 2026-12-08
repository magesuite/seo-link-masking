# MageSuite_SeoLinkMasking

## Overview

- Module: `MageSuite_SeoLinkMasking`
- Namespace: `MageSuite\SeoLinkMasking`
- Package: `creativestyle/magesuite-seo-link-masking`
- GitLab repo: `magesuite/seo-link-masking`
- Project: reusable MageSuite module
- Depends on:
  - `Smile_ElasticsuiteCatalog`: filterable attribute collection per category, attribute filter renderer and its JS component, category filter items on search
  - `MageSuite_ServerSideSwatches`: its swatch renderer template is replaced by this module's copy (sequence makes this module's `di.xml` argument win)
  - `MageSuite_SeoMetaRobots`: sequenced so this module's robots observer runs after `InjectMetaRobotsTag` and overrides it
  - `MageSuite_Opengraph` (not declared): `DataProviders/CategoryUrl.php` extends `MageSuite\Opengraph\DataProviders\TagProvider`
  - `MageSuite_SeoHreflang` (not declared): plugin target `MageSuite\SeoHreflang\ViewModel\Hreflang`
  - `Magento_Swatches`, `Magento_UrlRewrite`, `Magento_Catalog`, `Magento_Theme`
- Admin config: MageSuite tab, section `seo`, group `link_masking`
- ACL: `MageSuite_SeoLinkMasking::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Hides layered navigation filter links from search engines by rendering them as POST forms (`data-post` to `linkmasking/filter/redirect`) instead of crawlable `href`s, with a global default and a per-category, per-attribute masking switch, optionally as anchorless buttons. Optionally rewrites filter URLs into short path segments that carry only option values (`/category/blue/xs`) via its own router, including UTF-friendly transliteration, multiselect separators, excluded attributes and store-switch translation of the values. Sets `NOINDEX,FOLLOW` on category pages with masked filters selected, can mask category filter links on the search result page, and keeps canonical, og:url, hreflang and pager URLs consistent with short filter URLs. Shows an admin warning when filter option labels repeat across attributes, which breaks short URLs.

## Features

### 1. Filter link masking (PRG)

- Why: filter combinations must not be crawled; links stay usable for visitors through a POST-redirect-GET
- Entry:
  - `Plugin/Catalog/Model/Layer/Filter/AbstractFilter/IsLinkMaskingEnabled.php`, around `getData('is_link_masking_enabled')` on `Magento\Catalog\Model\Layer\Filter\AbstractFilter`, `etc/frontend/di.xml`
  - `Plugin/Smile/ElasticsuiteCatalog/Block/Navigation/Renderer/Attribute/AddLinkMaskingToFilterData.php`, after `getJsLayout`, frontend: wraps every item URL into PostHelper JSON
  - `Plugin/Swatches/Block/LayeredNavigation/RenderLayered/AddLinkMaskingToSwatchData.php` (frontend) + template `view/frontend/templates/product/layered/renderer.phtml` and view model `ViewModel/LayeredNavigation/RenderLayered.php`, set as `RenderLayered` `data` arguments in global `etc/di.xml`
  - `view/frontend/web/template/attribute-filter.html` via the `Smile_ElasticsuiteCatalog/js/attribute-filter` mixin `view/frontend/web/js/attribute-filter-ext.js`
  - `Controller/Filter/Redirect.php` (`linkmasking/filter/redirect`, POST only), redirects to param `url`
- Config: `seo/link_masking/is_enabled` (default `0`), `default_masking_state` (`0` = demasked), `only_one_filter_demasked` (`0`)
- Logic:
  - masking state per attribute: `only_one_filter_demasked` + any filter selected → masked; else category's `seo_link_masking[attribute_id]`; else `default_masking_state` (`Helper/Filter.php::isFilterMasked`)
  - on search result, brand index and search-context ajax filter calls the store root category supplies the per-attribute state (`Helper/Category.php`, P2G-2845)
  - Redirect answers 404 JSON when `url` is empty or not own origin (`HostChecker`, MGS-5653)
- Gotchas:
  - the renderer template is a copy of the ServerSideSwatches template; keep them in sync
  - items loaded by the filter search ajax carry plain URLs; the JS mixin reuses the first server-rendered post data JSON as template and replaces only `data.url` (MGS-5876)
  - `Plugin/Magento/Framework/Session/SessionStartChecker/DisableSessionUrls.php` (global, sortOrder 20) disables session start for paths containing `linkmasking/filter/redirect` and sets `ajax=1` for persistent login (KRG-3420, TTFB); the path list is a `di.xml` argument

### 2. Anchorless masked links (IPET-3203)

- Why: even `<a href="#" data-post>` shows a hover URL and is seen by crawlers
- Config: `seo/link_masking/anchorless_filter_links`, default `0`; effective only with `is_enabled`
- Logic:
  - masked items render as `<button type="button" class="filter-link-mask" data-post>` in the attribute KO template, swatch renderer and search category template; disabled keeps the legacy anchor

### 3. Per-category masking state

- Entry:
  - EAV category attribute `seo_link_masking` (text, global, group "Search Engine Optimization"), created by legacy `Setup/UpgradeData.php` (setup_version 1.0.1)
  - `view/adminhtml/ui_component/category_form.xml`, dynamic rows (filter label + "Is Masked" toggle)
  - `Plugin/Catalog/Model/Category/DataProvider/AddFilterableAttributes.php`, around `getMeta`/`getData`, `etc/adminhtml/di.xml`: fills rows from `Service/FilterableAttributesProvider.php`, hides the field when masking is off or on new categories
  - `Plugin/Catalog/Model/Category/AddLinkMaskingToCategory.php`, before `save` / after `load` on `Magento\Catalog\Model\Category`, global
- DB: `catalog_category_entity_text` value JSON `{attribute_id: bool}` via `Service/LinkMaskingAttributeParser.php`
- Gotchas:
  - after load the attribute is an array, not a string; code reading the raw value must expect both
  - `FilterableAttributesProvider::getList()` caches per category+store (24 h, tags: category identities); it is also used by `magesuite-seo-category-metatag-generation` (`Model/Directive/Directives/Filter/Values.php`)

### 4. Short filter URLs

- Why: SEO-friendly filter URLs without attribute codes (`/category/blue/xs` instead of `?color=blue&size=xs`)
- Entry:
  - `Controller/Router.php`, `RouterList` item `short_filter_url`, sortOrder 15, frontend; ignores `catalog/category/view/*`
  - `Plugin/Catalog/Model/Layer/Filter/Item/AdjustFilterItemUrl.php`, around `getUrl`/`getRemoveUrl` on `Magento\Catalog\Model\Layer\Filter\Item`, frontend; builds URLs with `Service/FilterItemUrlProcessor.php`
  - `Model/FilterParametersProcessor.php` (segments → query params), `Service/UrlRewriteFinder.php` (longest matching category rewrite, or search / brand page)
- Config: `is_short_filter_url_enabled` (`0`), `space_replacement_character` (`+`), `multiselect_option_separator` (`--`), `is_utf_friendly_mode_enabled` (no default), `excluded_characters` (no default), `excluded_attribute_codes` (no default, store scope)
- Logic:
  - router strips the rewrite path, maps each remaining segment to an option of a filterable select/multiselect/swatch attribute; any unknown segment → router gives up (404 or other routers)
  - matched params go into `$request->setQueryValue()` and the remainder is stored in registry `link_masking_parameters` (reused by og:url, hreflang)
  - repeated segments of the same attribute are merged into one flat value list (KRG-3640)
  - only `select`, `multiselect`, swatch attributes are shortened; price, category (`cat`) etc. stay query params
  - option map (`Service/FilterableAttributeOptionsProvider.php`) is cached per store and excluded-attribute set, 24 h, tags `eav` + `filter_attribute_options`
- Gotchas:
  - options are keyed by lowercased, urlencoded label: the same label in two attributes collides and the last attribute wins, so products become unreachable (see feature 5)
  - excluded attributes keep `?code=value` (MIC-1200, colliding color values)
  - after editing attribute option labels, clean the option cache (config button, feature 5) or filters stop matching
  - the router unregisters the registry key on the second match pass after forwarding; a rewrite with redirect type is not forwarded

### 5. Duplicated options warning (KRG-2347)

- Why: duplicated option labels across filterable attributes break short filter URLs
- Entry: `Model/System/Message/NotificationAboutDuplicatedOptions.php` in `MessageList` (`etc/adminhtml/di.xml`), `Service/DuplicatedOptionsNotifier.php`
- Config: `is_displaying_warning_about_duplicated_options_enabled` (`1`, default scope only), `cache_length_for_warning_about_duplicated_options` (`10800` s)
- Logic:
  - shown only with `is_enabled` + `is_short_filter_url_enabled` + the warning flag
- Gotchas:
  - the check ignores `excluded_attribute_codes`, so excluded attributes can still trigger the warning
  - config button `Block/Adminhtml/System/Config/CleanAttributeOptionsCacheButton.php` calls `Controller/Adminhtml/Attribute/CleanCache.php` (`linkmasking/attribute/cleanCache`, GET) which removes the option cache of every store

### 6. Robots tag for masked filters

- Entry: `Observer/UpdateMetaRobotsTag.php` on `layout_generate_blocks_before`, frontend, logic in `Service/MetaRobotsTag/FilterStateValidator.php`
- Logic:
  - only `catalog_category_view`: sets `NOINDEX,FOLLOW` when a selected filter is masked, or with `only_one_filter_demasked` when one filter has several values or more than one filter is selected
- Gotchas:
  - overrides the value of `MageSuite_SeoMetaRobots` because it runs later (module sequence)

### 7. Category filter masking on search page (IPET-2213)

- Why: search result pages and the pages they link to must not be crawled
- Entry: `view/frontend/layout/catalogsearch_result_index.xml` sets template `layer/filter/default.phtml` + `ViewModel/Category.php` on `catalogsearch.navigation.renderer.category`; `AdjustFilterItemUrl::adjustCategoryFilterUrl()` returns post data JSON for `cat` items
- Config: `mask_category_url_on_search_page`, default `0`

### 8. URLs that must follow short filter URLs

- Canonical: `Plugin/Catalog/Block/Category/View/AddFilterParamsToCanonicalLink.php`, around `addRemotePageAsset` on `Magento\Framework\View\Page\Config`, frontend, sortOrder 10; on `catalog_category_view` replaces the canonical with current URL without query (filter path kept); config `enable_filter_params_in_canonical` (`0`, shown only with short URLs, but not checked against it in code)
- og:url: `DataProviders/CategoryUrl.php` in `MageSuite\Opengraph\Service\TagsCollector` `category` providers, sortOrder 40, global; appends the registry filter path
- hreflang: `Plugin/SeoHreflang/Block/Hreflang/UpdateHreflangUrl.php`, around `addQueryToUrl`, global; appends the filter path (rebuilt from query values in UTF-friendly mode)
- Pager: `Plugin/Theme/Block/Html/AddLinkMaskingToPager.php`, around `getPagerUrl`, frontend; on category pages with masking enabled builds page links from the current URI so the filter path survives, `p=1` is dropped

### 9. Store switcher (IPET-3626)

- Entry: `Model/StoreSwitcher/RewriteUrl.php` in `Magento\Store\Model\StoreSwitcher` `storeSwitchers`, global
- Logic:
  - when the redirect URL has no rewrite in the target store, finds the source category rewrite, takes the target store's request path for the same target path and translates option labels via option IDs (`FilterableAttributeOptionsProvider::rewriteOption`)
  - multi-option values are re-joined with the multiselect separator

## Known inaccuracies

- `etc/db_schema.xml` index `referenceId` is `URL_REWRITE_ENTITY_TYPE_ID`, `etc/db_schema_whitelist.json` lists `URL_REWRITE_ENTITY_ID_ENTITY_TYPE`
- `etc/config.xml` has no defaults for `is_utf_friendly_mode_enabled`, `excluded_characters`, `excluded_attribute_codes`
- `composer.json` requires only `magesuite-seo-meta-robots`; Opengraph, Elasticsuite and ServerSideSwatches are hard code dependencies; `module.xml` does not sequence `MageSuite_Opengraph` or `MageSuite_SeoHreflang`
- `etc/changelog.xml` ends at 1.6.19; later features (anchorless links, excluded attributes, store switcher, session) are missing
- commit d6014b9 is from a branch named after MGS-5886, an unrelated ticket; the change is MGS-5876
- README only links to a Confluence page

## Tests

- `Test/Integration/`: router (values, space replacement, excluded characters, multiselect, slash, repeated filters), Redirect controller (GET 404, missing/external URL), `IsLinkMaskingEnabled` (default/category/root category on search and ajax), `AdjustFilterItemUrl`, `FilterItemUrlProcessor` (category, search, brand, ajax), robots observer, store switcher, duplicated options notifier and escaping of the notification, category attribute load
- `Test/Unit/Service/FiltrableAttributeUtfFriendlyConverterTest.php`
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-seo-link-masking/Test/` (run as in `mgs-cli`)
- Not covered: canonical, og:url, hreflang and pager plugins, anchorless rendering, the JS mixin, `DisableSessionUrls`, admin category form plugin
