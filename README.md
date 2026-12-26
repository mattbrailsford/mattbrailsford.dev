# mattbrailsford.dev

This is the repository for my personal blog [mattbrailsford.dev](https://mattbrailsford.dev).

## Stack
- [GitHub discussions](https://github.com/mattbrailsford/mattbrailsford.dev/discussions) as the blog engine. [What?](https://mattbrailsford.dev/building-a-github-discussions-powered-blog)
- [Astro](https://astro.build) as the static site generator
- [Netlify](https://www.netlify.com) for hosting
- [astro-og-canvas](https://github.com/delucis/astro-og-canvas) to generate Open Graph images for posts
- [Giscus](https://giscus.app/) to embed GitHub comments into articles

## Claude Code Plugin
The `blog` skill for managing posts lives in [`plugin/`](plugin). Install it with:

```
/plugin marketplace add mattbrailsford/mattbrailsford.dev
/plugin install blog@mattbrailsford
```

You'll also need the [GitHub CLI](https://cli.github.com) signed in (`gh auth login`).

## License
[MIT](LICENSE.md)

## Credit
This project is highly inspired by [Matteo Rigon's GitHub discussions powered blog](https://reego.dev/). I've learnt a lot from [his setup](https://github.com/reegodev/reego.dev) and adapted it to suit my needs.
