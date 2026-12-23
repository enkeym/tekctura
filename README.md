# Tekctura · Media design studio

A Russian-language studio portfolio with two ways to browse the work: a full-screen project slider and a gallery filtered by category. Each project can combine photographs and video in a single sequence.

**Next.js 15 · React 19 · TypeScript · SCSS Modules · Framer Motion**

## Explore the interface

1. Browse projects with the mouse wheel, arrow keys or a swipe. The [navigation hook](src/components/slider/lib/useSliderNavigation.ts) handles these inputs.
2. Open a project to step through its media. The [slider components](src/components/slider/) render the active item and position indicators.
3. Select the scrolling header to open the [gallery](src/components/gallery/). Both views use the same [project records](src/components/gallery/data/index.ts).

## Run locally

Use Node.js 20 and pnpm 10.

```sh
pnpm install
pnpm dev
```

Open [localhost:3000](http://localhost:3000). The gallery works without external services.

For the contact form, set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` in `.env.local` and restart the development server. The [contact route](src/app/api/contact/route.ts) checks the name and phone number before forwarding the request to Telegram.

## Production build

Run `pnpm build` followed by `pnpm start`. The contact form requires a server runtime. Before deploying a new instance, configure the [footer links](src/components/footer/) and check the domain and social preview image in the [page metadata](src/app/layout.tsx).
