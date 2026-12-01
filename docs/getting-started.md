# Getting started

Install the package and import the helpers you need.

```bash
npm install owners-demo-docs
```

```ts
import { slugify, truncate } from "owners-demo-docs";

const slug = slugify("Library Owners Demo"); // "library-owners-demo"
const short = truncate("A long sentence about docs", 10); // "A long se…"
```
