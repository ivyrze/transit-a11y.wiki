# Web server

The API backend is handled by Express. It also acts as a tileset server, serving map vector files for dynamically overlaid visual elements (e.g. route shapes) on the Mapbox map. The site front-end is built with React and has HMR and bundling through Vite/Rollup.

# Database seeder

We use a PostgreSQL database for all of our data storage. This project requires the PostGIS geospatial extension to be installed and enabled.

The database seeder will ingest GTFS feeds and upload the relevant, converted datasets to MongoDB. It will also apply data transformations; for example, removing "MAX station" from the end of every TriMet station name. For individual, one-off adjustments, read about the CMS below.

# Content management system

Sanity Studio hosts data extensions, such as accessibility tags, and one-off overrides. The Sanity content lake is queried by the seeder script and flattened with the GTFS import. So if you make changes in Sanity Studio, you also need to re-run the seeder.