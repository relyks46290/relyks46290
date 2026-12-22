## Skyler Ozenbaugh

I figure out where AI fits and where it doesn't, then build the parts that work.

In regulated industries, a decision has to be explainable after the fact. "The
model produced it" is not an explanation.

Juris Doctor. MSIT in progress. Nine years in the Marine Corps. Completed an AI
pentest internship at Bugcrowd. Co-owner and AI advisor at OQS, LLC.

Open to remote roles in AI advisory, AI red-teaming, and AI security research.

Both projects below run on my own hardware and need no API keys.

### mcp-servers

Two MCP servers. Twenty tools. A coding agent uses them to read and write a
markdown workspace across sessions.

The project-state server started as three copies of one file, one per project.
Two were identical to within six lines. The third had drifted 155 diff-lines
away. It had gained a tool the other two never got and lacked two they had.
Nobody decided this. It happened because copying a file is easier than
parameterizing one.

I consolidated the copies into one server driven by a config file. Across both
servers, code fell from 1,419 lines to 1,151. I added 317 lines of tests.

[Repository](https://github.com/relyks46290/mcp-servers)

### rag-eval-harness

A local RAG pipeline and a harness that measures whether it answers.

On 2026-08-13 I compared two models on eight questions. The larger model wrote
better answers when it answered at all. It scored 2 of 8. The smaller model
scored 8 of 8 on identical prompts and identical retrieval.

On the questions it failed, the larger model returned nothing. It spent its full
generation budget on reasoning tokens and emitted empty content. Scoring only the
quality of the answers would have ranked it first. Blank answers have no quality
to score.

So the harness measures reliability first. A query fails if it errors, returns
under 20 characters, or omits a required string. Two questions require exact
identifiers to appear in the answer. No judge model, no similarity scoring. The
string is there or it is not.

`--compare` diffs two runs and exits nonzero if anything that passed now fails.

The 2026-08-13 test used an earlier corpus that is not in the repository. The
current question set has 12 questions.

[Repository](https://github.com/relyks46290/rag-eval-harness)

### Tools

Used in these projects

```
Python, MCP SDK, ChromaDB, Ollama
Local inference on AMD hardware, Vulkan backend
Git, GitHub
```

Used in other work

```
SQL, PowerShell
scikit-learn, pandas, NumPy
Claude Code, VS Code, GitHub Copilot
```

### Background

Legislative bill drafting for the New Hampshire General Court, contract review,
regulatory compliance.

USMC 2005 to 2014. Legal services, then reconnaissance. Sergeant, honorable
discharge.

MSIT, Merrimack College, expected 2027.

### Contact

[LinkedIn](https://www.linkedin.com/in/soprofessional/)
