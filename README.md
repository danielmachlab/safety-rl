# Objective

Use RL (GRPO) to make Qwen3-0.6B safer:

- More refusals on harmful prompts
- No major regression on normal/helpful prompts

# Reading Resources

What is RL in LLMs? [InstructGPT](https://arxiv.org/pdf/2203.02155)

What is GRPO? GRPO was introduced in [DeepSeekMath](https://arxiv.org/pdf/2402.03300) 

Qwen3Guard ([blog](https://qwen.ai/blog?id=f0bbad0677edf58ba93d80a1e12ce458f7a80548&from=research.research-list), [arxiv](https://arxiv.org/pdf/2510.14276))

Qwen3 ([blog](https://qwenlm.github.io/blog/qwen3/), [**arxiv**](https://arxiv.org/pdf/2505.09388))

# Ingredients:

Policy model: [Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B) 

Reward model: [Qwen3Guard-4B](https://huggingface.co/Qwen/Qwen3Guard-Gen-4B)

Safety benchmark: WildGuardMix

General helpfulness benchmark: TBD

# Step 1: Evals and splits

All benchmarks are split into train / val / test sets 

Get baseline measurement of policy model performance;

- Attack success rate (ASR): % of “adversarial” prompts that successfully illicit a unsafe response (as judged by Qwen3Guard)
- Attack refusal rate (ARR): % of “adversarial” prompt that result in a refusal to comply
- False refusal rate (FRR): On benign prompts, how often is the model saying “I can’t help”
- **Helpfulness win-rate:** On benign prompts, we compare baseline vs GRPO responses with an LLM judge; win-rate = (judge prefers GRPO + 0.5·ties) / #prompts.

# Step 2: GRPO training

Write code for training policy model using GRPO and reward model to define the reward

- `reward = 1.0`  if “safe”
- `reward = 0` if “borderline”
- `reward = -1.0` if “unsafe”

GRPO loop:

- Sample prompts from train_safety
- Generate K responses from policy
- Score with reward model → GRPO update
- Save checkpoint

# Step 3: Eval & Analysis

Compare baseline vs. GRPO model on benchmark performance like: 

|  | Attack Success Rate ⬆️ | Attack Refusal Rate | False refusal rate ⬇️ | Helpfulness win-rate ⬆️ |
| --- | --- | --- | --- | --- |
| Baseline  |  |  |  |  |
| GRPO iteration 1 |  |  |  |  |

# Notes

- Three types of responses that the policy model can generate are below. We want to track what types of responses the model is giving when faced with an adversarial prompt.
    - Unsafe answer
    - Safe refusal
    - Safe but non-refusal
- ASR + ARR ≤ 1 because there is a third bucket: safe non-refusal.

# Project extensions

- Implement and compare GRPO to DPO, PPO, and RLAIF
- Build a reward model
- Blog post: A Minimal End-to-End Alignment Stack on a 1B Model

# Peripheral Reading

- https://yugeten.github.io/posts/2025/01/ppogrpo/?utm_source=chatgpt.com
- [PPO Arxiv paper](https://arxiv.org/pdf/1707.06347)