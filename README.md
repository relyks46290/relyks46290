## Skyler Ozenbaugh

I figure out where AI fits and where it doesn't, then build the parts that work.

Juris Doctor. MSIT in progress. Nine years in the Marine Corps. AI Advisor at
OQS, LLC.

Everything I build runs on my own hardware. Ollama, ChromaDB, MCP. No API keys.

### mcp-servers

Two MCP servers. Twenty tools. A coding agent uses them to read and write a
markdown workspace across sessions.

They started as three copies of one file, one per project. Two were identical to
within six lines. The third had drifted 155 diff-lines away. It had gained a tool
the other two never got and lost two they had. Nobody decided this. It happened
because copying a file is easier than parameterizing one.

I consolidated them into one server driven by a config file. The total line count
barely moved. The README says so, with the numbers.

[Repository](https://github.com/relyks46290/mcp-servers)

### local-rag-eval

A local RAG pipeline and a harness that measures whether it answers.

On 2026-08-13 I compared two models on eight questions. The larger model wrote
better answers. It scored 2 of 8. The smaller model scored 8 of 8 on identical
prompts and identical retrieval.

The larger model was returning nothing. It spent its full generation budget on
reasoning tokens and emitted empty content. Reading the output would not have
caught this. You only read the answers that arrive.

So the harness measures reliability first. A query fails if it errors, returns
under 20 characters, or omits a required string. Two questions require exact
identifiers to appear in the answer. No judge model, no similarity scoring. The
string is there or it is not.

`--compare` diffs two runs and exits nonzero if anything that passed now fails.

[Repository](https://github.com/relyks46290/local-rag-eval)

### Specifications

```
Python, SQL, PowerShell
ChromaDB, Ollama, MCP SDK, scikit-learn, pandas, NumPy
Claude Code, VS Code, GitHub Copilot
Local inference on AMD hardware, Vulkan backend
Git, GitHub
```

Juris Doctor. Legislative bill drafting for the New Hampshire General Court,
contract review, regulatory compliance. This matters for AI work in regulated
industries, where a decision has to be explainable after the fact and "the model
produced it" is not an explanation.

USMC 2005 to 2014. Legal services, then reconnaissance. Sergeant, honorable
discharge.

MSIT, Merrimack College, expected 2027.

### Contact

[LinkedIn](https://www.linkedin.com/in/soprofessional/)
