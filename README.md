# IdeaForge

**Swipe through app ideas Claude imagines and draws for you.**

IdeaForge imagines app ideas, draws a picture for each one, and learns what you like as you swipe. Open an idea to change it, research it, or try a clickable preview Claude designs for it.

**Project page:** https://heedman202.github.io/ideaforge/
**Open the app (in Claude):** https://claude.ai/artifact/Aew5rreV8n5266fmkHUL9m

![An idea card in IdeaForge](images/discover.jpg)

## Features
- **Swipe** to like, pass, save or skip, with undo. Add a reason if you want it to learn faster.
- **Learns your taste** from your reactions. The *Your taste* screen shows what it learned and lets you correct it.
- **For you or Surprise me:** personalized batches, or broad random ones.
- **Exclusions:** topics you never want to see, saved and applied to every batch.
- **Studio:** change, branch, question and research any idea, with every version kept.
- **Experience tab:** clickable previews build in a queue while you keep browsing.
- **Collection:** folders, tags, and comparing or fusing ideas.
- **Explore:** a branching map of ideas from any starting topic.

## What you need
| | |
|---|---|
| **Claude account** (required) | IdeaForge runs inside Claude. The AI runs on your own plan, and your data is saved privately to your account. |
| Claude desktop app (optional) | Install IdeaForge as its own app. |
| Hugging Face connector (optional) | AI-generated photographs for each idea. Without it, Claude draws them. |
| Exa connector (optional) | Web research with linked sources in Studio. |

There is no separate API key, and nothing to download from this repository.

## How it's built
A single HTML page with plain JavaScript and CSS. It uses Claude artifact features: asking Claude, per-user storage, connectors and desktop install. Previews Claude writes use a restricted format that is checked before display, and are never run as scripts.

![Choosing what to imagine](images/new.jpg)
![Studio](images/studio.jpg)
