# duet-ui

Small, dependency-free UI views for chat widgets that may load scripts from a public CDN.

- `duet-bulk.js`: a bulk decision view (approve / hold / reject per item, per-item comments, an overall note, a live tally).
- `duet-ui.js`: read-only report views: `answer`, `progress`, `steps`, `org`.

## Pin the version

Load a file by commit SHA with its `integrity` hash. A tag such as `@v1.1.0` also works, but a commit SHA cannot be moved.

```
https://cdn.jsdelivr.net/gh/group-projects-jp/duet-ui@<commit-sha>/duet-bulk.js
  sha384-LGb9EBSljX8oGPEayWN9Gb9g+VzgEWcdH8pEqRn3cJalSGWltD68C6WV0cwXyIcd
https://cdn.jsdelivr.net/gh/group-projects-jp/duet-ui@<commit-sha>/duet-ui.js
  sha384-JjIyb6a+RFI/z4vPx1K2wCNDBrs/AsGJoY2lOcYq3G/sedYLCVBMLjCVjHPHpyzS
```

## Bulk decisions

```html
<div id="app"></div>
<script>
const D = { title: "Decisions", batch: "example-001", items: [
  { id: "A", t: "Example item", rec: "a", what: "...", why: "...", cost: "...", risk: "...", cond: "..." }
]};
const s = document.createElement("script");
s.src = "https://cdn.jsdelivr.net/gh/group-projects-jp/duet-ui@<commit-sha>/duet-bulk.js";
s.integrity = "sha384-LGb9EBSljX8oGPEayWN9Gb9g+VzgEWcdH8pEqRn3cJalSGWltD68C6WV0cwXyIcd";
s.crossOrigin = "anonymous";
s.onload = () => DuetBulk.mount(document.getElementById("app"), D, (text, result) => { /* hand the result to the host */ });
s.onerror = () => { document.getElementById("app").textContent = "The view could not be loaded."; };
document.head.appendChild(s);
</script>
```

Item `id` values must be unique and non-empty. `rec` is the recommended choice: `a` approve, `h` hold, `r` reject. Every item starts on hold.

## Report views

```html
<div id="app"></div>
<script>
const D = { title: "Example", lead: "...", facts: [["clock", "Due", "Friday"]], next: ["..."] };
const s = document.createElement("script");
s.src = "https://cdn.jsdelivr.net/gh/group-projects-jp/duet-ui@<commit-sha>/duet-ui.js";
s.integrity = "sha384-JjIyb6a+RFI/z4vPx1K2wCNDBrs/AsGJoY2lOcYq3G/sedYLCVBMLjCVjHPHpyzS";
s.crossOrigin = "anonymous";
s.onload = () => DuetUI.mount(document.getElementById("app"), "answer", D);
s.onerror = () => { document.getElementById("app").textContent = "The view could not be loaded."; };
document.head.appendChild(s);
</script>
```

`DuetUI.mount(element, kind, data)` draws the view into `element` and returns its container. It throws on an unknown `kind`. Mounting again into the same element replaces the earlier view. `DuetUI.version` and `DuetUI.kinds` tell you what the loaded file offers.

Data shapes (arrays are positional; entries that are not arrays are skipped):

- `answer`: `title`, `lead`, `facts: [[icon, label, value]]`, `next: [text]`, `sample`
- `progress`: `title`, `asof`, `kpi: [[label, value, status]]`, `rows: [[name, percent, status]]`, `week: [[label, count]]`, `weekTitle`, `sample`
- `steps`: `title`, `asof`, `steps: [[name, when, status, [tasks], condition]]`, `foot`
- `org`: `title`, `nodes: [[id, name, role, icon, row, column, status]]`, `edges: [[from, to, label]]`, `foot`

`status` is one of `done`, `run`, `wait`, `fail`, `hold`, `todo` (an `s-` prefix is also accepted in `org`). A missing or unknown status shows as not started. `percent` is clamped to 0 to 100. In `org`, `row` is a grid row number and `column` is a CSS grid-column on a 6-column grid, such as `"3/5"`; only digits, `/` and spaces are kept. `sample: true` adds a small "sample data" note.

`icon` is a name from the built-in set of Lucide icons (lucide-static 1.87.0); unknown names show a plain circle. The built-in names are: `arrow-right`, `banknote`, `bell`, `book-open`, `bot`, `briefcase`, `building-2`, `calendar`, `chart-bar`, `chart-line`, `chart-no-axes-combined`, `check`, `circle`, `circle-alert`, `circle-check`, `circle-dashed`, `circle-pause`, `circle-x`, `clock`, `cloud`, `code`, `cpu`, `crown`, `database`, `file-text`, `flag`, `folder`, `git-branch`, `git-pull-request`, `globe`, `graduation-cap`, `hammer`, `heart`, `home`, `info`, `key`, `layout-dashboard`, `lightbulb`, `link`, `list-checks`, `loader-circle`, `lock`, `mail`, `message-square`, `minus`, `network`, `package`, `plus`, `receipt`, `search`, `send`, `server`, `settings`, `shield`, `shield-check`, `shopping-cart`, `star`, `target`, `terminal`, `triangle-alert`, `truck`, `user`, `user-round`, `users`, `wallet`, `workflow`, `wrench`, `x`.

The `progress` view draws its weekly chart only if the page has already loaded Chart.js (`window.Chart`); load it pinned with its own `integrity` hash, or leave it out.

## Security

- The scripts make no network requests and use no storage. Icons are inlined.
- All data passed in is escaped before it is shown.
- The bulk view hands its result only to the callback you pass to `mount`. The report views send nothing.
- Always load a fixed version with its `integrity` hash, so a changed file is refused by the browser.
- Load the `.js` files exactly. Do not request `.min.js`: the CDN would minify it and the hash would no longer match.
- Each script injects one `<style>` element and uses inline `style` attributes, so a page with a Content Security Policy must allow inline styles (`style-src 'unsafe-inline'`, or `style-src-elem` and `style-src-attr`).

## License

MIT. Icons from Lucide (ISC).
