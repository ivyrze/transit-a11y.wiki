# Web server

The webpage front-end is served by Express. It also acts as a tileset server; serving map vector files for dynamically overlaid visual elements (e.g. route shapes) on the Mapbox map.

The server will also periodically poll agency service alert APIs and cache the relevant results in the database.

# Database seeder

We use a persistent Redis database for nearly all of our data storage. The RediSearch extension must also be installed for indexing.

The database seeder will ingest GTFS feeds and upload the relevant, converted datasets to Redis. It will also apply data transformations; for example, removing "MAX station" from the end of every TriMet station name. For individual, one-off adjustments, read about the CMS below.

# Content management system

Sanity Studio hosts data extensions, such as accessibility tags, and one-off overrides. The Sanity content lake is queried by the seeder script and flattened with the GTFS import. So if you make changes in Sanity Studio, you also need to re-run the seeder.