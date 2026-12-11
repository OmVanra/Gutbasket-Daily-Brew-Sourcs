# Daily Brew take-home

**Om Vanra · Gutbasket Associate Software Engineer Internship · Parts B and C**

Brew Buddy compares the assignment’s full-KB baseline with BM25 retrieval and fixed handoffs. The Delivery Desk uses indexed SQLite lookups to find a customer’s orders and prepare an editable reply.

## Run the Delivery Desk

With Python 3.10+ and no third-party packages, run from the repository root:

```bash
python -m support.app
```

Open [127.0.0.1:8000](http://127.0.0.1:8000). Search for `DB10231` to see both Asha orders, or `BD900000` for a late shipment. Select ticket `T503` to see the multiple-open-ticket flag and edit or copy its reply. `python -m support.generate` rebuilds the 1,000-order dataset and six tickets from a fixed seed. Use `python -m unittest discover -s tests -v` to run the regression suite.

The default demo clock is 26 November 2026, 13:00 IST. Override it using `--as-of 2026-11-26T13:00:00`. The brief’s orders have no dispatch timestamp, so the synthetic fixture supplies a `shipped_at` value for the relevant sample rows. Delays are measured from dispatch and require strictly more than seven days with status `shipped`. Editable replies survive switching tickets within the page. The tool copies text for agent review, with no external messaging integration.

## Run Brew Buddy

You can reproduce the published metrics table from the saved results in seconds:

```bash
python evaluate.py --report-only
```

To rerun inference, install the Python adapter and download the [Qwen2.5-1.5B-Instruct Q4_K_M GGUF](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF/blob/main/qwen2.5-1.5b-instruct-q4_k_m.gguf) into `models/`. The roughly 1.1 GB download and a first-time native build can take longer than five minutes on some machines. If a compatible build toolchain is available, run:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell alternative: .venv\Scripts\Activate.ps1
python -m pip install -r requirements-model.txt
python evaluate.py
```

If you use another path, set the `BREW_MODEL` environment variable before running the evaluator. `BREW_THREADS` controls CPU threads. See [`.env.example`](.env.example). Run `python baseline.py` for just the assignment baseline. A fresh run replaces raw result JSON. Recheck the per-answer grades if new outputs differ from the graded run.

## Part B results

Brew Buddy used **78.7% fewer input tokens**, skipped **5 of 15 model calls**,
and improved from **8 to 11 good answers** on the same rubric. Average latency fell from
7.893 s to 2.006 s on the test machine. Both versions still missed the final brewing step,
refrigeration details for the Hinglish storage question, the instant coffee caffeine
amount, and the discount percentage and code.

| Version | Avg input tokens | Avg output tokens | Est. ₹ / 1,000 | Avg latency (s) | Good / 15 |
|---|---:|---:|---:|---:|---:|
| Baseline | 979.7 | 30.7 | 0.00 | 7.893 | 8 |
| Optimized | 208.5 | 19.3 | 0.00 | 2.006 | 11 |

### Method

- Both versions used the same 15 questions, model weights, context size (4,096), seed (42), greedy decoding, and generation cap (120 tokens). The paired runner warms the model once, alternates version order, and resets the model’s reusable prompt state before each call.
- Latency includes KB loading or retrieval, prompt assembly, and generation. It excludes model startup. This run used Python 3.12 on an x86-64 Intel Xeon Platinum 8573C with six inference threads, CPU only. Local latency varies by machine. The model file’s SHA-256 is `6a1a2eb6d15622bf3c96857206351ba97e1af16c30d7a74ee38970e434e9407e`.
- Input and generated token counts come from the local inference runtime, including chat framing in prompt counts. Fixed replies count as zero model tokens. All 15 questions contribute to each average.
- Local inference incurred ₹0 in provider charges. Compute and electricity were outside this estimate. At a metered tariff, **₹ per 1,000 questions = (mean input tokens × input ₹/million + mean output tokens × output ₹/million) × 1,000 / 1,000,000**. For illustrative rates, run `python evaluate.py --report-only --input-price 10 --output-price 40`.
- Codex inspected each output against the [expected answers](eval/expected.md) using the same rubric. See [row-level grades and reasons](eval/grades.json), [baseline output](results_baseline.json), and [optimized output](results_optimized.json). Pilot feedback shaped the final rules and prompt, so this 15-question comparison is a development benchmark. It does not establish performance on unseen customer questions.

### Why retrieval

BM25 was a lightweight choice for 17 entries, stable product terms and recognizable Hinglish variants. Each model-backed request sends up to three relevant entries. Fixed responses handle recognized medical questions, explicit order-status requests and queries with zero matching entries. This reduces model calls while keeping live order data outside the assistant. Keyword rules can miss paraphrases or match irrelevant text. The next evaluation would target both cases.

### Dubai expansion

Tag entries and policy values by market. Keep brewing and generic storage entries shared. Select the UAE context from the storefront before retrieval and resolve local delivery windows, prices and offers from its market config. Use Arabic and English query variants, validate AED formatting and RTL presentation, and keep a separate market-specific evaluation set to catch policy leakage.

## Part C at 1 lakh orders

An exact search should stay practical at 100,000 orders if indexes fit the workload. SQLite uses its primary-key index for order ID, a partial unique index for non-empty AWBs, and `(customer_phone, created_at DESC, order_id DESC)` for ordered customer history. `EXPLAIN QUERY PLAN` confirmed indexed searches on all three lookup paths. The phone-based history is a range read, so work also grows with the number of results returned. At 100,000 rows I would measure p95 latency and paginate histories and large ticket queues.

## With another week

- Collect a separate evaluation set with unseen Hinglish and ambiguous questions, review a sample with support staff, and compare with a larger model before any production rollout.
- Add agent sign-in, role-based access and audit history. Store drafts per ticket and agent so agents can safely resume them after reload. Then verify timestamp handling and courier data with a real tracking feed.

See [AI_NOTES.md](AI_NOTES.md), [AGENTS.md](AGENTS.md), and the [session excerpts](ai-logs/01-codex-session.md) for the implementation decisions and pilot failures.
