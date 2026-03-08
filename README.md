<div align="center">
    <a href="https://emilioo.es"><h1 align="center">emilioo.es</h1></a>

My personal portfolio, built with [Next.js](https://nextjs.org/), [Tailwind CSS](https://tailwindcss.com/), [Upstash](https://upstash.com), [Contentlayer](https://www.contentlayer.dev/) and deployed to [Vercel](https://vercel.com/).

</div>

## Running Locally

```sh-session
git clone https://github.com/Emdihoy/emilioo.git
cd emilioo
```

Create a `.env.local` file with your Upstash Redis credentials:

```sh-session
UPSTASH_REDIS_REST_URL=your_url_here
UPSTASH_REDIS_REST_TOKEN=your_token_here
```

Then install dependencies and run the development server:

```sh-session
pnpm install
pnpm dev
```
