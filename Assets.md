In an invocation of `shrimple`:
```console
shrimple -o dist index.html
```
`index.html` is _the root_, and `dist` is the _output directory_. <br />

Assets are files stored alongside the website root that'll be copied into the output directory along with it, with optional template expansion applied.
`shrimple` registers assets automatically, by detecting attributes that are known to reference other files, i.e. `img`'s `src` attribute, `link`'s `href` attribute, etc. Such attributes are called ref(erence) attributes; Find the full list of them below.

Whether assets are processed as template files is determined by their file extension; by default, the file extensions processed by `shrimple` by default are:
- `.html`
- `.css`
- `.svg`

Files with any other file extension will have a hard link to them put into the output directory and thus won't be processed. <br />
To add a file extension to the list of file extensions that'll prompt template expansion, a `$registerProcessedExt` element can be used:
```html
<$registerProcessedExt js />
```

To explicitly specify an asset, a `$ref` element can be used:
```html
<$ref $SHRIMP=shrimp.png />
```
By default, it'll be formatted according to the rule above; to force template expansion, provide a `processed` attribute to the element:
```html
<$ref processed $SHRIMP=shrimp.png />
```
Likewise, to forbid template expansion in the asset, provide a `raw` attribute:
```html
<$ref raw $SHRIMP=shrimp.png />
```

All 3 examples will register `shrimp.png` (relative to the specified root) as an asset and create a variable `SHRIMP` with the value `shrimp.png`

### Reference attributes
- `<a>`, `<image>`, `<link>`, `<use>` - `href`
- `<img>`, `<script>` - `src`

### Caching remote assets
Remote assets are assets that live outside of the current machine, i.e. on a website. `shrimple` supports caching such assets, so that after compilation they'll essentially become local assets, i.e. files that live alongside the root. <br />
By default, if an asset path begins with a scheme (e.g. `http://`, `https://`, etc.), the asset will be ignored & the attribute value won't have any special treatment.

To cache a remote asset provided to a reference attribute, put a `$cached` attribute before it, like so:
```html
<img $cached src="https://raw.githubusercontent.com/schvv31n/shrimple/master/static/shrimple.jpg" />
```
This will compile to roughly something like the following:
```html
<img src="/cached/#.jpg" />
```
where `#` is a meaningless implementation-defined number.

To cache a remote asset explicitly registered with `$ref`, put a `cached` attribute alongside it, like so:
```html
<$ref cached $SHRIMP="https://raw.githubusercontent.com/schvv31n/shrimple/master/static/shrimple.jpg" />
```
This will cache the content at the URL and assign to the variable `SHRIMP` a filename in the form of `/cached/#.jpg`, where the `#` is, yet again, a meaningless implementation-defined number.