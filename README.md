# Hi, I'm Lamps

Builder and independent researcher. I ship AI developer tools, LLM-ready data archives, and computational research projects, with AI coding agents in the loop on almost everything.

### Featured: AskCursor

**[AskCursor](https://github.com/AppleLamps/cursor-chat)** ([live app](https://cursor-chat-sigma.vercel.app)) is a self-hostable Next.js app for working against your GitHub repos with Cursor cloud agents, built on the Cursor SDK.

- **Three modes:** Ask (read-only Q&A), Plan (SDK plan mode), and Implement (guarded code changes that open a pull request automatically)
- **Bring your own key:** one-click Cursor browser sign-in or a pasted key; credentials stay in session storage and are never persisted server-side
- **Live agent streaming over SSE:** responses, tool activity, live command output, sources, reasoning summaries, token usage, and billed cost
- **Guarded writes:** explicit confirmation, signed session tokens bound to key/repo/branch/mode/model, separate working branches, protected-branch denial, and owner/repo/branch allowlists
- **PR verification:** checks real PR state and changed files against GitHub with read-only requests
- **Production hardening:** Upstash Redis rate limits that fail closed, per-user stream caps, and example Cursor hooks for hard read-only enforcement

### More AI tools

- **[Prism OS](https://prism-os-orcin.vercel.app)**: a browser-based desktop environment with a Spotlight command bar (Ctrl+K) that turns plain-English sentences into OS commands. A fine-tuned FunctionGemma 270M model runs entirely in the browser, so it needs no external API.
- **[grok-build-web](https://github.com/AppleLamps/grok-build-web)**: a local web workspace for the Grok CLI with browser chat, tool-call rendering, project sessions, approvals, uploads, and traces.

### LLM-ready data archives

Each site ships an `llms.txt` so language models can search and cite it directly.

- **[CNN Transcripts](https://cnn-transcripts.vercel.app)**: a searchable transcript collection with a search API, kept current by an automated update pipeline.
- **[NYT Headline Record](https://nyt-trump.vercel.app)**: a structured, searchable record of New York Times headlines.
- **[USAID Files](https://usaid-files.vercel.app)**: the documents released at usaid.gov, collected, indexed, and full-text searchable.
- **[Bitcoin Rich List](https://github.com/AppleLamps/bitcoin-rich-list)**: a verified, searchable snapshot of the 6,500 largest Bitcoin address balances.

### Computational research

- **[TESS single-transit hunter](https://github.com/AppleLamps/fable-planet-finder)**: a pipeline that searches public TESS light curves for long-period exoplanets that transit only once, the events periodic searches skip by design. Matched-filter detection, then a vetting cascade that treats every dip as a false positive until it survives data-quality gates, multi-sector repeat scans, SAP-vs-PDCSAP depth checks, PSF-shape and difference-image centroid tests, and cross-matches against ExoFOP, the TESS eclipsing binary catalog, Gaia DR3, and ZTF. Runs entirely on free public data and local compute.
- **Weak Schur number WS<sub>8</sub>(2) = 365** *(OEIS A365190, pending expert review)*: settled with a SAT-based CEGAR loop over 2M+ constraint tuples, cross-checked by three independent solvers and a verified 1.1M-lemma DRUP proof.
- **rsa_solve**: a self-contained integer factorization solver (SIQS and GNFS) in Python with runtime-compiled C, tuned for CPU-only factoring in the 85-115 digit range.
- **WordPack**: a text compressor (WPX5 format) targeting the Hutter Prize benchmark; the next version pairs a context-mixing backend with a neural language model.

### Cryptographic puzzles

- **[gsmg-everything](https://github.com/AppleLamps/gsmg-everything)**: a phase-by-phase walkthrough of the GSMG.IO 5 BTC puzzle with original artifacts, documented solutions, and the clues still unsolved.
- **[open-crypto-puzzles](https://github.com/AppleLamps/open-crypto-puzzles)**: unsolved on-chain crypto puzzles with escrow addresses, author clues, and my research on each.

### Stack

TypeScript · Next.js · React · Python · C/C++ · SAT solvers · Vercel · Cursor · Claude Code

### Elsewhere

[applelamps.dev](https://applelamps.dev) · [X @lamps_apple](https://x.com/lamps_apple)
