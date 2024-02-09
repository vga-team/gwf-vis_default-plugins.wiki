The `GWF Vis default plugins` provides a set of plugins to create VGA visualization within GWF Vis scope. 

# Usage
Currently, the recommended way of using these plugins is through [VGA Python Helper](https://github.com/vga-team/py-lib/wiki) and [GWF Vis Python Helper](https://github.com/vga-team/gwf-vis_lib/wiki). 

# Plugins
## SQLite local data provider
It is a data provider and itself has no props to be configured.

## gwfvisdb data provider
It is a data provider and itself has no props to be configured. It requires to have [SQLite local data provider](#sqlite-local-data-provider) loaded.  
Assume a `gwfvisdb` file is hosted at `https://my.domain/my-data.gwfvisdb`, the data source of `"gwfvisdb:https://my.domain/my-data.gwfvisdb"` would be processed with this data provider. If the local file access is enabled for the vis host, then a data source of `"gwfvisdb:file:path/to/my-data.gwfvisdb"` can be used for a file located at `path/to/my-data.gwfvisdb` relating to the selected root directory.

## Test data fetcher
This is an internal used plugin. Do not use it.

## Tile layer
It generates a tile layer to the map. 
Props:
* `displayName` - `string` - The display name would be used as the layer control label.
* `type` - `"base-layer" | "overlay"` - In the layer control, only one base layer can be selected at the same time, but multiple overlays can be selected at the same time.
* `active` - `boolean` - Whether the layer is active in the layer control.
* `urlTemplate` - `string` - The url template to load the tiles.
* `options` - `leaflet.TileLayerOptions` - The leaflet tile layer options.

## GeoJSON layer
It generates a GeoJSON layer to the map. Unless only the `geojson` prop is used for displaying the layer, it requires to have [gwfvisdb data provider](#gwfvisdb-data-provider) loaded.
Props:
* `displayName` - `string` - The display name would be used as the layer control label.
* `type` - `"base-layer" | "overlay"` - In the layer control, only one base layer can be selected at the same time, but multiple overlays can be selected at the same time.
* `active` - `boolean` - Whether the layer is active in the layer control.
* `options` - `leaflet.GeoJSONOptions` - The leaflet GeoJSON layer options.
* `dataFrom` - `{
  dataSource?: string;
  variableName?: string;
  dimensionValueDict?: { [dimension: string]: number };
}` - Specify which data is used.
* `colorScheme` - `{
    [dataSource: string]: { [variable: string]: ColorSchemeDefinition };
  }` - Specify the color scheme.
* `pointMode` - `"pushpin" | "circle"` - Specify the way to display the points.
* `pointSize` - `"number"` - If `pointMode` is `"circle"`, it specifies the size of the circle.
* `geojson` - `GeoJsonObject | GeoJsonObject[] | string` - Manually set GeoJSON object.

## Contour layer
It generates a contour layer to the map. It requires to have [gwfvisdb data provider](#gwfvisdb-data-provider) loaded.
Props:
* `displayName` - `string` - The display name would be used as the layer control label.
* `type` - `"base-layer" | "overlay"` - In the layer control, only one base layer can be selected at the same time, but multiple overlays can be selected at the same time.
* `active` - `boolean` - Whether the layer is active in the layer control.
* `options` - `leaflet.GeoJSONOptions` - The leaflet GeoJSON layer options.
* `dataFrom` - `{
  dataSource?: string;
  variableName?: string;
  dimensionValueDict?: { [dimension: string]: number };
}` - Specify which data is used.
* `colorScheme` - `{
    [dataSource: string]: { [variable: string]: ColorSchemeDefinition };
  }` - Specify the color scheme.
* `thresholds` - `number | number[]` - Specify the thresholds. 

## Legend
It creates a legend. It requires to have [gwfvisdb data provider](#gwfvisdb-data-provider) loaded.
Props:
* `header` - `string` - The displayed header.
* `dataFrom` - `{
  dataSource?: string;
  variableName?: string;
  dimensionValueDict?: { [dimension: string]: number };
}` - Specify which data is used.
* `colorScheme` - `{
    [dataSource: string]: { [variable: string]: ColorSchemeDefinition };
  }` - Specify the color scheme.

## Data control
It controls which data source, variable, and dimension combination to be selected globally. It requires to have [gwfvisdb data provider](#gwfvisdb-data-provider) loaded.
Props:
* `header` - `string` - The displayed header.
* `dataSources` - `string[]` - An array of data source strings.
* `dataSourceDict` - `{ [name: string]: string }` - A dict that maps displayed names and data source strings.

## Metadata
It displays the metadata of the selected location. It requires to have [gwfvisdb data provider](#gwfvisdb-data-provider) loaded.
There is no configurable prop.

## Markdown
It presents markdown content.
Props:
* `header` - `string` - The displayed header.
* `markdownUrl` - `string` - The URL pointing to the markdown.

## Location pins
It provides the ability to pin locations.
There is no configurable prop.

## Line chart
It displays a line chart for the data.
Props:
* `header` - `string` - The displayed header.
* `dataFor` - `{
  dataSource: string;
  dimensionName: string;
} & ({
  variableName: string;
  locationIds?: number[];
} | {
  locationId?: number;
  variableNames?: string[];
})` - Specify which data is displayed for.
* `locationLabelKey` - `string` - If specified, the location labels in the line chart would be picked from the location's metadata with the `locationLabelKey`.

# Color Scheme
See [[here|Color Scheme]].