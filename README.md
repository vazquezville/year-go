# Year Go

> Because another one is already halfway gone.

Live: **[gabrielvazquez.com/yeargo](https://gabrielvazquez.com/yeargo/)**

---

I'm getting older. And the older I get, the faster time seems to move. January ends before I've fully processed that the year started, and somehow it's already Q3 and I haven't done half the things I told myself I would.

So I built this, a single page that just tells me, plainly and without mercy, how much of the current year is already behind me.

No calendar. No todos. No productivity system. Just a number, a bar, and the quiet anxiety of watching it fill up in real time.

## What it shows

- Percentage of the current year elapsed, to 4 decimal places — ticking every second
- Current datetime in `yyyy Month dd hh:mm:ss` format
- Days elapsed and days remaining
- ISO week of the year

## Stack

- [Astro](https://astro.build) — static build, zero JS framework
- [Tailwind CSS v4](https://tailwindcss.com)
- Vanilla TypeScript for the clock logic
- Dark mode by default, light mode toggle with `localStorage` persistence

## Run locally

```bash
pnpm install
pnpm dev
```

## Build

```bash
pnpm build
# output → dist/
```

Drop `dist/` on any static host — no server required.

### Subpath vs. root

This repo is currently configured to run at `/yeargo` (as deployed at [gabrielvazquez.com/yeargo](https://gabrielvazquez.com/yeargo/)). The `base` option in `astro.config.mjs` controls this:

```js
export default defineConfig({
  base: '/yeargo', // remove this line to deploy at the root of your domain
});
```

Rebuild after any change to `base`.
