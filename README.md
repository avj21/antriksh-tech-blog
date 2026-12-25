# Blog

    npm install
    npm run dev      # http://localhost:4321
    npm run deploy   # builds, then deploys to Cloudflare Workers

## Add a post

Add a `.md` or `.mdx` file in `src/content/posts/`. The file name becomes the URL.

    ---
    title: The point of the post
    summary: One line for the home page.
    date: 2026-12-27
    ---

To use onion layers, name the file `.mdx`, then:

    import Layer from '../../components/Layer.astro';

    <Layer depth={1} title="How it works" hint="One line about this layer">

    Text in Markdown. Keep the empty lines around it.

    </Layer>

`depth` is 1 (outer), 2 or 3 (core).
