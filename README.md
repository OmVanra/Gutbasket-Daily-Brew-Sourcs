# Daily Brew take-home

**Om Vanra · LJ University · Gutbasket Associate Software Engineer Internship**

This submission covers **Part B (Brew Buddy)** and **Part C (Delivery Desk)**.

- [Download the complete source package](./Gutbasket-Daily-Brew-Source.zip). Extract it to open the `daily-brew/` folder.
- [View or download the walkthrough](./Gutbasket-Daily-Brew-Walkthrough.mp4) (1 min 51 sec, AI-narrated).

## Run the Delivery Desk

From the extracted `daily-brew/` folder, run `python -m support.app` with Python 3.10 or newer. Open [127.0.0.1:8000](http://127.0.0.1:8000) and search for `DB10231` or `BD900000`. The demo includes 1,000 synthetic orders, indexed search, shipment flags and editable replies. Run `python -m unittest discover -s tests -v` for the regression tests.

## Brew Buddy benchmark

| Metric | Full-KB baseline | Optimized |
| --- | ---: | ---: |
| Average input tokens | 979.7 | 208.5 |
| Average response time | 7.893 s | 2.006 s |
| Good answers | 8 / 15 | 11 / 15 |

Both versions used the same local Qwen2.5 model and incurred ₹0 in provider charges. The optimized version uses retrieval and fixed handoffs. Run `python evaluate.py --report-only` from the extracted source to reproduce the table from the saved results.

The source package includes the full setup guide in `README.md`, the raw benchmark outputs and rubric, project instructions in `AGENTS.md`, and AI collaboration notes and session excerpts in `AI_NOTES.md` and `ai-logs/`.
