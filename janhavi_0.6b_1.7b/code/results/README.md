# Results (small summary files only)

Copy these from Turing (`/scratch/$USER/ultron/<OUT_DIR>/`) for each run (shared_0.6B, shared_1.7B):

- `config.json`, `d2_config.json` - settings used
- `comparison*.json`, `comparison_D2.json` - U / F / premature counts and bootstrap results
- `eval_*.jsonl` - per-problem outputs (only if small)
- `predictions.txt` - predictions written before the results

Do not copy model adapters (`adapter_*`), teacher scores (`*.pt`) or the Hugging Face cache.
