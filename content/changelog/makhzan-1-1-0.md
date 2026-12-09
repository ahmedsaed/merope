---
project: 'makhzan'
version: '1.1.0'
date: 2026-12-09
headline: 'One filter panel on every list, a price sort that really sorts, and a Drones & RC category.'
breaking: false
---

### Added

- A **Drones & RC** category, under Motors & Actuators in Electronics, for the
  parts you build a drone or an RC model from: propellers, ESCs (speed
  controllers), flight controllers and power distribution boards, frames, RC
  transmitters and receivers. Before, these were spread across Modules, Motors
  and Mechanical Parts, or had no category at all. Brushless motors stay in
  Motors and LiPo batteries in Batteries & Chargers. Listings move into it as
  each shop is next checked.
- One more electronics shop in Cairo, its catalogue arriving over its first
  week of checks.

### Changed

- All the filters are in one place: the filter button at the end of the search
  field, its badge counting the filters in use. It opens one panel (a sheet from
  the bottom on a phone): the shop you are searching in, In stock and Checked
  recently, Sold by 2+ shops, the price, and the category. Pick "All departments"
  or a wider place, or untick the shop, to search wider. Nothing changes until you
  press Show results or close the panel, which searches the words in the field
  with the filters together; closing it without changing anything just closes it.
  The filter chips above the results and the "Category, price" side panel are
  gone; the sort and list/grid stay above the results. This works with JavaScript
  off.
- Picking a category works the same on every page that lists products: search,
  departments, categories and shops all have the same category tree in the
  filters panel, with every department, group and category, so you can narrow to
  a whole department or a group too. Its counts are how many of your current
  results each one holds.
- On a phone, a "Bearings · Filters" button at the bottom of every list opens the
  filters, on search and shop pages too. It replaces the Browse button and its
  sheet.
- Searching or filtering on a department, category or shop page stays on that
  page instead of moving you to the search page.
- The category list beside a department page keeps your filters and search when
  you follow its links, and counts what they leave.

### Fixed

- With JavaScript off, a search from the filters panel lands on a short, clean
  address (`?q=relay&in_stock=all`) instead of one carrying every control's raw
  value (`in_stock=true&in_stock=all&min_price=&max_price=`).
- Sorting search results by price, number of shops or last checked now really
  orders them. "Price low first" used to show prices like 230, 23, 25, 53.79, 10,
  15; now results that match every word you typed come first, cheapest first, then
  those matching fewer words, also cheapest first. The same applies to the MCP
  `search_products` tool's sorts. "Best match" order is unchanged.
- A new search keeps where you are. Searching from a category page used to search
  its whole department, and searching from filtered results kept only the query.
  Now the category, department or shop you narrowed to is kept, and the search
  field says so ("Search in Bearings"). In stock, Checked recently, 2+ shops and
  the sort are kept too; a price range you did not just set is not.
- Department and shop pages have one search box, not two.
- The category list in the filters no longer stops at 100 categories.
- The search page's heading names the category you narrowed to.
- The count under a department or category name now matches the products listed
  below it.
