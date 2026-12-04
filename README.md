# #VANLIFE — Van Rental & Host Management App

A React and React Router web application for browsing camper vans, filtering by van type, inspecting van details with filter-aware back navigation, managing host listings, and handling error/fallback states.

## Features & Routing

* **Public Routes (`Layout`)**: Persistent header (`Header.jsx`) with navigation (`Host`, `About`, `Vans`) and footer (`Footer.jsx`).
  * `/` (`Home.jsx`): Landing page introducing #VANLIFE and linking to van exploration.
  * `/about` (`About.jsx`): Overview of the van-life experience and call to action to explore vans.
  * `/vans` (`Vans.jsx`): Van catalog with query-parameter filtering via `useSearchParams` (`handleFilterChange`), loading state (`Loading...`), and sad-path error handling (`There was an error: {error.message}`).
  * `/vans/:id` (`VanDetail.jsx`): Individual van detail page using `Link` state (`useLocation().state`) to preserve search/filter context when navigating back.
  * `*` (`NotFound.jsx`): Catch-all 404 page with navigation back to `/`.
* **Host Routes (`HostLayout`)**: Nested host routes (`Dashboard.jsx`, `Income.jsx`, `HostVans.jsx`, `Reviews.jsx`, and `HostVanDetail.jsx` with `HostVanInfo.jsx`, `HostVanPricing.jsx`, and `HostVanPhotos.jsx`).

## Project Structure

```text
├── assets/
│   └── images/
│       ├── about-hero.png
│       └── home-hero.png
├── components/
│   ├── Footer.jsx
│   ├── Header.jsx
│   ├── HostLayout.jsx
│   └── Layout.jsx
├── pages/
│   ├── Host/
│   │   ├── Dashboard.jsx
│   │   ├── HostVanDetail.jsx
│   │   ├── HostVanInfo.jsx
│   │   ├── HostVanPhotos.jsx
│   │   ├── HostVanPricing.jsx
│   │   ├── HostVans.jsx
│   │   ├── Income.jsx
│   │   └── Reviews.jsx
│   ├── Vans/
│   │   ├── VanDetail.jsx
│   │   └── Vans.jsx
│   ├── About.jsx
│   ├── Home.jsx
│   └── NotFound.jsx
├── api.js
├── index.css
├── index.html
├── index.jsx
└── server.js
