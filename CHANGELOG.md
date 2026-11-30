## Changelog

### 6.0.0

Matomo 6 release. Same reports, settings and parser as 5.0.0.

* Requires Matomo 6 (`>=6.0.0-b1,<7.0.0-b1`) and PHP 8.1 or later, like Matomo 6 itself. No code changes were needed:
  the archiving, report, metric and settings APIs the plugin uses are unchanged in Matomo 6.
* Matomo 5 keeps the 5.x versions (branch `main`); one plugin version cannot support both Matomo majors.

### 5.0.0

First release, for Matomo 5.

* New page Ecommerce > Firearms & Ammo with five reports, also available as dashboard widgets and in the Reporting
  API: product types (firearms, ammunition, other products), brands, firearms by caliber, ammunition by caliber with
  rounds sold and cost per round, and cost per round by ammunition product.
* Metrics: product revenue, quantity, unique purchases, average price, product views, rounds sold, cost per round and
  rounds per box. Only orders are counted, not abandoned carts.
* Website settings: the product field to read (name, SKU, or both) and whether product categories decide the product
  type.
* Product names are read with a bundled copy of the gunsnprices/gunsnprices 0.1.0 parser (293 calibers, models of 50
  firearm brands) plus a list of 126 brands. Runs locally, makes no network requests.
