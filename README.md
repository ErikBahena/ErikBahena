# Erik Bahena

Erik Bahena is a Seattle-area software engineer who builds live video streaming, real-time speech recognition and AI systems.

At Invintus Media, where I've worked since 2022, I own a production live-video transcoding service (Node.js, TypeScript, FFmpeg, AWS) that turns encoder feeds into multi-bitrate HLS. I also shipped live AI captioning with streaming speech recognition and co-led the rewrite of our embeddable HLS video player. That work is private; the public part is below.

I work in Rust, TypeScript and Python, and I build by directing AI coding agents: I design, specify, review and ship.

## Open source

**[toMp4.js](https://github.com/TVWIT/toMp4.js)** (`@invintusmedia/tomp4` on [npm](https://www.npmjs.com/package/@invintusmedia/tomp4)): a zero-dependency JavaScript library that remuxes MPEG-TS, fMP4 and HLS to MP4 with frame-accurate clipping, in the browser and in Node.js. I created it and maintain it; 38 releases so far.

## Public projects

- **[WAC-Search](https://github.com/ErikBahena/WAC-Search)**: plain-English search over Washington child-care licensing rules. A fine-tuned BERT-mini intent model runs entirely in the browser (ONNX, Transformers.js) and asks for clarification instead of guessing. [Live site](https://wac-search.vercel.app).
- **[GroceryNLP](https://github.com/ErikBahena/GroceryNLP)**: a 0.6 MB on-device language model (PyTorch to INT8 ONNX) that turns spoken grocery requests into structured lists.
- **[reconstructions](https://github.com/ErikBahena/reconstructions)**: a memory library for AI agents (salience, decay, consolidation) with an MCP server and a Claude Code hook. Prototype.
- **[signalgrid-mcp](https://github.com/ErikBahena/signalgrid-mcp)**: a remote MCP server (Streamable HTTP and a stdio bridge) with 9 tools for DNS-based tech-stack detection and public job-board data, plus TypeScript and Python SDKs.
- **[transcript-ai](https://github.com/ErikBahena/transcript-ai)**: topic segmentation of video transcripts with local LLMs (embedding-based DeepTiling plus Ollama), with a write-up on Medium.

## Links

- Website: https://erikbahena.github.io
- LinkedIn: https://www.linkedin.com/in/erikbahena
