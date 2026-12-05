# duet-bulk

A small, dependency-free bulk decision UI (approve / hold / reject per item, per-item comments, an overall note, a live tally) for chat widgets that may load scripts from a public CDN.

## Use

```html
<div id="app"></div>
<script>
const D = { title: "Decisions", batch: "example-001", items: [
  { id: "A", t: "Example item", rec: "a", what: "...", why: "...", cost: "...", risk: "...", cond: "..." }
]};
const s = document.createElement("script");
s.src = "https://cdn.jsdelivr.net/gh/group-projects-jp/duet-ui@v1.0.0/duet-bulk.js";
s.integrity = "sha384-LGb9EBSljX8oGPEayWN9Gb9g+VzgEWcdH8pEqRn3cJalSGWltD68C6WV0cwXyIcd";
s.crossOrigin = "anonymous";
s.onload = () => DuetBulk.mount(document.getElementById("app"), D, (text, result) => { /* hand the result to the host */ });
s.onerror = () => { document.getElementById("app").textContent = "The approval view could not be loaded."; };
document.head.appendChild(s);
</script>
```

Item `id` values must be unique and non-empty. `rec` is the recommended choice: `a` approve, `h` hold, `r` reject. Every item starts on hold.

## Security

- The script makes no network requests and uses no storage. Icons are inlined.
- All data passed in is escaped before it is shown.
- The confirm result is handed only to the callback you pass to `mount`.
- Always load a fixed version (a tag or, stronger, a commit SHA) with its `integrity` hash, so a changed file is refused by the browser.
- Load `duet-bulk.js` exactly. Do not request `.min.js`: the CDN would minify it and the hash would no longer match.
- The script injects one `<style>` element; pages whose CSP forbids inline styles cannot use it.
- The callback also receives structured results (`choices[].id`, `choice`, `comment`); prefer them over parsing the text.

## License

MIT. Icons from Lucide (ISC).
