In an invocation of `shrimple`:
```console
shrimple -o dist index.html
```
`index.html` is _the root_, and `dist` is the _output directory_. <br />

Assets are files associated with the root that'll be copied into the output directory along with it, with optional template expansion applied.
`shrimple` registers assets automatically, by detecting attributes that are known to reference other files, i.e. `img`'s `src` attribute, `link`'s `href` attribute, etc. Such attributes are called ref(erence) attributes; full list of them at the end of the page
Whether assets are processed as template files is determined by their file extension, right now the file extensions processed by `shrimple` by default are:
- `.html`
- `.css`

Files with any other file extension will have a hard link to them put into the output directory. <br />
To explicitly specify an asset, a `$ref` element can be used:
```html
<$ref $SHRIMP=shrimp.png />
```
This will register `shrimp.png` (relative to the specified root) as an asset and create a variable `SHRIMP` with a value `shrimp.png`

### Reference attributes
- `<a>`, `<image>`, `<link>` - `href`
- `<img>` - `src`