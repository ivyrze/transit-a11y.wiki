In order to get up and running, you'll need to set up your environment variables. You can use the `export VARIABLE_NAME=...` command or save them into your `.env` file. The `.env.example` file is also available as a template.

# General variables

Variable name | Required by web server | Required by database seeder | Description
--- | --- | --- | ---
`REDIS_URL` | ✅ | ✅ | Connection string formatted as `redis[s]://[username]:password@host:port`. Leave empty for default local server
`MAPBOX_LIGHT_STYLE_URL` | ✅ | ❌ | Mapbox light mode style URL formatted as `mapbox://styles/user/.../`
`MAPBOX_DARK_STYLE_URL` | ✅ | ❌ | Mapbox dark mode style URL formatted as `mapbox://styles/user/.../`
`MAPBOX_PUBLIC_ACCESS_TOKEN` | ✅ | ❌ | Publicly scoped [Mapbox access token](https://account.mapbox.com/access-tokens/) for style embeds
`MAPBOX_ACCESS_TOKEN` | ❌ | ✅ | Privately scoped [Mapbox access token](https://account.mapbox.com/access-tokens/) with `tilesets:write` permission
`MAPBOX_USERNAME` | ❌ | ✅ | Mapbox user account hosting the tilesets
`SANITY_STUDIO_API_PROJECT_ID` | ❌ | ✅ | [Sanity Studio](https://sanity.io/manage) project identifier

# Agency-specific variables

Variable name | Required by web server | Required by database seeder | Description
--- | --- | --- | ---
`TRIMET_APP_ID` | ✅ | ❌ | TriMet app ID for alerts, [registration required](https://developer.trimet.org/appid/registration/)