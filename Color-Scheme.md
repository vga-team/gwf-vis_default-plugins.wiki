# Define a color scheme
The color scheme object is a two-level dictionary, where its first level has key of data source string, its second level has key of variable name, and finally it has value of a color scheme object. If the key `""` is used, it is used as the default value. The key `""` can be used in both levels.
A color scheme object contains following properties:
* `type` - `"sequential"`, `"quantile"`, `"quantize"`, and `"threshold"` - The type of scaling.
* `scheme` - `string | string[]` - It could be an array of color strings or predefined schemes.
* `thresholds` - `number[]` - Only for type `"threshold"`. 
* `reverse` - `boolean` - Optional. If `true`, the order of the colors in the `scheme` would be reversed.

Below is an example:
```js
{
  // This is the default color scheme
  "": {
    "type": "sequential",
    "scheme": ["blue", "red"]
  },
  // This is for the specific data source
  "whatever-data-source": {
    // This is the default color scheme for the data source
    "": { /* ... */ },
    // This is the color scheme for the specific variable
    "whatever-variable": { /* ... */ }
  }
}
```
