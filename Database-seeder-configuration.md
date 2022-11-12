# Available flags

```
node seeder/seeder.js [FLAGS]
```

- `--skip-geojson`: Skips updating and uploading the map tiles

# Configuration file

You may also wish to reference `seeder/config.example.json`

**Config root**

Key | Type | Description
-|-|-
`default` | `string` | ID of the agency to be shown by default
`agencies` | `Array<Agency>` | Agencies to be imported by the seeder

**Agency object**
Key | Type | Description
-|-|-
`id` | `string` | Must be unique. For multi-agency sets, agency ID must match GTFS
`path` | `string?` | Path to GTFS zip file, relative to project root
`url` | `string?` | URL where GTFS zip file can be downloaded
`vehicle` | `string` | [GTFS vehicle type](https://developers.google.com/transit/gtfs/reference#routestxt) to filter by – available options are `streetcar\|light-rail\|tram\|subway\|metro\|rail\|bus\|ferry\|cable-tram\|aerial-lift\|funicular\|trolleybus\|monorail`
`stations` | `boolean` | Whether or not the dataset uses stations instead of stops
`transformations` | `Array<Transformation>?` | Transformations to be applied to this agency's dataset

**Transformation object**
Key | Type | Description
-|-|-
`source` | `string` | GTFS table and column to be transformed, separated by a period
`type` | `string` | Transformation type – available options are `override\|coalesce\|remove\|prettify\|recapitalize\|parenthesis`
`target` | `string?` | For `override\|coalesce`, specifies the resultant; for `remove`, specifies the substring to be removed