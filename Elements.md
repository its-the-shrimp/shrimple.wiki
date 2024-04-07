Built-in elements provided by `shrimple`:
### `<$lua>`
An alternative syntax for `$()`, evaluates the Lua code in its children.<br />
**Parameters:** none <br />
**Children:** required <br />
### `<$ref>`
Manually register an asset & assign the path to it (unchanged) to a Lua variable.<br />
Keep in mind that if the asset is mentioned in an HTML element's attribute, this is unnecessary.
**Parameters:**
- `$VAR_NAME=path`: register `path` as an asset and assign `path` to the variable `VAR_NAME`. `path` must resolve to the path to a local file.
- `raw`: enforce 
    