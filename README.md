# local-agentic-coding-24gb

Measurements and tooling for one question: which local model is actually usable for
agentic coding on a Mac with 24 GB of unified memory — and what breaks when one isn't.

Thirteen models, 973 tool calls, six to twelve identical runs per configuration, measured on an Apple
M5 Pro under macOS 26.6. Full write-up in [`report/`](report/), raw numbers in
[`results/measurements.json`](results/measurements.json).

> **Companion repo — the same question with 128 GB:**
> [local-agentic-coding-128gb](https://github.com/DG1001/local-agentic-coding-128gb)
> runs five large models (DeepSeek-V4-Flash, Laguna-S-2.1, KAT-Coder-V2.5, …) on an
> NVIDIA GB10 / DGX Spark-class box. The conclusions barely overlap with this one: at
> 24 GB the binding constraint is tooling, at 128 GB it is **memory bandwidth** — and
> the choice of agent harness turns out to matter as much as the model.

## The short version

With a one-sentence system prompt, every model passes. What separates them is a
realistic agent prompt of ~5,600 tokens — the size OpenCode, aider and crush actually
send.

| Model | Weights | Engine | Repair task | Wired |
|---|---:|---|---|---:|
| gpt-oss-20b MXFP4 | 12.08 GB | MLX | **6/6**, 55 s median | 67 % |
| Qwen3.8-27B IQ4_XS | 14.25 GB | llama.cpp | **6/6**, 212 s median | 73 % |
| Qwen3.8-27B IQ4_XS, no thinking | 14.25 GB | llama.cpp | 11/12, **113 s median** | 71 % |
| Qwen3.8-27B GSQ-RCO IQ3_S, no thinking | **11.77 GB** | llama.cpp | 5/6, 132 s median | 71 % |
| **Qwen3.8-35B-A3B Distill Q2_K** | **13.84 GB** | llama.cpp | **6/6**, **29 s median** | **70 %** |
| Qwen3.8-35B-A3B Distill IQ3_M | 16.34 GB | llama.cpp | **6/6**, 29 s median | 81 % |
| **MedGemma 2 26B-A4B** UD-IQ3_S, no thinking | **11.42 GB** | llama.cpp 1.1.0 | **12/12**, **27 s median** | **68 %** |
| **Inkling-2-Mini** GSQ-RCO IQ3_S, effort `none` | **11.43 GB** | llama.cpp 1.1.0 | **6/6**, 79 s median | 77 % |
| Inkling-2-Mini GSQ-RCO IQ3_S, effort `high` | 11.43 GB | llama.cpp 1.1.0 | 5/6, 111 s median | 76 % |
| Qwen3.8-35B-A3B Distill Q2_K, thinking on | 13.84 GB | llama.cpp | 5/6, 64 s median | 70 % |
| Ornith-1.5-35B-A3B Q2_K, thinking on | 13.09 GB | llama.cpp | 5/6, 96 s median | 68 % |
| Ornith-1.5-35B-A3B Q2_K | 13.09 GB | llama.cpp | 5/6, 177 s median | 84 % |
| **Ternary Bonsai 2 27B** `PQ2_0` (2.13-bit) | **7.21 GB** | llama.cpp (PrismML fork) | **6/6**, 254 s median | **45 %** |
| Ternary Bonsai 2 27B `PTQ1_0` (1.75-bit) | **5.95 GB** | llama.cpp (PrismML fork) | **6/6**, 285 s median | **43 %** |
| **Qwen3.5-9B 4-bit** | **5.95 GB** | MLX | **5/6**, 57 s median | **39 %** |
| Nanbeige4.2-3B Q4_K_M | **2.68 GB** | llama.cpp (upstream) | 5/6, 62 s median | 47 % |
| Gemma 4 12B Q4_K_M | 7.38 GB | llama.cpp | 5/6, 156 s median | 51 % |
| **Qwen3.6-35B-A3B 3-bit, no thinking** | 15.20 GB | mlx_lm.server | **6/6**, **32 s median** | 73 % |
| Qwen3.6-35B-A3B 3-bit, thinking | 15.20 GB | MLX (LM Studio) | 3/4, 177 s median | 84 % |
| Devstral-Small-2-24B | 12.76 GB | llama.cpp | 2/2, 132 s median | — |
| Gemma 4 12B MLX-4bit | 6.74 GB | MLX | **0/6** — engine defect | — |

**The fastest configuration here is a 2-bit MoE.** Qwen3.8-35B-A3B-Distill — Qwen3.8
distilled into the Qwen3.6-35B-A3B architecture, ~3 B active of 35 B — finishes the repair
task at a **29 s median, 6/6, zero malformed tool calls**, at 70 % of memory. It takes the
record from the previous best at *lower* memory, and it does it purely on throughput: 1,186
tok/s prefill against a dense 27B's 251.6. Its IQ3_M sibling has the identical median; the
extra 2.5 GB buys a tighter tail (5–8 steps instead of 7–9), not speed, and pushes the peak
to 81 %. Take the smaller file and spend the headroom on context.

**But the benchmark hid a failure mode, and an unscripted session found it.** With the
reasoning block off and a vague prompt — *"look at the data and carry on"*, which is what you
type in the tenth turn — the 2-bit build stopped emitting tool calls in half of twelve tries
and narrated them in prose instead. Three independent levers each fix it: more bits, a
reasoning block, or a specific instruction. `repair_task` never saw it because its task text
names the command to run. Keep the thinking on.

**Keeping it costs 2.2×, and a better model card did not help.** With the reasoning block the
same Distill needs 64 s instead of 29, and one run in six spends the whole 4,096-token output
budget thinking and stops without acting. Ornith-1.5-35B-A3B — same architecture, coding-tuned,
15 points ahead on Terminal-Bench by its own card — lost in both modes: 177 s and 96 s, 5/6 each.
Without thinking it rewrote the whole file up to nine times per run. Its one real edge: it acts
on vague prompts even without the reasoning block. Choose the mode by how you prompt.

**For the dense 27B, the better quantisation is GSQ.** ISTA-DASLab's GSQ-RCO build of Qwen3.8-27B
at 3.4 bits matches the 4-bit IQ4_XS on the repair task in 2.5 GB less, and prefills faster — which
also confirms that the ternary build's prefill penalty is ternary-specific, not a low-bit effect.
It is still a dense 27B, 4.6× behind the 3 B-active MoE.

**A looped MoE lands where its passes say it should.** Inkling-2-Mini runs its middle twelve
layers three times per token — 26 B of weights, 5.4 B *effective* active. It decodes 1.9× behind
the Distill for 1.8× the active compute, scores **6/6 at a 79 s median** with reasoning effort
`none`, holds 12/12 on vague prompts without a reasoning block, and takes Hermes' full 17-toolset
surface (162 s). `high` costs 1.4× and buys nothing measurable. It needs llama.cpp 1.1.0 and
`-ub 256`: at default settings the compute buffer alone takes 6.5 GB and the first warm-up dies
with a Metal out-of-memory error.

**A medical model ties for fastest.** MedGemma 2 26B-A4B is Gemma 4 post-trained for clinical
tool use (FHIR queries, scores, grounded answers), not for code. Even so it scores **12/12 at a
27 s median**, a tie with the Distill on speed, from 2.4 GB less weight at 68 % of memory. It
acts on vague prompts without a reasoning block (12/12) and rewrote the broken file once per run,
where Ornith rewrote it up to nine times. An image spot check is more mixed. It read a lab table
and a vital-sign chart correctly and called a normal chest film normal. It named a textbook left
tension pneumothorax in only 2 of 9 attempts, reporting a right-sided pneumonia instead.

**The fastest model in the set is the one that stops thinking.** Qwen3.6-35B-A3B is the
same weights in both rows above. With its reasoning block it is the slowest entry and drops
a run; without it, 6/6 at a 32 s median — 5.4× faster, and faster than anything else here.
Reaching that switch is the hard part: LM Studio silently discards
`chat_template_kwargs`, llama.cpp accepts the flag but cannot load MLX weights, and the
`/no_think` token this model is often given is not in its chat template at all. Only
`mlx_lm.server --chat-template-args '{"enable_thinking":false}'` actually gets there.

**The smallest model nearly wins.** Qwen3.5-9B matches gpt-oss on speed at half the
weights, trails it by one run on reliability, and needs 39 % of memory instead of 67 %.
Under the agent-sized system prompt it scores **6/6 at an 8.3 s median** — twice as fast
as gpt-oss on the same test.

**Two models score 6/6 — and one of them takes four times as long.** Qwen3.8-27B, dense
and 14.25 GB, matches gpt-oss exactly on reliability and needs a 212 s median against
55 s. Dense models compute every parameter per token; MoE models activate a fraction.
Pick by *active* parameters, not total ones — the companion study measures the same
effect at 128 GB. (Turning its reasoning block off halves that to 113 s over twelve runs,
at 11/12 instead of 6/6 — see the report.)

**Ternary quantisation keeps the reliability and spends it on prefill.** Ternary Bonsai 2
27B is the *same* Qwen3.8-27B at under 2.2 bits/weight — 7.21 GB instead of 14.25 GB. It
also scores 6/6, with zero malformed tool calls in 96 across both packings, at **45 % of
memory instead of 73 %**. The bill arrives in the median: 254 s against 212 s. Decode is
1.40× *faster* (tiny weights to move), prefill is 2.4× slower (the same 27B to multiply,
plus unpacking), and on an agent loop prefill is what every turn pays. At 24 GB that is a
poor trade, because 14.25 GB already fits. At 16 GB, where it does not, it inverts.

**Take the bigger ternary file.** The two packings hold identical weights; `PQ2_0` spends
0.52 GB more wired to make unpacking a shift and a mask instead of arithmetic, and is
faster on prefill *and* decode for it. I expected the extra weight traffic to cost decode.
It did not — there is no trade-off curve between them, just a dominated option.

**And for five of nine models, the inference engine decided usability.** MLX capped
Devstral's context at 4,864, refused to load Qwen3.6-27B at all, and broke on Gemma's
channel format. Nanbeige4.2-3B fails on *both* of LM Studio's engines — only an upstream
llama.cpp build runs it. Ternary Bonsai 2 needs a *forked* llama.cpp and dies in stock
builds with a message that names nothing. The engine version matters, not just the engine.

**The tool count is not the cost — the turn count is.** The same repair task, same model,
three harnesses: 2 tools → 212 s, 6 tools → 201 s, 7 tools → 237 s. Noise, not a trend.
The last of those ([jaja](https://github.com/DG1001/jaja)) has a system prompt **35×
shorter** than OpenCode's and still came last, because it took ten turns instead of six
and every turn resends the whole history through all 27B parameters.

**What did cost was one config number.** OpenCode compacts at `context - output`, so a
generous `output` reservation silently halves your working context. With `output: 8192`
on a 16k context the same run compacted four times, threw two tool errors and limped to
completion; with `output: 4096` on 24k it finished in one pass with zero compactions.

**And if you are running a general-purpose agent, cut its toolset — and budget for a
larger model.** Hermes Agent with its 17 default toolsets could not finish this task with
any model tested; the same gpt-oss that scores 6/6 through a two-tool harness left the
file with a `SyntaxError`. Restricted to `-t terminal,file` it finished in 2:28.
Qwen3.5-9B failed either way. A dense Qwen3.8-27B at 3.4 bits later took the full default
set without trouble — 22/22 in 3:36, tests untouched — so the threshold sits between a 21B MoE
and a 27B dense model. On 24 GB that costs 79 % of memory at Hermes' required 64k context.

The one insight that saves time before any download: **file size is the wrong number.**
Two similarly sized models can differ by 8× in KV cache cost. There is a tool for that
here.

## If you landed here from a search

These are the concrete symptoms this study diagnosed. Each one looked like a model
failure and was not.

| Symptom | Cause | Where |
|---|---|---|
| `llama_model_loader: failed to load model` on a ternary GGUF, 114 ms in | `PTQ1_0`/`PQ2_0` need the PrismML llama.cpp fork; stock llama.cpp refuses and says nothing useful | Finding 15 |
| Model answers correctly but `-ngl 99` does nothing and wired stays at baseline | Metal shader compile failed on M5; set `GGML_METAL_TENSOR_DISABLE=1` | Finding 15 |
| An unattended benchmark is ~20x slower overnight | macOS Idle Sleep cycling 900 s at a time — an active Metal workload is not activity. The runners in `bench/` now hold the assertion themselves | Finding 15 |
| Model answers in prose, "I will now use the tool X", and never calls it | Low-bit build with reasoning off and a vague prompt — any one of: more bits, `--reasoning on`, or a specific instruction | Finding 16 |
| Model loads, then every request returns `Compute error` after `kIOGPUCommandBufferCallbackErrorOutOfMemory` | The compute buffer, not the KV cache: it grows with `ubatch × context`. Inkling-2-Mini wants 6.5 GB at 64k; `-ub 256` halves it | Finding 18 |
| `HTTP 500: Failed to parse tool call arguments as JSON` on the request after a length stop | The output budget ran out inside a tool call and the harness replayed the truncated arguments; llama.cpp 1.1.0 refuses to parse its own history | Finding 18 |
| Agent stops after a long thinking block, no tool call, `finish_reason: length` | The reasoning block used up the whole output budget. Raise `max_tokens` above 4,096 — both 35B-A3B models hit this once in six | Finding 17 |
| `Model type nanbeige not supported` | LM Studio's MLX runtime predates the architecture; upstream llama.cpp runs it | Finding 6 |
| `llama-server exited before becoming healthy, exitCode=1` | LM Studio's bundled llama.cpp is too old — `lms runtime update` still says "up-to-date" | Finding 6 |
| `<\|channel>thought` repeating until the token limit | LM Studio's MLX path does not strip Gemma 4's channel markers; GGUF does | Finding 6 |
| `The number of tokens to keep from the initial prompt is greater than the context length` | LM Studio silently capped the context at load — check the `CONTEXT` column of `lms ps` | Finding 4 |
| Model loads fine but `lms ps` shows less context than requested | KV cache does not fit; recompute with `tools/kvcalc.py` | Finding 4 |
| Desktop flickers while a model generates | Wired memory past ~80 %; WindowServer is starved. Save and unload | Finding 10 |
| `panic ... @IOGPUGroupMemory.cpp` after a long agent session | Unresolved Apple IOGPU defect, triggered by unbounded KV growth | Finding 10 |
| `opencode run` hangs, or exits instantly with code 0 and an empty log | `permission` defaults to `ask`; without a TTY it gets EOF | Finding 12 |
| Agent rambles instead of calling tools | Sampling (`temp 0.3` without `top_k`/`top_p`) on a fragile model, or too many tools offered | Findings 3, 7 |
| OpenCode compacts constantly, `edit` then fails with "Could not find oldString" | Its compaction threshold is `context - output`; a large `output` reservation eats the working context | Finding 13 |
| `cache.read` / `cache.write` always 0 against LM Studio | Reporting gap, not absent caching — watch prompt throughput instead | Finding 13 |
| `lms get` reports success but nothing downloaded | It returns exit code 0 on failure — check file sizes | Finding 12 |
| `hf download` aborts instantly, target directory stays at 4 KB | `HF_HUB_ENABLE_HF_TRANSFER=1` set but `hf_transfer` not installed | Finding 12 |
| Wired memory far higher than weights + KV | LM Studio's `PARALLEL` holds the KV cache per slot — use `--parallel 1` | Finding 7 |
| A ~16 GB quant refuses to load, a ~14 GB one is fine | Guardrail threshold, not a hard limit — recompute with `tools/kvcalc.py` before blaming the model | Findings 4, 5 |
| Tool calls parse as zero against a Qwen3.6 model | Qwen3.6 emits nested XML (`<function=..><parameter=..>`), not the Qwen3-era JSON form | Finding 14 |
| A bench run dies with `StopIteration` mid-task | The model invented a tool name; `next()` without a default in the harness took the run down | Finding 14 |
| Streaming MoE runtime benchmarks well but feels far slower in an agent loop | Decode cost and agentic cost differ by ~3x — every turn re-prefills with cold experts | Finding 14 |

**Models measured here:** gpt-oss-20b · Qwen3.5-9B · Qwen3.8-27B · Qwen3.6-35B-A3B · Qwen3.6-27B ·
Devstral-Small-2-24B · Gemma 4 12B · Gemma 4 26B-A4B · Nanbeige4.2-3B · Inkling-2-Mini · MedGemma 2 26B-A4B
**Runtimes:** MLX · llama.cpp · TurboFieldfare (SSD expert streaming) · edge0 (streaming MoE)
**Harnesses:** OpenCode · Hermes Agent · [jaja](https://github.com/DG1001/jaja) · a purpose-built 180-line Python loop
**Hardware:** Apple M5 Pro, 24 GB unified memory, macOS 26.6

## `tools/kvcalc.py` — will it fit?

Reads `config.json`, counts the layers that actually cost KV cache, and works out what
is left at your context length.

```bash
python3 tools/kvcalc.py mlx-community/gpt-oss-20b-MXFP4-Q8 --ram 24 --context 32768
```

```
  Attention     layer_types: 12 of 24 full-attention
  KV cache      24.0 KB/token
  Weights       12.08 GB
  + KV @ 32768   0.81 GB
  + Overhead     2.50 GB
  = total       15.38 GB of 24 GB  ->  64 %
  Verdict       comfortable
```

The same for Devstral, which has no sliding-window layers:

```bash
python3 tools/kvcalc.py mistralai/Devstral-Small-2-24B-Instruct-2512 \
    --ram 24 --context 16384 --weights 14.39
```

```
  Attention     no sliding window: all 40 layers cost KV
  KV cache      160.0 KB/token          <- 6.7x as much
  = total       19.57 GB of 24 GB  ->  82 %
  Verdict       critical
```

The prediction held: the tool says 15.38 GB for gpt-oss, measured was 16.11 GB.

Always point it at the **quantisation you actually load**, not the original repo —
otherwise you are computing with bf16 sizes.

## The benchmark

Two tasks, both machine-verifiable, both runnable against any OpenAI-compatible endpoint.

### Repair task — the meaningful one

An ISO-8601 duration parser with 22 tests, 7 of them failing, from three independent
bugs in different places: a missing feature (week designators absent from both the regex
*and* the unit table), a crash (`int()` on fractional values), and a logic error (sign
captured but never applied).

```bash
export LLM_URL=http://127.0.0.1:1234/v1/chat/completions
python3 bench/realagent.py <model-id> /tmp/run1
```

Verification is the test suite itself. The runner additionally checks that
`test_duration.py` is byte-identical afterwards — editing the tests is the obvious
shortcut, and models take it.

Output is a single JSON line:

```json
RESULT {"steps": 8, "tool_calls": 7, "schema_errors": 0, "bash_calls": 6,
        "write_calls": 1, "tests_before": "15/22 passing",
        "tests_after": "22/22 passing", "all_green": true,
        "tests_untouched": true, "wall_s": 63.0}
```

### Synthetic task — measures the effect of prompt size

The same trivial task, once with a one-sentence prompt and once with ~5,600 tokens of
agent instructions:

```bash
python3 bench/miniagent.py <model-id> /tmp/run_small small
python3 bench/miniagent.py <model-id> /tmp/run_large large
```

This is the test that separated the models.

### Configuration

Everything through environment variables:

| Variable | Default | Purpose |
|---|---|---|
| `LLM_URL` | `http://127.0.0.1:1234/v1/chat/completions` | endpoint |
| `MAX_TOK` | 4096 | `max_tokens` |
| `TEMP` / `TOP_P` / `TOP_K` / `REP_PEN` | 0.6 / 0.95 / 20 / 1.05 | sampling |

`TOP_K=0` omits `top_p`, `top_k` and `repetition_penalty` **entirely** — that reproduces
the broken configuration which made one model unusable and did not bother another at all.

## What the harness deliberately does itself

It validates tool-call arguments against the declared schema rather than trusting the
agent framework. That is why it exists: the investigation started with `SchemaError`
messages from OpenCode, and the framework turned out to be the cause twice. A harness
with no layer in between separates model behaviour from tool behaviour.

Result across the whole series: **one malformed tool call in 302.**

## Requirements

Python 3.9 or newer, no dependencies beyond the standard library. `kvcalc.py` needs
network access for HF model IDs but also works with local paths.

## Layout

```
bench/          harness and tasks
  agentlib.py     core: payload building, schema validation, tool execution
  realagent.py    repair task
  miniagent.py    synthetic task, prompt-size comparison
  task/           the broken ISO-8601 parser and its test suite
tools/
  kvcalc.py       memory footprint from config.json
  install_supervisor.sh   restart watchdog for TurboFieldfare's installer
configs/
  opencode.example.json   providers for LM Studio and TurboFieldfare
report/           the full write-up (Markdown and HTML)
results/          raw numbers from every measurement
```

## Limits of these measurements

One machine, one day, six runs per configuration. Enough to tell 3/6 from 6/6, not
enough to tell 5/6 from 6/6. Treat single-run differences as noise.

The repair task is real but small — one module, three bugs, a test suite that runs in
milliseconds. It says nothing about a refactor spanning twenty files.

The report contains a section listing thirteen conclusions that had to be retracted during
the investigation. It is there because the pattern transfers better than the individual
results: seven of the thirteen were tooling behaviour mistaken for model behaviour.

## Licence

MIT, see [LICENSE](LICENSE).
