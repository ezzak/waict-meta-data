
| JS/CSS Execution | Type | Coverage Mechanism |
| :---- | :---- | :---- |
| `eval()` and friends | JS | Blocked via removal of [`unsafe-eval`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src#unsafe_eval_expressions) CSP |
| Inline `script`s | JS | Blocked via removal of [`unsafe-inline`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src#unsafe_inline_script) CSP |
| Inline event handlers | JS | Blocked via removal of [`unsafe-inline`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src#unsafe_inline_script) CSP |
| `javascript:` URIs | JS | Blocked via removal of [`unsafe-inline`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src#unsafe_inline_script) CSP |
| External scripts | JS | Hash will always be included in the manifest, verified by CV |
| External scripts (using `dataUrls`) | JS | Hash will always be included in the manifest, verified by CV |
| Dedicated Workers | JS | Init script hash will always be included in the manifest, similar to Inline JS |
| Shared Workers | JS | Init script hash will always be included in the manifest, similar to Inline JS |
| Service Workers | JS | Init script hash will always be included in the manifest, similar to Inline JS. |
| *All Workers:* `import()` (dynamic) and `importScripts` | JS | Covered via `script-src` CSP within Workers, ensures `data:`/`blob:` can’t be imported |
| *All Workers:* `blob:`/`data:` init scripts | JS | Blocked via `worker-src` CSP limitations |
| *All Workers:* `eval()` and friends in Workers | JS | Blocked via removal of [`unsafe-eval`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src#unsafe_eval_expressions) CSP |
| *Dedicated Workers:* Nested Workers | JS | Governed and constrained by CSP |
| Style tags injected by the client / other code (inline styles) | CSS | CV ensures content does not have malicious CSS. It’s not possible to prevent this with CSP because `unsafe-inline` for `style-src` also prevents inline element styling. |
| Link (`rel="stylesheet"`) tags | CSS | Hash will always be included in the manifest, verified by CV |
| Link (`rel="stylesheet"`) tags (using `dataUrls`)  | CSS | Hash will always be included in the manifest, verified by CV |
| [*CSS style attribute*](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/style) | CSS | We currently do not check style attributes, even manually, as they can not contain `@` css rules which are necessary for most CSS exploits. Style attribute values are limited to simple css key/value pairs. |
| [*Constructed CSS Stylesheets*](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleSheet/CSSStyleSheet) | CSS | Constructed CSS can apply to the DOM despite living outside of it, despite not having any usages of this in our codebase CV still manually checks the contents of constructed stylesheets for exploits. |
| MIME Sniffing | CSS/JS | Anti MIME sniffing headers are validated on CSS/JS resources. |
