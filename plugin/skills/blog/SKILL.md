---
name: blog
description: Manage blog posts on mattbrailsford.dev. Posts are GitHub Discussions with label-based metadata. Use when creating, drafting, editing, publishing, or managing blog posts, or when asked to write up something as a blog post.
argument-hint: "[create|edit|publish|list] [topic or discussion number]"
---

# Blog Management

Blog posts on mattbrailsford.dev are **GitHub Discussions** on `mattbrailsford/mattbrailsford.dev`, not files. The Astro static site fetches discussions via GraphQL at build time using `github-discussions-blog-loader`.

## Front Matter

Posts support optional YAML front matter at the top of the discussion body:

```markdown
---
slug: my-custom-url-slug
description: A short description for SEO and social cards
published: 2026-03-15
---

Post content starts here...
```

| Field         | Required | Description                                                              |
|---------------|----------|--------------------------------------------------------------------------|
| `slug`        | No       | Custom URL slug. Auto-generated from title if omitted.                   |
| `description` | No       | SEO/social description. Auto-truncated from body (150 chars) if omitted. |
| `published`   | No       | Publication date (`YYYY-MM-DD`) or date and time (`YYYY-MM-DDTHH:MM:SS`, Matt's local time zone). Defaults to discussion creation date. A future value schedules the post (see below). |

All other metadata (title, author, reading time, tags, series) is extracted automatically from the discussion.

Post content is standard GitHub-flavored markdown after the front matter block.

## Labels as Metadata

GitHub Discussion labels control post state, tags, and series.

### State Labels

| Label             | Effect                                                   |
|-------------------|----------------------------------------------------------|
| `state/draft`     | Post is **excluded** from the build entirely (invisible) |
| `state/scheduled` | Post is **excluded** from the build (awaiting publish)   |

To publish: remove the label and trigger a site rebuild.

### Tag Labels

Labels prefixed with `tag/` become post tags. The prefix is stripped in output.

Examples: `tag/ai` renders as "ai", `tag/umbraco` renders as "umbraco".

Multiple tags per post are supported. Tag archive pages are generated at `/tag/{tagname}`.

Always list the repository's labels before tagging (see Tooling) rather than relying on memory. Prefer reusing existing labels. Create new `tag/*` labels on the repository only when nothing fits.

### Series Labels

Labels prefixed with `series/` group posts into a series. The label's **description** field becomes the display name. Only one series label per post. Series pages are generated at `/series/{seriesid}`.

## Publishing Workflows

### Create a Draft (default)

Unless explicitly told to publish, always create new posts as drafts. Matt reviews and edits every post before it goes live.

1. Write the post body (with front matter) to a temp file in the scratchpad
2. Create the discussion in the `Blog Post` category (see Tooling)
3. Add the `state/draft` label
4. Add `tag/*` labels for tags
5. Add `series/*` label if part of a series
6. Reply with the discussion URL

Note: the repo is public, so drafts are visible on GitHub even though they are excluded from the site.

### Publish Immediately

1. Create a discussion (or remove `state/draft` from an existing one)
2. Ensure no `state/scheduled` label is present
3. Optionally set `published` in front matter to backdate

### Schedule for Future

1. Set `published: YYYY-MM-DD` (or `YYYY-MM-DDTHH:MM:SS` for a specific time) in front matter to a future date
2. The build system automatically applies the `state/scheduled` label
3. The post is excluded from the build until the publish date arrives
4. On or after the publish date, the build system removes `state/scheduled` and the post goes live

No manual label management is needed for scheduling - just set a future `published` date.

## Writing Style

Before drafting, read these posts to match Matt's voice. They were written before AI-assisted drafting, so they are the best reference for tone:

- #28 Using the Command Pattern to Re-Apply Changes to an Observable Model in Umbraco Bellissima
- #29 The Challenge of Versioning Expandable API's in Umbraco
- #30 Building a GitHub Discussions Powered Blog

Also look for earlier posts on the same topic, but only for context and to link back to them, not for voice.

### Voice

- Plain, conversational, first person. Sounds like explaining something to a colleague, not selling it.
- British spelling and phrasing ("whilst", "behaviour", "Lets take...").
- Open straight into the context. Often a short backstory of why: the problem hit, or what wasn't working (e.g. "For a while now I've mostly been using dev.to...").
- Use "I" for decisions and opinions ("The way I have solved this..."), "we" when walking the reader through steps ("Now we can update our previous command like so:").
- Honest about uncertainty and limits. Happy to say "this is currently just the seed of an idea" or "I don't yet have all the answers".
- Anticipate the reader's objection and answer it ("You might be thinking this is a lot more code for the same outcome, and yes, it is more verbose, but...", "You could say 'Why not just...'").
- Credit and link other people's work that inspired the idea.

### Structure

- Build up step by step: explain the concept, show code, then a sentence or two on what it does and why it matters. Use plain connecting phrases like "So where before we might have...", "With our X now in place...", "And with that...".
- Short paragraphs. Title Case `##` headings that name the step or idea plainly (e.g. "The Problem", "Storing Commands", "Gotchas", "Further Considerations", "Other Cool Stuff").
- Code samples are full and readable, with short inline comments. Pseudo code is fine when it makes the idea clearer.
- Use tables for options/config, bullet lists for requirements or "other cool stuff" with links to the source.
- Always finish with a short, friendly lead-out section. Vary the heading to suit the post (e.g. "In Summary", "In Closing", "Wrapping Up", "Conclusion"). Keep it genuine: a closing thought, an honest "I hope this might come in handy for others too", an invitation for people's thoughts, or a link to the source code.
- Sign off every post with `Until next time 👋` as the final line.
- If a post is later superseded, add a bold dated update note at the very top (e.g. `**Update: 2024-10-03** ...`).

### Avoid

These creep in with AI drafting and don't sound like Matt:

- Em dashes. Use commas, full stops, or brackets instead.
- Marketing or hype words ("genuinely", "powerful", "game-changer", "seamless").
- Punchy one-line paragraphs for drama, or "The key insight was..." style reveals.
- Horizontal rules (`---`) between sections.
- Heavy use of bold for emphasis.
- A formulaic lead-out that just repeats the post. Add a final thought instead of restating every section.

### Formatting

- Set a `slug` and `description` in front matter. Leave `published` unset for drafts.
- When a post embeds markdown that itself contains code fences, wrap it in a four-backtick fence.
- Wrap every image and video in a `<figure>` with a short `<figcaption>`. Give images a descriptive `alt` as well; the caption is a short line for readers, not a copy of the alt text.

```html
<figure>
<img width="1440" height="900" alt="Describe what the image shows" src="https://github.com/user-attachments/assets/..." />
<figcaption>Short caption</figcaption>
</figure>

<figure>
<video class="prose-video" src="https://github.com/user-attachments/assets/..." width="1280" height="720" controls></video>
<figcaption>Short caption</figcaption>
</figure>
```

## Site Routes

| Route                    | Description              |
|--------------------------|--------------------------|
| `/{slug}`                | Individual blog post     |
| `/tag/{tag}`             | Posts filtered by tag    |
| `/series/{series}`       | Posts in a series        |
| `/feed`                  | RSS feed                 |
| `/open-graph/{slug}.png` | Auto-generated OG image  |

## Tooling

Use the `gh` CLI for all GitHub Discussion operations. Always pass the post body as a file (`-F body=@post.md`) rather than inline, to avoid shell escaping problems with backticks and quotes.

Known IDs:
- Repository ID: `R_kgDOMyW45A`
- `Blog Post` discussion category ID: `DIC_kwDOMyW45M4Cign4`

```bash
# Create a discussion (returns the discussion ID needed for labelling)
gh api graphql -F repositoryId=R_kgDOMyW45A -F categoryId=DIC_kwDOMyW45M4Cign4 -F title="Post title" -F body=@post.md \
  -f query='mutation($repositoryId:ID!,$categoryId:ID!,$title:String!,$body:String!) { createDiscussion(input:{repositoryId:$repositoryId,categoryId:$categoryId,title:$title,body:$body}) { discussion { id number url } } }'

# Update a discussion's title/body
gh api graphql -F id=DISCUSSION_ID -F body=@post.md \
  -f query='mutation($id:ID!,$body:String!) { updateDiscussion(input:{discussionId:$id,body:$body}) { discussion { url } } }'

# If the IDs above ever stop working, look them up again
gh api graphql -f query='{ repository(owner:"mattbrailsford", name:"mattbrailsford.dev") { id discussionCategories(first:10) { nodes { id name } } } }'

# List discussions
gh api graphql -f query='{ repository(owner:"mattbrailsford", name:"mattbrailsford.dev") { discussions(first:10, orderBy:{field:CREATED_AT, direction:DESC}) { nodes { number title labels(first:10) { nodes { name } } } } } }'

# Read a discussion
gh api graphql -f query='{ repository(owner:"mattbrailsford", name:"mattbrailsford.dev") { discussion(number:NUMBER) { id title body labels(first:10) { nodes { name } } } } }'

# Add a label to a discussion (requires label ID and discussion ID)
gh api graphql -f query='mutation { addLabelsToLabelable(input:{labelableId:"DISCUSSION_ID", labelIds:["LABEL_ID"]}) { clientMutationId } }'

# Remove a label
gh api graphql -f query='mutation { removeLabelsFromLabelable(input:{labelableId:"DISCUSSION_ID", labelIds:["LABEL_ID"]}) { clientMutationId } }'

# List repository labels with IDs (needed for add/remove)
gh api graphql -f query='{ repository(owner:"mattbrailsford", name:"mattbrailsford.dev") { labels(first:100) { nodes { id name } } } }'

# Create a new label
gh label create "tag/example" -R mattbrailsford/mattbrailsford.dev
```

Also check for available `mcp__github__` tools which may provide discussion support.
