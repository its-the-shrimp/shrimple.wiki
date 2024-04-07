Built-in elements provided by `shrimple`:
### `<$lua>`
An alternative syntax for `$()`, evaluates the Lua code in its children.<br />
**Parameters:** none <br />
**Children:** required <br />

### `<$ref>`
Manually register an asset & assign the path to it (unchanged) to a Lua variable.<br />
Keep in mind that if the asset is mentioned in an HTML element's attribute, this is unnecessary.<br/>
**Parameters:**
- `$VAR_NAME=path`: Register `path` as an asset and assign `path` to the variable `VAR_NAME`. `path` must resolve to the path to a local file.
- `raw`: Enforce that the asset is _not_ processed as a template file. Mutually exclusive with `processed`.
- `processed`: Enforce that the asset is processed as a template file. Mutually exclusive with `raw`.
If neither `raw` nor `processed` are specified, processing mode of the asset is the determined by its file extension. See the "Assets" section for more information on this. <br />

**Children: none**
    