### Hi, I'm Colar

I build and measure **agent harnesses**: the loop, tools, context and memory around an LLM that decide whether a capable model actually finishes the job.

**Selected work**
- [Agent2B](https://github.com/wangxuzhou666-arch/Agent2B): a runnable reference for agents in enterprise software. Fixed workflows and agent exploration share one set of permissions, a person approves writes, and actions are audited. Ten design decision records explain the choices. Benchmarked against a standard tool-calling agent on Claude Haiku 5.5 and Sonnet 5.5: it answered 11 to 16 points fewer questions, mostly by asking back, and reading the answers showed that a number check misses false statements built from correct numbers ([results](https://github.com/wangxuzhou666-arch/Agent2B/blob/main/docs/results/2026-11-29-claude-haiku-sonnet.md)).
- [house-rules](https://github.com/wangxuzhou666-arch/house-rules): turns what a code reviewer keeps finding in my code into versioned rules for my coding agent. I tested whether a rule learned from one finding holds on a new case. In round 1 it passed 1 of 7.
- [flightstrip](https://github.com/wangxuzhou666-arch/flightstrip): one strip per Claude Code session, showing what it is trying to do, how far it got, and whether it needs me.
- [catalog-sync](https://github.com/wangxuzhou666-arch/catalog-sync): brings authorized data from an external service into your own platform: collect, clean, normalize and load. There is no LLM in it; it is data integration work.

**Open source**
- [OpenHands/software-agent-sdk#6451](https://github.com/OpenHands/software-agent-sdk/pull/6451), merged. The parser for models without native function calling stripped the indentation and final newline from multiline tool arguments, so files were written with the first line's indentation missing. The reviewer found two inputs where my first fix did worse than before, CRLF line endings and a space before the newline, and I fixed both before it merged.

MS Systems Engineering @ Penn (2025–2027)

Previously: AI Product @ ByteDance (Summer 2026) · Quant @ China Galaxy Securities · IB @ CICC
