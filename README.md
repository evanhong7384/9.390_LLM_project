# 9.390 LLM Intuitive Physics Project

Evaluating whether small LLMs (Qwen3 0.6B, 1.7B, 4B) understand intuitive physics via prompting, surprisal, and probing.

## Repository Structure

- `intuitive_physics_examples.csv` — 50 minimal pairs of physically expected vs. unexpected sentences
- `Qwen3_0_6B_llm_cognitive_evaluation.ipynb` — Experiment notebook for Qwen3-0.6B for prompting, surprisal, and probing
- `Qwen3_1_7B_llm_cognitive_evaluation.ipynb` — Experiment notebook for Qwen3-1.7B for prompting, surprisal, and probing
- `Qwen3_4B_llm_cognitive_evaluation.ipynb` — Experiment notebook for Qwen3-4B for promting, surprisal, and probing
- `LLMProjectEvan.pdf` — Final project report
- `Results/` — All output figures
  - `Method1_Results/` — Prompting accuracy across three model sizes
  - `Method2_Results/` — Surprisal comparison plots across three model sizes
  - `Method3_Results/` — Probing accuracy across layers per model
  - `Qwen3_*_all3.png` — Cross-method comparison summaries per model across the three test methods(prompting, probing, and surprisal)
  - 
