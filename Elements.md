Built-in elements provided by `shrimple`:

### `<$foreach>`

```html
<$foreach $POST in dir=posts>
    <div class=post>
        <a href=$POST>Post $index</a>
    </div>
</$foreach>
```

Iterates a directory and expands to its children for every encountered file.<br />
On every iteration sets the variable `index` to the number of the current iteration, starting from 0

**Parameters (exactly in the specified order):**
- `$VAR_NAME`: The variable which will have the path to the file on the current step of the iteration.
- `in`: Just a separator for more readability.
- `dir=<path>`: `path` is the directory to be iterated over.

**Children:** required


### `<$lua>`

```html
<$lua>os.date("compiled at %c")</$lua>
```

An alternative syntax for `$()`, evaluates the Lua code in its children.

**Parameters:** none <br />
**Children:** required <br />

### `<$ref>`
Manually register an asset & assign the path to it (unchanged) to a Lua variable.<br />
Keep in mind that if the asset is mentioned in an HTML element's attribute, this is unnecessary.

**Parameters:**
- `$VAR_NAME=path`: Register `path` as an asset and assign `path` to the variable `VAR_NAME`. `path` must resolve to the path to a local file.
- `raw`: Enforce that the asset is _not_ processed as a template file. Mutually exclusive with `processed`.
- `processed`: Enforce that the asset is processed as a template file. Mutually exclusive with `raw`.

If neither `raw` nor `processed` are specified, processing mode of the asset is the determined by its file extension. See the "Assets" section for more information on this. <br />

**Children: none**
