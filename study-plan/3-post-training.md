# 3. Post-training

SFT, DPO and GRPO: how a trained model is made better at a task.

## Steps

- [ ] Fine-tune a small open model (SFT)
- [ ] Learn DPO and write its loss yourself
- [ ] Learn GRPO and train on a task where answers can be checked
- [ ] Compare before and after on the same test set

**Done when** you can show what improved and explain why.

**Idea to decide later:** train the model behind your topic 2 agent to search better, and score it with the same test set. That makes one project you can show.

## Use

- Main: [rlhfbook.com](https://rlhfbook.com/)
- Code reference: [Hugging Face TRL](https://huggingface.co/docs/trl)
- Papers: [DPO](https://arxiv.org/abs/2305.18290), [GRPO (DeepSeekMath)](https://arxiv.org/abs/2402.03300)
