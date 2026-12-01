# API

## slugify(text)

Lowercases `text`, trims it and joins words with `-`.

```ts
slugify("  Hello World  "); // "hello-world"
```

## truncate(text, length)

Cuts `text` to `length` characters and ends it with `…`.

```ts
truncate("Context7", 4); // "Con…"
```

## retry(fn, options)

Calls `fn` until it resolves, at most `options.attempts` times (default 3), waiting
`options.delayMs` (default 200) between attempts.

```ts
const data = await retry(() => fetch("https://example.com").then((r) => r.json()), {
  attempts: 5,
  delayMs: 500,
});
```
