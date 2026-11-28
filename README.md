# fenceless

The reference implementation of **FMD (Fenceless Markdown)**: a plain `key: value` header for Markdown documents, with no YAML, no fence, and every value a string.

```markdown
author: ada
category: notes
date: 2026-08-31
tags: markdown, metadata, parsing

# Title

The body starts here.
```

The header sits at the very top of the document, where YAML frontmatter would go, but without the fence. A blank line ends it, and everything after it is body. To a Markdown parser that has never heard of FMD, the header is an ordinary paragraph.

**Specification:** https://fenceless.lcmaren.com. It covers the rules, why the format exists, and what it is not trying to be.

## Usage

```sh
npm install fenceless
```

```ts
import { parseFmd, stringifyFmd } from 'fenceless';

const { meta, markdown } = parseFmd(document);
//    meta     → { author: 'ada', category: 'notes', date: '2026-08-31', … }
//    markdown → '# Title\n\nThe body starts here.'

const text = stringifyFmd(markdown, meta);
```

```ts
type FmdResult = { meta: Record<string, string>; markdown: string };

function parseFmd(text: string): FmdResult;
function stringifyFmd(markdown: string, meta: Record<string, string>): string;
```

The fields are `meta` / `markdown` rather than gray-matter's `data` / `content`: this is its own format with its own vocabulary. Zero dependencies, no Node or browser APIs. ESM only, with type declarations.

## Behavior

The format rules are in the [specification](https://fenceless.lcmaren.com). What this implementation adds:

- **`parseFmd` never throws.** Malformed input is a document without metadata: `{ meta: {}, markdown: <whole text, trimmed> }`.
- **Line endings are preserved.** CRLF is tolerated when matching header lines, but the body is sliced from the original text.
- **`stringifyFmd` throws** a `TypeError` on a key failing `[a-z0-9_]+` or a value containing a newline, rather than emitting a document that would reparse differently. It skips `null`, `undefined` and empty-string values.
- **Round trip holds:** `parseFmd(stringifyFmd(markdown, meta))` deep-equals the inputs.
- **Values are flat strings.** Nothing is interpreted: turning `date` into a `Date` or `tags` into an array is the caller's decision.

## License

MIT for the implementation. See [LICENSE](LICENSE).

The specification at https://fenceless.lcmaren.com is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with an explicit grant to implement it freely in any language, under any license, without attribution in the resulting software.
