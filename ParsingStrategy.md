# Parsing File Strategies

## `.exp` Files  
These are the highest value, best structured source. Each .exp file describes one command its purpose, its arguments, its switches, its behavior. 

### Parsing Strategy  
Write a parser that understands the .exp formats sections.  Even if the format varies
slightly between the option trees.  
A description block, an argument block, a switches block and an optional examples block.  
The Parser should extract these as labeled fields, not just raw text.  The output of parsing `foobar.exp` should be structured object like this.

```json
{
  "command": "foobar",
  "option_tree": "myproject",
  "description": "Performs spectral analysis on...",
  "arguments": [
    {"name": "input_file", "type": "ASCII", "description": "..."},
    ...
  ],
  "switches": [
    {"name": "verbose", "description": "..."},
    ...
  ],
  "raw_text": "<the full original text>"
}
```

Why structured parsing matters: Because it lets you do something important you can reconstruct the chunk in a model friendly format rather than just dumping the raw file. You might generate a chunk that reads:  
```
Command: foobar (option tree: myproject)
Description: Performs spectral analysis on...
Arguments:
  - input_file (ASCII): ...
Switches:
  - verbose: ...  
```

### Chunking Strategy  
One chunk per an `.exp` file only.  Splitting an .exp file across two chunks would mean that a question about "what switches does foobar take?" might retrieve the description chunk but not the switches chunk, and now you've turned a trivial retrieval problem into a hard one for no reason. Keep each .exp file atomic.

## Command.cfg Files  
Each option tree has a commands.cfg that lists commands and their abbreviations. This is metadata about commands, not documentation of commands. It tells you that foobar exists, that it can be abbreviated to foo, that it takes ASCII arguments — but not what it does or how to use it.

### Parsing Strategy  
 Parse each entry as a structured record. Extract the full command name, the abbreviation rule (where the asterisk falls), the argument types.

### Chunking Strategy  
Don't chunk commands.cfg in isolation. Instead, attach the commands.cfg entry for each command to that command's .exp chunk as additional metadata. When you're building the chunk for foobar.exp, look up foobar in the corresponding commands.cfg and append the abbreviation info and argument types. Now the chunk for foobar contains everything — the .exp documentation and the commands.cfg metadata — in one retrievable unit.  
If a command appears in commands.cfg but has no .exp file (an undocumented command), create a minimal chunk from the commands.cfg entry alone. This way, when an engineer asks about it, the system can at least say "this command exists, it takes these argument types, but there's no .exp documentation for it." That's useful and it serves your documentation-hygiene goal by surfacing gaps.

## Source Code (python, c,c++, Fortran)  
Source code serves a different purpose than .exp files in your retrieval system. Engineers aren't usually asking "show me line 247 of foobar.c" — they're asking "how does foobar handle complex input?" or "can I see an example of a primitive that uses switch X?" Those are questions about behavior and patterns, not about specific lines.

### Parsing Strategy  
Use a language-aware parser for each language — something that understands function boundaries, class definitions, subroutine boundaries (Fortran). Don't just read the file as raw text. The output of parsing should be a list of logical units: "function process_signal in foobar.py, lines 45–112" or "subroutine apply_window in foobar.for, lines 200–280."

### Chunking Strategy  
one chunk per function / subroutine / class method. Each chunk should include the function's signature, its body, and ideally its docstring or leading comment block if one exists. The key idea is that a function is the natural unit of "something that can answer a question on its own." A half-function can't; a whole file with 30 functions is too big and too noisy.

#### Practical Concerns about Chunking Source Code  
A practical concern: some functions will be very short (10 lines) and some will be very long (500+ lines). Short functions are fine as small chunks — the embedding will capture their meaning and they'll be retrieved when relevant. Very long functions are a problem because they'll bloat the prompt. For v1, I'd suggest a pragmatic cutoff: if a function is under ~200 lines, chunk it whole. If it's over 200 lines, include the signature plus the first ~100 lines plus a note "[truncated — full source at path/to/file.py:45]". This is imperfect but honest, and gives the LLM enough to work with while keeping chunks manageable.  
One important caveat about source code: for v1, source code should be lower priority than .exp files and dev guides. The .exp file is the canonical answer to "how do I use this command." Source code helps with "how does this command work internally" or "show me an example of X pattern," which are valuable but secondary. If you're short on time and need to cut scope, index .exp files and commands.cfg first, add HTML guides second, and add source code third. The system is useful without source code; it's not useful without .exp files.

## Developer Docs (HTML, PDFs)  
These are prose documentation written by the X-Midas core team. They explain concepts, conventions, patterns, and workflows that cut across individual commands — things like "how to write a new primitive," "how the switch system works," "how option trees are structured."

### Parsing Strategy  
Use an HTML parser (like BeautifulSoup in Python) to strip tags and extract text while preserving heading structure. The heading hierarchy (\<h1>, \<h2>, \<h3>) is your gift here — it tells you how the document is organized and where semantic boundaries are.  

### Chunking Strategy  
split by section, using headings as boundaries. A "section" is a heading plus all the text under it until the next heading of the same or higher level. So if a guide has an `<h2> Writing Your First Primitive</h2>` section with three paragraphs, that's one chunk. If that section has \<h3> subsections, each subsection becomes its own chunk, but with the parent heading prepended so it's not orphaned from its context. A chunk that says "use the `get_switch()` accessor" is meaningless without knowing it's inside the "Writing Your First Primitive > Accessing Switches" section. Prepending the heading breadcrumb fixes this.
For very long sections (more than ~1,500 tokens with no sub-headings to split on), fall back to splitting at paragraph boundaries with overlap — take 2–3 sentences from the end of chunk N and repeat them at the start of chunk N+1, so the LLM always has enough context to understand the chunk in isolation.

## Metadata  
Every chunk, regardless of file type, should carry metadata alongside its text content. At minimum:

- source_file: the full path to the original file  
- option_tree: which option tree it came from  
- file_type: .exp, commands.cfg, source, guide  
- command_name: if applicable (for .exp and commands.cfg chunks)  
- language: for source code chunks (Python, C, Fortran, etc.)  
- section_path: for guide chunks (the heading breadcrumb)  

This metadata serves three purposes. First, citations: when the LLM's answer is based on a chunk, you can tell the user "source: `myproject/exp/foobar.exp`" because you stored that path. Second, filtering: if an engineer asks a question and you know they're working in a specific option tree, you can bias retrieval toward chunks from that tree. You might not implement this in v1, but you want the metadata available so you can. Third, debugging: when retrieval returns bad results, you can look at what it returned, see the metadata, and understand why those chunks were chosen — maybe all the top results are from the wrong option tree, or maybe they're all source code when the question was about switches.

## Embedding and Indexing  
Once you have chunks with metadata, the last stage is straightforward. For each chunk, you run its text through an embedding model (we'll pick a specific one in the component deep-dive on models — for now just know it's a small, fast model that turns text into a vector of numbers) and store the vector plus metadata in your vector database. Simultaneously, you add the chunk's text to your keyword search index. Both indices end up containing the same chunks, just indexed differently — one by meaning (vectors), one by words (keywords). At query time, both get searched and results get merged.

##  Re-indexing  
Your codebase changes. New commands get added, .exp files get updated, new option trees appear. The ingestion pipeline needs to handle this without rebuilding the world from scratch every time.
The simplest approach that's actually good enough for your scale: full re-index on a schedule. Your corpus is small enough (hundreds of files, not millions) that re-ingesting everything — even from scratch — takes minutes, not hours. Run the pipeline nightly, or trigger it manually when someone pushes significant changes. It re-walks the trees, re-parses everything, re-embeds, and replaces the old indices.
The more sophisticated approach — incremental indexing where you only re-process changed files — is worth building eventually but not in v1. At your corpus size, the wall-clock time difference between full and incremental is probably under 10 minutes, and the engineering complexity of tracking "which chunks came from which file version and which ones need updating" is meaningful. Build the full re-index first, measure how long it takes, and add incrementality only if it's actually slow enough to be a problem.

## Model Selection and Serving  
### Model One (The embedding model)  
This is the small, fast model that turns text into vectors. It runs during ingestion (to embed every chunk) and at query time (to embed the user's question so you can search for similar chunks). It does not generate text. It does not need to be smart. It needs to be good at one narrow thing: producing vectors where "semantically similar" text ends up near each other in vector space. Embedding models are tiny compared to generation models — typically 100M to 400M parameters, requiring well under 1 GB of VRAM. They're fast enough that embedding a query takes milliseconds. You will barely notice this model exists on your GPU.

#### Picking the embedding model  
This is the easier decision, so let's clear it first.
For an air-gapped technical codebase, you want an embedding model that handles code and technical text well, is small enough to not compete with your LLM for VRAM, and is available as downloadable weights you can bring into your environment.
My recommendation is one of the models from the Sentence Transformers / MTEB ecosystem — these are open-source embedding models specifically designed for retrieval tasks and benchmarked on a public leaderboard (MTEB) so you can compare them objectively. Specifically, look at models in the BGE (BAAI General Embedding) or GTE (General Text Embeddings) families. They're well-tested on code and technical text, they're small (the ones worth considering are 100M–400M parameters), and they run on CPU if needed, though GPU is faster.

### Model Two (The generation model (the LLM))  
This is the big model that reads the user's question plus the retrieved chunks and writes a natural-language answer. This is where the "intelligence" lives — the ability to read an .exp file excerpt, understand what it's saying, and explain it in plain English with the right caveats. This model is big, slow (relative to the embedding model), and eats most of your VRAM. Picking the right one is the most consequential single decision in this chunk.These two models are completely decoupled. You can swap the embedding model without touching the LLM, and vice versa. They don't even need to come from the same vendor or family. This is important because it means you can optimize each choice independently.

#### Picking the generation LLM  
This is the harder and more important decision, and it's constrained by your hardware. Let me lay out the constraint first, then the options.  
Your V100 constraint. You said you have a Tesla V100, which comes in either 16 GB or 32 GB VRAM variants. I'm going to assume 32 GB because that's more common in server configurations — but tell me if it's 16 GB, because that changes the calculus meaningfully. I need you to check this. Run nvidia-smi on your server and look at the total memory reported. This is not a detail you can afford to be vague about; it's a hard physical limit.  
Assuming 32 GB VRAM, here's the rough landscape of what fits after reserving ~1 GB for the embedding model and some overhead:  
~`7B–8B` parameter models at good quantization (4-bit or 5-bit). These fit comfortably, use maybe 6–8 GB of VRAM, leave plenty of room for context, and run fast — probably 30–50+ tokens per second on a V100, meaning answers appear in a few seconds. At this size, the current strong open-source options are models in the Llama 3/3.1 8B, Qwen 2.5 7B, Mistral 7B, and DeepSeek families. These are surprisingly capable for RAG tasks where the relevant context is already in the prompt — remember, the model doesn't need to know about X-Midas from its training data, it just needs to read the chunks you retrieved and synthesize an answer. A well-prompted 8B model with good retrieved context will get the right answer a large majority of the time.  
~`13B–14B` parameter models at aggressive quantization (4-bit). These fit in ~10–12 GB, leaving room for context but less headroom. They're noticeably smarter than 7B models — better at following complex instructions, better at synthesizing multiple chunks, less likely to hallucinate details. Inference is slower, maybe 15–25 tokens per second. Qwen 2.5 14B and Llama 3 13B variants are the main options here.  
~`30B+` parameter models. At 4-bit quantization, a 30B model needs ~18–20 GB. It technically fits on a 32 GB V100 but leaves very little room for the KV cache (the memory the model uses to hold the conversation context — your retrieved chunks). Since your prompts will be long (question + 5–8 chunks of retrieved context could easily be 4,000–8,000 tokens), you need that KV cache headroom. I'd avoid this range on a V100 unless testing shows it works; the margin is too tight.  
`70B+` models. Don't fit. This is where the H100 becomes relevant.  
My recommendation for v1: start with a 7B–8B model. Here's the reasoning, and again I want you to own this:  
The quality of your answers depends far more on retrieval quality than on model size.   
If the right .exp file chunk is in the prompt, even a 7B model will read it and explain it correctly, because the task is "read this structured text and answer a question about it" — not "reason about something you've never seen before." If the wrong chunk is in the prompt, even a 70B model will give you a wrong answer (just more eloquently wrong). Your engineering effort is much better spent on getting retrieval right than on cramming a bigger model onto the GPU.  
Starting with 7B also gives you the fastest iteration cycle. Inference is fast, VRAM is abundant, and you can focus on the actual hard problems (chunking, retrieval, prompt engineering, evaluation) without waiting 10 seconds per answer or worrying about out-of-memory errors. When you have a working system and an evaluation harness, you can swap in a 14B model and measure whether it actually improves answers. If it does, great, keep it. If the improvement is marginal (which, for well-retrieved context, it often is), you've just confirmed that your 7B choice was right, and you can make that case to stakeholders with data.  
The H100 upgrade changes this picture completely — you'd have 80 GB of VRAM, enough for a 70B model at 4-bit with room to spare. That's a v2 or v3 conversation and a legitimate reason to keep pushing for that hardware. But don't block v1 on hardware you don't have.  