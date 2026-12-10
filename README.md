# Discord Activities & Tutorials Guide Agent

This is my Image Processing 12th lab quiz.
It's an agent that helps build Discord Activities and follow the official Discord developer tutorials. 
Everything runs locally: Ollama runs the models and LangGraph runs the agent.

The agent has two tools:

- **`search_discord_docs(query)`**: searches the Discord docs (RAG)
- **`get_time(timezone)`**: returns the current date and time


All the code and outputs are in `discord_agent.ipynb`.


## What gets indexed

I cloned the official repo:

```bash
git clone --depth 1 https://github.com/discord/discord-api-docs.git
```

and indexed **18 `.mdx` files**:

- `developers/activities/**/*.mdx`: 14 Activities guides, including the `development-guides/` subfolder
- `developers/tutorials/*.mdx`: 4 tutorials


## 1. Chunking method

I used **heading-based chunking**.

- Every page is split before each `##` and `###` heading, so one chunk is one section about one topic.
- If a section is still longer than 2000 characters, I cut it into smaller pieces at paragraph breaks. A code block is never cut in half.
- Every chunk starts with the page title and section name, for example `[Local Development > URL Mapping]`, so it still makes sense on its own.

**Why:** the Discord docs are already organised by headings, and each heading is basically one question a developer might ask, like "URL Mapping" or "Running your app".

I first split at `##` only. That worked for the small, but not for the Discord docs: the whole Local Development page (about 10,000 characters) sits under one `##` heading, so it became one giant chunk. The embedding model only reads the beginning of a chunk that long, so the URL Mapping part was lost, and the agent could only answer "go read the URL Mapping section". Splitting at `###` too, and limiting the size, fixed it. Now URL Mapping is its own chunk and the agent explains the actual steps.

**Result:** 209 chunks from 18 pages (shortest 45 characters, median 679, longest 2067).


## 2. Chunk cleaning

The files are MDX, which is Markdown mixed with JSX, so they contain a lot of markup that means nothing to an embedding model. Before embedding, I clean everything **outside** code blocks. Code blocks are kept exactly as they are, because things like `import {DiscordSDK} ...` or a `.env` file are the actual answer to a question.

| What | What I do | Why |
|---|---|---|
| YAML frontmatter (`title`, `description`) | Remove it, but keep the title as metadata and add it to the top of each chunk | It's metadata, not content |
| JSX `import` lines for snippets and icons (`import {LinkButton} from '/snippets/...'`) | Remove | Pure noise for the embedding |
| Mintlify components (`<Card>`, `<CardGroup>`, `<Info>`, `<Warning>`, `<Accordion>`, `<Steps>`, `<Step>`, icon components, `<div>`, ...) | Remove the tags but keep the text inside | The text is useful, the tags aren't |
| `title="..."` on Card / Accordion / Step | Keep it as bold text | Titles like "Local Development" carry meaning |
| Images `![alt](/images/...)` | Replace with `[Image: alt text]` | The alt text describes the picture, the path doesn't |
| Relative links `(/developers/...)` and `#anchors` | Drop the URL, keep the link text | Internal paths add tokens but no meaning |
| Absolute links (`https://...`) | Keep them | Useful for the user, e.g. the sample GitHub repo |
| MDX/HTML comments, extra spaces, extra blank lines | Remove / collapse | Cleaner text, fewer wasted tokens |

Example:

```text
BEFORE
import {LinkButton} from '/snippets/linkbutton.jsx'
<Info>
Read the [URL Mapping guide](/developers/activities/development-guides/local-development#url-mapping) first.
</Info>
![Configuring your URL Mapping](/images/activities/url-mapping-tutorial.png)

AFTER
Read the URL Mapping guide first.

[Image: Configuring your URL Mapping]
```
Every chunk also keeps its source link as metadata, so the agent can cite it. Discord moved its docs to `docs.discord.com`, so the links are built from that address.


## 3. Embedding model

**`nomic-embed-text`** through Ollama. It gives 768-dimensional vectors, it's small (274 MB), it runs locally, and it's the same model we used in the lab.


## 4. Vector DB and distance metric

**Chroma**, with the **cosine** distance metric (`hnsw:space = "cosine"`).

Chroma's default is L2 (Euclidean), so I changed it on purpose. Section 13 of the lab says to use the metric the embedding model was trained with, and for text embeddings that's cosine: only the direction of the vector (the meaning) matters, not its length.

Chroma returns cosine **distance** (1 − cosine similarity), so in the results below **lower means closer**.


## 5. Sample questions and what the vector DB returned

Top 4 chunks for each question (distance, file, section):

**Q1: "My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?"**

```
0.270  activities/building-an-activity.mdx                →  Calling external resources from your activity
0.283  activities/development-guides/networking.mdx       →  Security Considerations
0.297  activities/development-guides/user-actions.mdx     →  Open External Link
0.306  activities/development-guides/networking.mdx       →  Using External Resources
```
Top chunk:

> Before we call your backend activity server, we need to be aware of the Discord proxy and understand how to avoid any Content Security Policy (CSP) issues.

**Q2: "What is the Gateway Close Event code for Invalid Shard, and can you reconnect?"**

```
0.411  tutorials/hosting-on-cloudflare-workers.mdx                →  Code deep dive
0.419  activities/development-guides/multiplayer-experience.mdx   →  Validating Proxy Request Headers
0.422  activities/design-patterns.mdx                             →  Activities close when the last participant in the Activity leaves it
0.423  activities/development-guides/networking.mdx               →  Security Considerations
```

None of these chunks are about Gateway close codes, and the distances are clearly higher than for the other questions. The close-code table is in the Gateway docs, which are not part of the Activities or Tutorials folders, so the right answer here is that it's not in the docs.

**Q3: "What are Linked Roles in Discord?"**

```
0.193  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Introduction
0.251  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Acquiring the role
0.290  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Running your app
0.296  tutorials/using-community-invites.mdx                     →  Role Assignment
```

Top chunk:

> Linked roles are a type of role in Discord that requires a user to connect to 3rd-party services and meet defined criteria. A role's criteria could just include the user connecting to that service, but it's often more narrow—like having a verified account, having certain stats, or having more than a certain number of followers.

**Q4: ".env variables needed for the linked roles tutorial"**

```
0.284  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Introduction
0.289  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Configure your app
0.291  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Creating the linked role
0.303  tutorials/configuring-app-metadata-for-linked-roles.mdx  →  Configure your app
```

All 4 chunks come from the right tutorial, and two of them are "Configure your app", the section that contains the `.env` block.

The time-only and no-tool questions don't use the vector DB, so they aren't listed here.


## 6. The agent

A LangGraph ReAct agent, the same pattern as section 9 of the lab:

![Agent graph](agent_graph.png)

- **`agent`**: `qwen3:14b` (temperature 0, `reasoning=False`) with both tools bound. The system prompt tells it to search the docs for every Discord question, call `get_time` when the date matters, answer only from the tool results, cite the source, and never guess codes or values.
- **`tools`**: LangGraph's `ToolNode` runs the tools the model asked for. Errors go back to the model instead of crashing.
- **`tools_condition`**: goes to `tools` if the model asked for a tool, otherwise ends.
- **`tools → agent`**: the loop (reason → act → observe → repeat).
- **`InMemorySaver` checkpointer**: short-term memory per `thread_id`. This is what lets turn 2 understand what "that tutorial" means.

**Why `qwen3:14b` and not `qwen3:4b-instruct`:** I first used the 4B model from the lab. It handled most questions, but on the Linked Roles turn 2 question it searched the docs, skipped `get_time`, and wrote a made-up date (`2023-10-05`). It did this every time I ran it. but after i checked lab again it says (small models are fragile at chaining tools) and suggests `qwen3:14b`. With the 14B model, the agent calls both tools by itself and uses the real date.


## 7. Agent traces

These are the real outputs from my final run.

### Docs only: the CSP question

**Tools called:**
- `search_discord_docs({"query": "Content Security Policy proxy"})`

**Final answer:**
The issue you're encountering is due to the Content Security Policy (CSP) enforced by the Discord Proxy. This policy restricts network requests to external resources to ensure security. To resolve this, you need to configure your embedded web app to use the Discord Proxy for all external requests. This involves setting up your app to route requests through the proxy, which can be done by constructing full URLs that include the proxy endpoint.

For more details on how to configure your app to work with the proxy and handle network requests securely, you can refer to the [Networking > Activity Proxy Considerations](https://docs.discord.com/developers/activities/development-guides/networking) section of the Discord developer documentation.

### Docs only: Invalid Shard

**Tools called:**
- `search_discord_docs({"query": "Gateway Close Event code for Invalid Shard"})`

**Final answer:**

None of the provided search results mention the Gateway Close Event code for "Invalid Shard" or whether reconnection is possible. You may need to consult the official Discord Gateway documentation for this information.

### Time only: "What's today's date?"

**Tools called:**
- `get_time({"timezone": "Africa/Cairo"})`

**Final answer:** Today's date is Thursday, 10 December 2026.

### Both tools (two turns, same thread)

**Turn 1: "What are Linked Roles in Discord?"**

**Tools called:**
- `search_discord_docs({"query": "Linked Roles"})`

**Final answer:**

Linked Roles in Discord are roles that require users to connect to third-party services and meet specific criteria defined by the app. These criteria can range from simply connecting to a service to more specific conditions, such as having a verified account or meeting certain statistical thresholds.

To configure Linked Roles, an app must define its own role connection metadata, and admins can use this metadata to set up linked roles in servers where the app is installed. Additionally, the app must set up an OAuth2 flow to allow users to authenticate and grant the required `role_connections.write` scope.

For more detailed steps on creating and configuring linked roles, you can refer to the [Configuring App Metadata for Linked Roles](https://docs.discord.com/developers/tutorials/configuring-app-metadata-for-linked-roles) tutorial.

**Turn 2: "Give me the .env variables needed for that tutorial, with a comment header containing today's date."**

**Tools called:**
- `get_time({"timezone": "Africa/Cairo"})`
- `search_discord_docs({"query": "linked roles tutorial .env variables"})`

**Final answer:**

```
# Thursday 10 December 2026
DISCORD_CLIENT_ID: <your OAuth2 client Id>
DISCORD_CLIENT_SECRET: <your OAuth2 client secret>
DISCORD_TOKEN: <your bot token>
DISCORD_REDIRECT_URI: https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET: <random generated UUID>
```

The agent understood that "that tutorial" means the Linked Roles tutorial from turn 1, because the checkpointer keeps the conversation, and it put the tutorial name in its search query.

### No tool: "Hi, what can you help me with?"

**Tools called:** none

**Final answer:** I can help you with questions related to building on Discord, such as creating Discord Activities, setting up URL mappings, handling proxy/CSP configurations, local development, multiplayer features, mobile support, layout design, production readiness, and more. I can also assist with Discord developer tutorials like linked roles, user-installable apps, Cloudflare Workers hosting, and community invites. Let me know how I can assist you!



## What I learned

- **Chunk size matters.** Splitting only at `##` worked in the lab but not here, because some Discord pages have huge `##` sections. Splitting at `###` too, with a size limit, made the URL Mapping answer go from "read the docs" to the actual steps.
- **The model size matters for tool use.** `qwen3:4b-instruct` kept skipping `get_time` on the two-tool question and inventing a date, even with a clear rule in the prompt. Switching to `qwen3:14b`, as the lab suggests, fixed it without changing the graph.
- **Saying "I don't know" is part of a good RAG agent.** The Invalid Shard code isn't in the Activities or Tutorials docs. The agent searched, saw the results didn't answer the question, and said so instead of guessing.
- **Cleaning matters as much as chunking.** Before removing the JSX tags and relative URLs, a big part of each chunk was markup instead of content.
- **The CSP answer could be better.** It correctly explains that the Discord proxy causes the block, but it doesn't mention URL mappings or `patchUrlMappings`, which is the actual fix in the "Using External Resources" section. That chunk was 4th in the results, so the model didn't focus on it.



## How to run it

1. Open `discord_agent.ipynb` in Google Colab and choose **Runtime → Change runtime type → T4 GPU**.
2. Run all cells from top to bottom. The first cell installs Ollama and pulls `qwen3:14b` (9.3 GB) and `nomic-embed-text`.

**Stack:** Python · LangGraph · LangChain · Ollama (`qwen3:14b`, `nomic-embed-text`) · Chroma · CLIP · FastAPI



## Bonus

### Bonus 1: Multimodal embeddings (CLIP)

I went through every Activities and Tutorials `.mdx` file and collected every image it references from `images/` (both `![alt](/images/...)` and `<img src="/images/...">`). That's **45 images**: PNG, WEBP, GIF (first frame), JPG, and 2 SVG diagrams that I convert to PNG with `cairosvg`, because CLIP needs pixels.

- **Model:** `clip-ViT-B-32` (through sentence-transformers). It puts images and text in the same 512-dimensional space, so a text question can find an image.
- **Where:** a second Chroma collection, `discord_images`, also with **cosine** distance. It's a separate collection because CLIP vectors are 512-d and the text vectors are 768-d.
- **What's stored:** the CLIP vector of each image, with its alt text, page and section as metadata.

Results from my run:

```
QUERY: configure URL mapping for my activity in the developer portal
  0.694  images/activities/url-mapping-tutorial.png             (Configuring your URL Mapping)
  0.697  images/activities/enable-activities.png                (Enabling Activities in Settings)
  0.698  images/activities/default_orientation_lock_state.png   (default-orientation-lock-state)

QUERY: OAuth2 authorization flow diagram
  0.676  images/activities/oauth-flow-diagram.svg               (Flow diagram for Oauth2)
  0.686  images/activities/embedded-app-flow-diagram.svg        (Diagram of how Activities communicate with Discord)
  0.690  images/tutorials/linked-roles-oauth-config.png         (Configure OAuth2)
```

The top result is the right image for both queries. The distances are high (around 0.7) because CLIP compares a text query to a picture, which is harder than text to text, but the ranking still works.

![CLIP image search results](clip_results.png)

### Bonus 2: A running application (FastAPI)

A FastAPI server runs inside the notebook and uses the same agent:

- `GET /`: a simple chat page. Every reply shows which tools were called.
- `POST /chat`: JSON API. `{"message": "...", "thread_id": "..."}` returns `{"answer": ..., "tools": [...]}`.
- `GET /docs`: FastAPI's automatic API docs.

It's made public with a free Cloudflare tunnel (`cloudflared tunnel --url http://localhost:8000`), which gives a `https://...trycloudflare.com` link. The link only works while the notebook is running, so run the last two cells to get a new one.

In the screenshot, "hi" uses no tool, and the URL mapping question calls `search_discord_docs` and explains the steps (Developer Portal → URL Mappings → Prefix and Target) with a link to the Local Development guide:v

![App screenshot](app_screenshot.png)

### Bonus 3: A live public API tool

A third tool, `get_discord_status()`, calls Discord's public status API (`https://discordstatus.com/api/v2/summary.json`) and returns the overall status, any components with problems, open incidents and scheduled maintenance.

When I ran it, it returned:

```
Overall: All Systems Operational (indicator: none)
Components with problems: none
Source: https://discordstatus.com
```

The graph with the three tools:

![Agent graph with the bonus tool](agent_graph_bonus.png)

**User:** Is Discord having any issues right now?

**Tools called:**
- `get_discord_status({})`

**Final answer:** Discord is currently operational with no issues reported. All systems are functioning normally.
Source: https://discordstatus.com
