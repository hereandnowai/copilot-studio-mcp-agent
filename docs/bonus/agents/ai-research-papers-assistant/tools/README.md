# Tools: an optional way to look up papers

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** or **look something up** in another system. Here the tool is a search of the public arXiv library.

Think of a research assistant with a library card. They can read the reading list on their desk right away. The library catalog is useful too, but it is a separate step, and a careful assistant still checks each result before quoting it.

## The honest part first

- **The safe default is the knowledge digest.** It works without any connection, and it is what the test prompts check.
- **arXiv returns Atom XML, not JSON.** A Copilot Studio custom connector may not parse that feed cleanly, so results may come back unreadable or incomplete.
- **Treat this tool as a test.** Add it, try the search prompts, and keep it only if the agent gets readable results with the right IDs. If not, delete the tool and rely on the digest.
- **No key is needed.** The arXiv API is public. arXiv asks clients to wait about three seconds between requests, so do not run many searches in a row.

## What is in this folder

| File | What it is |
|---|---|
| [arxiv-search-openapi.yaml](arxiv-search-openapi.yaml) | A small OpenAPI 3 description of the public endpoint `https://export.arxiv.org/api/query` with five parameters: `search_query`, `start`, `max_results`, `sortBy` and `sortOrder`. |

## How to try it

1. Open the agent in Copilot Studio and go to **Tools**.
2. Select **Add a tool**, then choose the option to create a custom connector from an OpenAPI file, and upload `arxiv-search-openapi.yaml`. (Labels are the closest match if your screen differs.)
3. Save the connector, then add it to the agent as a tool and save the agent.
4. Ask: "Find up to three recent papers about agents." Check that each ID in the answer appears in the returned results, and that the agent does not invent any.
5. Ask: "Is there a paper about submarine welding?" The good answer says the search found nothing relevant.

## Honest notes

- The arXiv feed lists papers, with abstracts. It does not give the full paper text, so the agent must say when it has only an abstract.
- Keep `max_results` small, for example 5. Large results are harder to read.
- Copilot Studio's screens change from time to time. If a name on your screen is slightly different, look for the closest match.

arXiv API user manual: https://info.arxiv.org/help/api/user-manual.html
