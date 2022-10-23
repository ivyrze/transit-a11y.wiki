# Available flags

```
node seeder/seeder.js [FLAGS]
```

- `--export-local`: Exports the GeoJSON-LD to the project root in lieu of uploading
- `--skip-geojson`: Skips the export and Mapbox upload step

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
`vehicle` | `number` | [GTFS vehicle type](https://developers.google.com/transit/gtfs/reference#routestxt) to filter by
`stations` | `boolean` | Whether or not the dataset uses stations instead of stops
`transformations` | `Array<Transformation>?` | Transformations to be applied to this agency's dataset

**Transformation object**
Key | Type | Description
-|-|-
`source` | `string` | GTFS table and column to be transformed, separated by a period
`type` | `string` | Transformation type – available options are `remove\|parenthesis`
`target` | `string?` | Used by `remove`, specifies the substring to be removed