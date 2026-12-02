# `@teleframe/view` Wiki

Documentation index for `@teleframe/view`.

---

## Navigation

| Section | Contents | Link |
| :--- | :--- | :--- |
| Overview and quick start | Installation, JSX setup, basic examples | [README](https://github.com/teleframe/view/blob/main/README.md) · [RU](https://github.com/teleframe/view/blob/main/README.ru.md) |
| Native engine | `MessageEntity[]` and Telegram HTML compilation | [Native Docs](https://github.com/teleframe/view/blob/main/packages/native/README.md) |
| Rich messages | `InputRichMessage` blocks, tables, media, `<Thinking>` drafts | [Rich Docs](https://github.com/teleframe/view/blob/main/packages/rich/README.md) |
| Roadmap | Planned `keyboards` and `widgets` modules | [ROADMAP](https://github.com/teleframe/view/blob/main/ROADMAP.md) |
| API reference | TypeScript and Deno JSDoc reference | [JSR Docs](https://jsr.io/@teleframe/view/doc) |
| Changelog | Release history | [CHANGELOG](https://github.com/teleframe/view/blob/main/CHANGELOG.md) |

---

## Package structure

- `@teleframe/core`: UTF-16 offset helpers, HTML escaping, time formatting, and `MessageEntity` types.
- `@teleframe/view/native`: `render()` (`MessageEntity[]`) and `renderToString()` (Telegram HTML) with nesting and length validation.
- `@teleframe/view/rich`: IR compiler for `InputRichMessage` blocks and Rich HTML with media deduplication and schema limits (32,768 UTF-8 bytes, 500 blocks, 50 media items, 20 table columns, 16 nesting levels).
