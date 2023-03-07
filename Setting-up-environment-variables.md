In order to get up and running, you'll need to set up your environment variables. You can use the `export VARIABLE_NAME=...` command or save them into your `.env` file. The `.env.example` and `client/.env.example` files are also available as a template.

# General variables

Variable name | Required by web server | Required by front-end client | Required by database seeder | Description
--- | --- | --- | --- | ---
`MONGO_URL` | ✅ | ❌ | ✅ | Connection string for [MongoDB](https://www.mongodb.com/docs/manual/reference/connection-string/)
`AWS_BUCKET_NAME` | ✅ | ❌ | ❌ | Bucket name for Amazon Web Services S3
`AWS_ACCESS_KEY_ID` | ✅ | ❌ | ❌ | Access key ID for Amazon Web Services IAM
`AWS_SECRET_ACCESS_KEY` | ✅ | ❌ | ❌ | Secret access key for Amazon Web Services IAM
`SANITY_STUDIO_API_PROJECT_ID` | ✅ | ❌ | ✅ | [Sanity Studio](https://sanity.io/manage) project identifier
`REACT_APP_MAPBOX_LIGHT_STYLE_URL` | ❌ | ✅ | ❌ | Mapbox light mode style URL formatted as `mapbox://styles/user/.../`
`REACT_APP_MAPBOX_DARK_STYLE_URL` | ❌ | ✅ | ❌ | Mapbox dark mode style URL formatted as `mapbox://styles/user/.../`
`RECAT_APP_MAPBOX_PUBLIC_ACCESS_TOKEN` | ❌ | ✅ | ❌ | Publicly scoped [Mapbox access token](https://account.mapbox.com/access-tokens/) for style embeds
`FAST_REFRESH` | ❌ | ✅ | ❌ | On development machines, this must always be set to `false`, due to bugs with React module interoperability

# Agency-specific variables

Variable name | Required by web server | Required by front-end client | Required by database seeder | Description
--- | --- | --- | --- | ---
`TRIMET_APP_ID` | ✅ | ❌ | ❌ | TriMet app ID for alerts, [registration required](https://developer.trimet.org/appid/registration/)