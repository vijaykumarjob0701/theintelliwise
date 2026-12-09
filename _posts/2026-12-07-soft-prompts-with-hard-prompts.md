---
title: "Soft Prompt vs LoRA vs QLoRA: When to Use Which, With Real Numbers"
date: 2026-12-07 03:00:00 +0000
tags: [llm, prompt-tuning, soft-prompts, lora, qlora, peft, fine-tuning, kaggle, qwen]
excerpt: "A podcast-style chat comparing soft prompts, LoRA and QLoRA on the same support ticket routing task. Same data, same labels, same test set. Real numbers, situation tables, and what industry uses."
card_image: /assets/images/soft-prompts-with-hard-prompts/07-soft-vs-lora.gif
permalink: /posts/soft-prompts-with-hard-prompts/
---

<div class="callout">
<p><strong>How to use this post</strong></p>
<ul>
<li>This is a <strong>podcast-style dialogue</strong>. Kiran is a backend developer who has written a lot of prompts. Divya is a senior ML engineer. A summary box sits at the end if you want the short version.</li>
<li>The running example is a real one: <strong>routing customer support messages</strong> of an online shop into 11 teams. The data is the public <a href="https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset" target="_blank" rel="noopener">Bitext customer support dataset</a> (CDLA-Sharing-1.0).</li>
<li>The models are <a href="https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct" target="_blank" rel="noopener">Qwen2.5-0.5B-Instruct</a> and <a href="https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct" target="_blank" rel="noopener">Qwen2.5-1.5B-Instruct</a>. Both are open-weight, Apache-2.0, and download without any sign-up.</li>
<li>The soft prompt numbers come from one run of the Kaggle notebook on a free T4 GPU (PEFT 0.21.2, transformers 5.20.2). The LoRA and QLoRA numbers come from a second run on a Google Colab T4 GPU, with the same data, split, seeds and scoring (PEFT 0.22.0, transformers 5.24.1, bitsandbytes 0.50.2). The notebook is on <a href="https://www.kaggle.com/code/vijaykr0701/soft-prompt-tuning-ticket-router" target="_blank" rel="noopener">Kaggle</a>, and a copy sits next to this post.</li>
<li>I checked the theory against <a href="https://arxiv.org/abs/2104.08691" target="_blank" rel="noopener">Lester, Al-Rfou and Constant (2021)</a>, <a href="https://arxiv.org/abs/2101.00190" target="_blank" rel="noopener">Li and Liang (2021)</a>, <a href="https://arxiv.org/abs/2110.07602" target="_blank" rel="noopener">Liu and others (P-Tuning v2, 2022)</a> and the <a href="https://huggingface.co/docs/peft/main/en/conceptual_guides/prompting" target="_blank" rel="noopener">Hugging Face PEFT soft prompts guide</a> and its <a href="https://huggingface.co/docs/peft/main/en/package_reference/prompt_tuning" target="_blank" rel="noopener">prompt tuning reference</a>.</li>
<li>This post keeps the same link as before (<code>/posts/soft-prompts-with-hard-prompts/</code>). Episodes 1 to 8 explain soft prompts. Episodes 9 to 13 compare them with LoRA and QLoRA. For the wider family (LoRA, QLoRA, adapters) in more depth, see <a href="https://blogs.theintelliwise.com/posts/peft-lora-qlora-guide/" target="_blank" rel="noopener">the PEFT, LoRA and QLoRA guide</a>.</li>
</ul>
</div>

**Colour code used in every picture and table:**
<span style="background:#dbeafe;color:#1e40af;font-weight:600;padding:1px 7px;border-radius:4px">Hard prompt</span>
<span style="background:#ffedd5;color:#c2540a;font-weight:600;padding:1px 7px;border-radius:4px">Soft prompt</span>
<span style="background:#d4f0e4;color:#0d7a45;font-weight:600;padding:1px 7px;border-radius:4px">Hard + soft</span>
<span style="background:#ede9fe;color:#6d28d9;font-weight:600;padding:1px 7px;border-radius:4px">LoRA</span>
<span style="background:#cffafe;color:#0e7490;font-weight:600;padding:1px 7px;border-radius:4px">QLoRA</span>
<span style="background:#e8e4de;color:#5f574d;font-weight:600;padding:1px 7px;border-radius:4px">Frozen model</span>

## The short story, numbers first

Same tickets, same labels, same test set. Only the method changes: soft prompt, LoRA, or QLoRA. Here is what we found.

- **LoRA + hard prompt (LH) is best everywhere.** At 2 per category: 88.7% on 0.5B and 90.8% on 1.5B. At 8: 97.0% and 97.0%.
- **With very few labels, a soft prompt plus the hard prompt beats plain LoRA.** At 2 per category, hard + soft (D) got 79.9% / 82.2%, plain LoRA 73.0% / 77.7% (0.5B / 1.5B).
- **From 8 labels per category, LoRA is ahead of the soft prompts.** Plain LoRA 95.5% / 96.1%, best soft prompt 93.0% / 91.7%.
- **QLoRA is close to LoRA and uses the least GPU memory:** 1.3 GB / 2.2 GB.
- **Soft prompts are the tiniest:** 25,984 trained numbers on 0.5B, file 102 KB. LoRA trains 1,081,344 numbers, file 4.1 MB.
- **Industry mostly uses LoRA.** Cloud tuning services, serving engines and most PEFT users pick LoRA. Soft prompt support has been removed from some big tools. See Episode 11.

<span style="color:#5f574d">Read with care: 440 test messages, 3 seeds at 2 and 8 per category, one seed at 64, and two platforms (Kaggle for soft prompts, Colab for LoRA).</span>

<details>
<summary>Earlier short story: soft prompts only</summary>

A frozen **Qwen2.5-0.5B** model with a hand-written prompt routes only **38.4%** of 440 unseen support tickets to the right team. Train a soft prompt of just **25,984 numbers** and the same model reaches **90.3% to 99.1%** (8 to 64 examples per category).

- **Hard prompt only, 0.5B:** 38.4% correct. 46.1% of its answers were not a valid team name at all.
- **Hard prompt only, 1.5B:** 68.0% correct, 17.0% invalid.
- **Soft prompt, 0.5B:** 90.3% to 93.0% with 8 examples per category, 97.5% to 99.1% with 64. Trainable: 25,984 numbers, which is 0.0053% of the model.
- **Hard + soft helps most when labels are very few.** With 2 examples per category on 0.5B: **79.9%** (hard + soft) against **65.5%** (soft only). On 1.5B: 82.2% against 63.4%.
- **At 64 per category the gap closes.** On 0.5B: 98.0% against 97.5%, a gap of only 0.5 points. On 1.5B soft-only still trails by 6.1 points, but starting the soft prompt from words (C) gets 99.5%.
- **Not everything worked.** Setup E (hard + soft from words) was unstable on the 1.5B model. Its seeds ranged from 60.7% to 92.3% at 8 per category.
- **Cost:** training took about 21 s (soft only) or 85 s (hard + soft) on 0.5B, and 47 s or 196 s on 1.5B, on a free Kaggle T4. Peak GPU memory was about 4.1 GB (0.5B) and 11.0 GB (1.5B).

<span style="color:#5f574d">Read the numbers with care: the test set has 440 messages, so one message is 0.23 points. Seeds change the 2-per-category results by as much as 24 points (setup C on 0.5B), and by 54 points for setup E on 1.5B, so look at the min and max, not only the mean. The 64-per-category results use one seed.</span>

![Accuracy bars for the five setups on both models, drawn from the real Kaggle run. Hard only is 38.4% on 0.5B and 68.0% on 1.5B. Soft prompts reach the 90s.]({{ '/assets/images/soft-prompts-with-hard-prompts/04-results.gif' | relative_url }})

</details>

---

## Episode 1: "I already write prompts. What is a soft one?"

**Kiran:** I write prompts every day. System prompt, rules, a few examples. My manager now says "try soft prompts". Is this a new prompt template?

**Divya:** No. What you write is a **hard prompt**. It is made of real words. The model turns each word into a list of numbers, called an embedding, and reads those numbers.

**Kiran:** Okay. So the model never sees my words, only the numbers.

**Divya:** Correct. A **soft prompt** skips the words. We put a few extra slots of numbers in front of the input, and we let training choose those numbers. No human writes them. They are learned from labelled examples.

**Kiran:** Give me a simple picture.

**Divya:** Think of a new joiner in your support team. A hard prompt is a note you write for them in English: "refund questions go to the refund team". A soft prompt is a note written in the model's own internal language. You cannot read it. But the model reads it better than your English note, because it was written by checking hundreds of real tickets and fixing the note each time it got one wrong.

![Hard prompt tokens are fixed points that are real words. Soft prompt vectors start somewhere and move during training to points between the words.]({{ '/assets/images/soft-prompts-with-hard-prompts/01-hard-vs-soft.gif' | relative_url }})

**Kiran:** So the soft prompt can sit "between" words?

**Divya:** Yes. That is the main trick. A hard prompt can only use points that exist in the vocabulary. A soft prompt can use any point. So it has more freedom to say exactly what the model needs.

| | <span style="color:#1e40af">Hard prompt</span> | <span style="color:#c2540a">Soft prompt</span> |
| --- | --- | --- |
| Made of | Real tokens from the vocabulary | Free vectors (same size as a token embedding) |
| Who writes it | You | Training, using labelled examples |
| Readable | Yes | No |
| Needs training data | No | Yes, even a few examples per class help |
| Needs model weights on your side | No, works with any API | Yes, you need the embeddings and gradients |
| Changes the model | No | No. The model stays frozen |

---

## Episode 2: "What exactly gets trained?"

**Kiran:** If the model is frozen, what are we training? It sounds like fine-tuning with a new name.

**Divya:** It is a kind of fine-tuning, but a very small one. With prompt tuning we train **only the soft prompt matrix**. In my notebook it is 29 virtual tokens. Each token is one vector of the model's hidden size.

| Model | Hidden size | Soft prompt size | Model size | Share that trains |
| --- | --- | --- | --- | --- |
| Qwen2.5-0.5B-Instruct | 896 | 29 x 896 = 25,984 numbers | 494 million numbers | 0.0053% |
| Qwen2.5-1.5B-Instruct | 1536 | 29 x 1536 = 44,544 numbers | 1,544 million numbers | 0.0029% |

**Kiran:** That is tiny.

**Divya:** Yes. The saved soft prompt file for the 1.5B model is about 174 KB. The model itself is about 3 GB in half precision. One frozen model can serve many tasks. You only swap the small soft prompt per task.

![The soft prompt and the message go into the frozen model. The loss is computed, the gradient flows back through the frozen model, and only the soft prompt is updated.]({{ '/assets/images/soft-prompts-with-hard-prompts/03-only-the-prompt-trains.gif' | relative_url }})

```mermaid
flowchart LR
    SP["Soft prompt<br/>29 learned vectors"]:::soft --> CAT["Concatenate"]
    MSG["Customer message<br/>(token embeddings)"]:::frozen --> CAT
    CAT --> LLM["Qwen2.5<br/>frozen weights"]:::frozen
    LLM --> OUT["Predicted category"]
    OUT --> LOSS["Loss vs correct category"]
    LOSS -. "gradient" .-> SP
    classDef soft fill:#ffedd5,stroke:#c2540a,color:#7c2d12
    classDef frozen fill:#e8e4de,stroke:#968e84,color:#2c2416
```

**Kiran:** Is this the same as prefix tuning or P-tuning?

**Divya:** Same family, different depth.

| Method | Where the learned vectors go | Notes |
| --- | --- | --- |
| **Prompt tuning** (Lester and others, 2021) | Only at the input, in front of the token embeddings | The simplest. What this post uses (`PromptTuningConfig` in PEFT) |
| **Prefix tuning** (Li and Liang, 2021) | Learned key and value vectors at every layer | More capacity. About 0.1% of parameters in the paper. Li and Liang trained the prefix through a small MLP, because direct optimisation was unstable, and kept only the final prefix vectors at inference |
| **P-tuning** (Liu and others, 2021) | Input level, but the vectors come from a small prompt encoder (LSTM or MLP) | Encoder helps training stability |
| **P-Tuning v2** (Liu and others, 2022) | Deep prompts at every layer, tuned for understanding tasks | Matches fine-tuning across model sizes with 0.1% to 3% tuned parameters. It found that the MLP reparameterisation helps on some tasks and hurts on others |

**Divya:** One honest point from the original paper. Lester and others compared prompt tuning with **full model tuning** (training all the weights) on T5 models and the SuperGLUE benchmark. The gap between the two closed as the model grew, and at T5-XXL (11B) prompt tuning matched full model tuning. Please note what this does not say. It is not a comparison with a hand-written prompt, and it is not about my kind of classification task. On small T5 models the paper saw a clear gap to full tuning. So I did not expect much from a 0.5B model. The results below were a pleasant surprise, but remember this is a narrow, easy-ish task, and I never compared against full fine-tuning here.

**Kiran:** Did you train it the same way as the paper?

**Divya:** No, and that matters if you read the paper next to my numbers. Lester and others trained for about 30,000 steps with Adafactor, a constant learning rate of 0.3 and batch size 32. Their best configuration used a prompt of 100 tokens. My run used **200 steps, AdamW, learning rate 0.03 with warmup, and 29 tokens**. Those are my settings for a cheap free-GPU run. They are not "the paper default", so do not copy 200 steps as a rule.

---

## Episode 3: "Show me on a real problem"

**Kiran:** Okay, show me something real. Not sentiment on movie reviews.

**Divya:** Support ticket routing. A shop gets thousands of messages. Each must go to one of 11 teams. If routing is wrong, the customer waits.

| Category | What it means (from the dataset intents) | Example message from the data |
| --- | --- | --- |
| ACCOUNT | create, delete, edit or switch an account, recover a password, registration problems | "I need help closing a platinum account" |
| CANCEL | the cancellation fee | "I have to see the early exit penalty, I need help" |
| CONTACT | reach customer service or a human | "I don't know how to chat with an agent" |
| DELIVERY | delivery options, how long delivery takes | "where do I check what damn shipment options are available?" |
| FEEDBACK | complaint or review | "coulduhelp me leave feedback for a product" |
| INVOICE | check or get an invoice | "i have got to get my invoice #12588 can i get some help" |
| ORDER | place, change, cancel or track an order | "where to earn several of your product?" |
| PAYMENT | payment methods, payment problem | "i cant pay  inform of a problem with payment" |
| REFUND | refund policy, get or track a refund | "I try to see in what cases can I ask to be reimbursed" |
| SHIPPING | set up or change the shipping address | "have problems with a shipping address update" |
| SUBSCRIPTION | newsletter subscription | "tell me about cancel the newsletter subscription" |

**Kiran:** Some of these look confusing. "Cancel my order" is ORDER, but "what is the cancellation fee" is CANCEL?

**Divya:** Exactly. And DELIVERY is about delivery time and options, but SHIPPING is about the shipping address. These are the company's own rules. A general model cannot guess them. So I wrote them into the hard prompt.

<div style="border-left:4px solid #1e40af;background:#eff6ff;padding:10px 14px;margin:12px 0">
<p style="margin:0 0 6px 0;color:#1e40af"><strong>The hard prompt (system message)</strong></p>
<pre style="background:transparent;margin:0;white-space:pre-wrap">You route customer support messages for an online shop.
Reply with exactly one category name from the list below and nothing else.

ACCOUNT: create, delete, edit or switch an account, recover a password, registration problems
CANCEL: questions about the cancellation fee
CONTACT: wants to reach customer service or a human agent
DELIVERY: delivery options or how long delivery takes
FEEDBACK: a complaint or a review
INVOICE: check or get an invoice or bill
ORDER: place, change, cancel or track an order
PAYMENT: payment methods or a payment problem
REFUND: refund policy, getting a refund, or tracking a refund
SHIPPING: set up or change the shipping address
SUBSCRIPTION: newsletter subscription</pre>
</div>

**Divya:** The split: 440 test messages (40 per category), never seen in training. For training I used tiny labelled sets: **2, 8 and 64 messages per category**. That is 22, 88 and 704 messages in total. For 2 and 8 per category I ran three seeds, each with a different random sample, because small sets are noisy.

---

## Episode 4: "Five setups, one frozen model"

**Kiran:** And what did you compare?

**Divya:** Five setups. The model and its weights are the same in all five. Only the beginning of the input changes.

![What the model reads in each setup: A has the hand-written instruction, B has only learned vectors, C has learned vectors that start from words, D and E have learned vectors plus the hand-written instruction.]({{ '/assets/images/soft-prompts-with-hard-prompts/02-what-the-model-reads.gif' | relative_url }})

| Setup | What goes in front of the message | Trained? |
| --- | --- | --- |
| <span style="color:#1e40af"><strong>A. Hard only</strong></span> | The hand-written system prompt above, in the chat template | No. Zero-shot |
| <span style="color:#c2540a"><strong>B. Soft only</strong></span> | 29 random soft tokens, then just `Message: ... Category:` | Only the soft prompt |
| <span style="color:#c2540a"><strong>C. Soft from words</strong></span> | Like B, but the soft tokens start as the embeddings of a short line: "Route this shop support message to one category: ACCOUNT CANCEL ..." | Only the soft prompt |
| <span style="color:#0d7a45"><strong>D. Hard + soft</strong></span> | 29 random soft tokens, then the full hard prompt and message | Only the soft prompt |
| <span style="color:#0d7a45"><strong>E. Hard + soft from words</strong></span> | Like D, but the soft tokens start from that short line | Only the soft prompt |

**Kiran:** So there are two ways to combine soft and hard?

**Divya:** Yes. One: keep the hard prompt in the input and add soft tokens in front (D). Two: use the hard prompt's words as the **starting point** of the soft prompt (C). E does both.

**Kiran:** Is starting from words a known trick?

**Divya:** Yes. Lester and others tried three starts: random, sampled words from the vocabulary, and the embeddings of the class labels. Class labels worked best on small models, then sampled vocabulary, then random. The gap vanished at T5-XXL. My setup C is close to their best one, but not the same. It starts from an instruction line that also contains the 11 class names. PEFT has a third option, `PromptTuningInit.SAMPLE_VOCAB`, which starts from randomly chosen real tokens. I did not try it in this run.

**Divya:** One more note about random start (B and D). The PEFT docs warn that randomly sampled soft tokens may fall outside the embedding manifold, which means they may sit in places where no real token embedding lives. That can make training harder for the frozen model. It may be one reason B was weaker than C on 1.5B at 2 per category. But D also starts from random vectors and did very well there, so I cannot say. I did not test it.

Same budget for every trained setup: 200 steps, batch size 8, AdamW, learning rate 0.03 with warmup, fixed seeds. Scoring is strict: the model generates a short answer, I take the first word, and it must exactly match the category name.

The core of the notebook is only a few lines with PEFT:

```python
from peft import PromptTuningConfig, PromptTuningInit, TaskType, get_peft_model

INIT_TEXT = ("Route this shop support message to one category: ACCOUNT CANCEL CONTACT DELIVERY "
             "FEEDBACK INVOICE ORDER PAYMENT REFUND SHIPPING SUBSCRIPTION.")

cfg = PromptTuningConfig(
    task_type=TaskType.CAUSAL_LM,
    num_virtual_tokens=29,                      # = number of tokens in INIT_TEXT
    prompt_tuning_init=PromptTuningInit.TEXT,   # RANDOM for setups B and D
    prompt_tuning_init_text=INIT_TEXT,
    tokenizer_name_or_path="Qwen/Qwen2.5-1.5B-Instruct",
)
model = get_peft_model(base_model, cfg)         # base_model weights stay frozen
model.print_trainable_parameters()              # trainable params: 44,544 for the 1.5B model
```

The training loop is a normal causal LM loop. The loss is only on the answer tokens (the category name), not on the prompt.

---

## Episode 5: "Okay, the numbers"

**Kiran:** Okay, the numbers. Start with the baseline. How does my hand-written prompt do?

**Divya:** Not great on the small model. Setup A on 0.5B gets **38.4%**. On 1.5B it gets **68.0%**. This is zero-shot, no training at all.

**Kiran:** That is very low for a prompt that lists all 11 teams with a description.

**Divya:** Part of it is the format, not the understanding. I score strictly: take the first word of the answer, and it must be exactly the team name. A lot of the hard-prompt answers are close but not exact. The 0.5B model says `CANCELLATION` when the team is `CANCEL`. The 1.5B model writes `SHIPING` (spelling error) or `REGISTERATION PROBLEM`. These count as wrong.

| Hard prompt only (A) | Correct | Invalid answer | Correct among valid answers |
| --- | --- | --- | --- |
| Qwen2.5-0.5B | 38.4% | 46.1% | 71.3% |
| Qwen2.5-1.5B | 68.0% | 17.0% | 81.9% |

**Divya:** So some of what a soft prompt learns is simply "answer with one of these 11 words". That is a real benefit in production, because your code needs an exact label. But please do not read the gap as "soft prompts are 60 points smarter".

![Accuracy bars for the five setups on both models.]({{ '/assets/images/soft-prompts-with-hard-prompts/04-results.gif' | relative_url }})

**Kiran:** Fine. Now the trained ones.

**Divya:** Here is the full table for the small model. Each cell is the mean accuracy over seeds, then the lowest and highest seed in brackets. For 64 per category I ran one seed only, so there is no spread to show.

**Qwen2.5-0.5B-Instruct** (accuracy on 440 unseen messages)

| Setup | 2 per class (3 seeds) | 8 per class (3 seeds) | 64 per class |
| --- | --- | --- | --- |
| <span style="color:#1e40af"><strong>A hard only</strong></span> (no training) | 38.4% | same | same |
| <span style="color:#c2540a"><strong>B soft only</strong></span> | 65.5% (63.2 to 69.1) | 90.3% (87.7 to 91.8) | 97.5% (1 seed) |
| <span style="color:#c2540a"><strong>C soft from words</strong></span> | 70.1% (58.6 to 82.3) | 93.0% (92.0 to 94.3) | 99.1% (1 seed) |
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 79.9% (73.4 to 83.6) | 92.0% (89.3 to 95.2) | 98.0% (1 seed) |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 71.7% (54.8 to 83.0) | 91.1% (90.0 to 92.3) | 97.5% (1 seed) |

**Qwen2.5-1.5B-Instruct** (accuracy on 440 unseen messages)

| Setup | 2 per class (3 seeds) | 8 per class (3 seeds) | 64 per class |
| --- | --- | --- | --- |
| <span style="color:#1e40af"><strong>A hard only</strong></span> (no training) | 68.0% | same | same |
| <span style="color:#c2540a"><strong>B soft only</strong></span> | 63.4% (55.9 to 77.5) | 88.3% (84.3 to 90.9) | 92.7% (1 seed) |
| <span style="color:#c2540a"><strong>C soft from words</strong></span> | 79.3% (73.2 to 85.5) | 90.5% (80.5 to 96.1) | 99.5% (1 seed) |
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 82.2% (79.1 to 86.6) | 91.7% (89.8 to 93.2) | 98.9% (1 seed) |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 69.6% (33.9 to 88.0) | 74.1% (60.7 to 92.3) | 98.2% (1 seed) |

**Kiran:** The spread at 2 per category is huge. C on 0.5B goes from 58.6% to 82.3%.

**Divya:** Yes. With 22 training messages the choice of those messages matters a lot. So I would not trust a single run at that size. That is why I ran three seeds and show the range.

- **0.5B, 8 and 64 per category:** every trained setup is between 87.7% (lowest seed) and 99.1%. The setups are within a few points of each other. With 440 test messages, a gap of 1 or 2 points is inside the noise.
- **0.5B, 2 per category:** the range is wide. Only D stays above 73% in all three seeds.
- **1.5B, 2 per category:** soft only (B) has a mean of 63.4%. That is lower than the hard prompt alone (68.0%). Two examples per category is too little to train from random vectors.

**Kiran:** What about wrong answers that are not even a team name? And what does it cost?

**Divya:** Here is the second table. Invalid means the first word was not one of the 11 names. Train time is for 200 steps, the average over runs. Peak GPU memory is the highest value reported by PyTorch (`max_memory_allocated`) during training.

**Qwen2.5-0.5B-Instruct**

| Setup | Invalid answers (2 / 8 / 64 per class) | Train time (200 steps) | Peak GPU memory |
| --- | --- | --- | --- |
| <span style="color:#1e40af"><strong>A hard only</strong></span> | 46.1% (same for all) | none | not measured |
| <span style="color:#c2540a"><strong>B soft only</strong></span> | 12.9% / 1.4% / 0.2% | about 21 s | 4.1 to 4.2 GB |
| <span style="color:#c2540a"><strong>C soft from words</strong></span> | 11.1% / 1.1% / 0.0% | about 21 s | 4.1 to 4.2 GB |
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 4.7% / 1.3% / 0.5% | about 85 s | 4.1 to 4.2 GB |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 7.7% / 1.4% / 0.7% | about 84 s | 4.1 to 4.2 GB |

**Qwen2.5-1.5B-Instruct**

| Setup | Invalid answers (2 / 8 / 64 per class) | Train time (200 steps) | Peak GPU memory |
| --- | --- | --- | --- |
| <span style="color:#1e40af"><strong>A hard only</strong></span> | 17.0% (same for all) | none | not measured |
| <span style="color:#c2540a"><strong>B soft only</strong></span> | 21.1% / 3.4% / 1.4% | about 47 s | 11.0 to 11.1 GB |
| <span style="color:#c2540a"><strong>C soft from words</strong></span> | 3.9% / 5.9% / 0.5% | about 47 s | 11.0 to 11.1 GB |
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 3.8% / 0.9% / 0.0% | about 196 s | 10.5 to 11.0 GB |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 3.3% / 5.2% / 0.5% | about 196 s | 10.5 to 11.0 GB |

**Divya:** Three things to notice.

- **Invalid answers drop fast with data.** For soft only on 0.5B it goes from 12.9% (2 per category) to 1.4% (8) and 0.2% (64). The hard prompt alone had 46.1%.
- **Hard + soft is about 4 times slower to train.** The long hard prompt makes every training example longer. Memory barely changes: about 4 GB on 0.5B and 10.5 to 11.1 GB on 1.5B. Both fit on one free T4 with 16 GB.
- **Train time does not depend on the data size.** All runs use 200 steps with batch size 8, so 22 or 704 training messages cost the same time. Only the number of different messages seen changes.

**Kiran:** And the file I would ship?

**Divya:** The saved soft prompt is 102 KB for 0.5B and 174 KB for 1.5B. The notebook ran 56 training runs (plus the two hard-prompt baselines) in about two hours on a free T4. The model weights never changed.

---

## Episode 6: "So when does adding my hard prompt actually help?"

**Kiran:** Now my real question. I already have a good hard prompt. Should I keep it and add soft tokens (D), or throw it away (B)?

**Divya:** The answer depends on how many labelled examples you have. Look at the gap between D (hard + soft) and B (soft only).

| Examples per category | 0.5B: D | 0.5B: B | Gap (D minus B) | 1.5B: D | 1.5B: B | Gap (D minus B) |
| --- | --- | --- | --- | --- | --- | --- |
| 2 (3 seeds) | **79.9%** | 65.5% | **+14.5** | **82.2%** | 63.4% | **+18.8** |
| 8 (3 seeds) | 92.0% | 90.3% | +1.7 | 91.7% | 88.3% | +3.4 |
| 64 (1 seed) | 98.0% | 97.5% | +0.5 | 98.9% | 92.7% | +6.1 |

**Divya:** With 2 examples per category, D beat B in all three seeds on both models. That is the strongest result in this post. The hard prompt gives the model the team descriptions. The soft tokens only have to fix the answer format. With very few labels, that division of work helps.

![Test accuracy while training on 0.5B with 2 examples per category. Hard + soft climbs fastest and ends highest.]({{ '/assets/images/soft-prompts-with-hard-prompts/05-learning-speed.gif' | relative_url }})

**Kiran:** And with more data?

**Divya:** The gap shrinks. On 0.5B at 8 per category it is 1.7 points, and at 64 it is 0.5. At that point the soft prompt has seen enough real tickets and does not need the descriptions. On 1.5B the gap at 64 is still 6.1 points, but that is one seed, and the soft prompt that starts from words (C) reaches 99.5% anyway.

**Kiran:** So what about C, the soft prompt that starts from my words?

**Divya:** C is a cheap and good middle path. It costs the same as B, because the hard text is not in the input. On 1.5B with 2 per category it gave 79.3% against 63.4% for random start. At 64 per category it was the best setup on both models: 99.1% and 99.5%. But on 0.5B with 2 per category its seeds ranged from 58.6% to 82.3%, so it is not reliable at the smallest size.

**Kiran:** And E, which does both?

**Divya:** E is the honest failure of this experiment. On 0.5B it was fine. On 1.5B it was unstable: the same setup gave very different results from one seed to the next.

| E on 1.5B | Mean | Lowest seed | Highest seed | Invalid answers |
| --- | --- | --- | --- | --- |
| 2 per category | 69.6% | 33.9% | 88.0% | 3.3% |
| 8 per category | 74.1% | 60.7% | 92.3% | 5.2% |
| 64 per category (1 seed) | 98.2% | same | same | 0.5% |

**Divya:** There is one more thing. I ran this notebook in full twice, with the same code and the same seeds. In the first run, E on 1.5B at 64 per category collapsed to 54.5%. In the run used for this post it reached 98.2%. So even the same seeds do not give the same GPU result. That is why I call E unstable, not broken, and why one run is never proof.

**Divya:** I also looked at the training loss in the run used here. In 6 of the 7 E runs on 1.5B, a single training step had a loss above 5 after step 20, up to 17.4. The same happened in 1 of 7 runs for D, 1 of 7 for C, and none for B. A single step is noisy, so treat this as a hint only. My guess is that the learning rate of 0.03 is too high when the vectors start from real word embeddings and sit next to a long prompt. I did not test that. If you try E, lower the learning rate and watch the loss.

```mermaid
flowchart TD
    Q1{"Can you train?<br/>Do you have open weights?"}:::frozen -->|No| H["Hard prompt only (A)"]:::hard
    Q1 -->|Yes| Q2{"How many labels<br/>per class?"}:::frozen
    Q2 -->|"About 2"| D["Hard + soft (D)<br/>best and most stable here"]:::both
    Q2 -->|"8 or more"| C["Soft from words (C)<br/>or soft only (B)"]:::soft
    D --> W["Always watch the seed spread<br/>and the invalid-label rate"]:::frozen
    C --> W
    classDef hard fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef soft fill:#ffedd5,stroke:#c2540a,color:#7c2d12
    classDef both fill:#d4f0e4,stroke:#0d7a45,color:#14532d
    classDef frozen fill:#e8e4de,stroke:#968e84,color:#2c2416
```

---

## Episode 7: "What does a learned soft prompt say?"

**Kiran:** You said we cannot read a soft prompt. But can we peek at it?

**Divya:** A little. For each soft vector, I find the real token whose embedding is closest (cosine similarity). It is a rough view. A vector can be far from every real token, so "closest" does not mean "means the same". I did this for setup C, which starts as the words "Route this shop support message to one category: ACCOUNT CANCEL ...". That gives a clean "before" and "after".

| Model | Soft vectors that still sit closest to their starting token | Total |
| --- | --- | --- |
| Qwen2.5-0.5B | 2 | 29 |
| Qwen2.5-1.5B | 14 | 29 |

**Divya:** On 0.5B, the vectors moved far from their starting tokens. Only 2 of 29 are still nearest to where they started. The rest now sit closest to tokens like `peptides`, `subroutine` or `重生`. On 1.5B, 14 of 29 stayed near their starting token, but the others also moved to random-looking tokens.

| Position | Starting token (both models) | 0.5B after training | 1.5B after training |
| --- | --- | --- | --- |
| 1 | `Route` | `+"'` | `Route` |
| 2 | ` this` | ` Scope` | ` this` |
| 3 | ` shop` | ` honesty` | ` shop` |
| 4 | ` support` | ` peptides` | `support` |
| 5 | ` message` | ` subroutine` | ` message` |
| 6 | ` to` | ` Rand` | ` to` |
| 7 | ` one` | `职务` | ` אלא` |
| 8 | ` category` | ` Category` | `Category` |
| 9 | `:` | `:` | `:` |
| 10 | ` ACCOUNT` | ` signup` | `ACCOUNT` |
| 11 | ` C` | `le` | ` C` |
| 12 | `ANCEL` | ` ett` | ` defaultstate` |
| 13 | ` CONTACT` | `开通` | ` CONTACT` |
| 14 | ` DEL` | ` EnumerableStream` | ` DEL` |
| 15 | `IVERY` | `重生` | ` SVG` |
| 16 | ` FE` | ` parallel` | ` FE` |
| 17 | `ED` | `CAR` | ` содерж` |
| 18 | `BACK` | ` QMap` | ` spacecraft` |
| 19 | ` IN` | ` IN` | ` IN` |
| 20 | `VOICE` | `fäll` | ` Cortex` |
| 21 | ` ORDER` | ` Trans` | `.mybatisplus` |
| 22 | ` PAY` | `gate` | `\tRTCT` |
| 23 | `MENT` | ` EB` | `MENT` |
| 24 | ` REF` | `print` | `ⓩ` |
| 25 | `UND` | ` Bour` | `UND` |
| 26 | ` SHIPPING` | ` +#+#+#+#+#+` | `Dani` |
| 27 | ` SUB` | `_COOKIE` | `JSImport` |
| 28 | `SCRIPTION` | `sterol` | `SCRIPTION` |
| 29 | `.` | ` significa` | `­` |

**Kiran:** So the learned prompt is not "a better sentence".

**Divya:** Right. Do not try to turn it back into words. In the table, `Route this shop support message` mostly survived on 1.5B, and the label names `CONTACT`, `DEL`, `IN` also stayed. But even there the vectors moved a little, and a small move can change the answer. The nearest token only shows where a vector is, not what it does.

---

## Episode 8: "Should I use this at work?"

**Kiran:** Last question. When should I reach for a soft prompt?

**Divya:** Use this simple table.

| Situation | My pick | Why |
| --- | --- | --- |
| You use a hosted API (no access to weights) | Hard prompt only | You cannot send gradients into a closed model. Soft prompts need your own weights |
| You have zero labelled examples | Hard prompt | Nothing to train on |
| Narrow, repeated task (routing, tagging, extraction), you run an open-weight model, and you have tens to hundreds of labels | Soft prompt, started from your hard prompt (C), or hard + soft (D) when you have very few labels | Tiny file, frozen model, big accuracy jump in our run. I would skip E (see episode 6) |
| Many tasks on one shared GPU server | Soft prompts | One model in memory, one small file per task. The paper also says soft prompts allow mixed-task batches in one pass. I did not test that in this notebook |
| Need new knowledge or a big change in behaviour | LoRA or full fine-tuning | A few input vectors have limited capacity, especially on small models |
| Need people to read and review the prompt (audit, compliance) | Hard prompt, or keep the hard prompt next to the soft one (D) | A soft prompt cannot be read |

**Kiran:** Anything that can go wrong?

**Divya:** A few things I saw or would watch for:

- **Learning rate is much higher than normal fine-tuning.** I used 0.03 with AdamW for 200 steps. The original paper used a constant 0.3 with Adafactor for about 30,000 steps. With a normal fine-tuning rate like 2e-5 the vectors barely move.
- **Context cost.** The soft prompt uses 29 positions of context on every call. D and E also carry the long hard prompt, so they are slower. In the run, training D took about 4.2 times longer than B on the 1.5B model.
- **It is tied to one model.** A soft prompt trained for Qwen2.5-1.5B is just numbers in that model's embedding space. It does not move to Llama, or even to Qwen2.5-0.5B.
- **Small test set, easy-ish data.** Bitext messages are clean and partly template-made. Real tickets are messier. Treat the gaps as a direction, not a promise.

**Divya:** This table compares soft prompt setups only. In the next episodes we add LoRA and QLoRA to the same task, and the advice changes a little. See Episode 12.

---

## Episode 9: "Fine. Now explain LoRA and QLoRA the same way"

**Kiran:** My team lead says nobody uses soft prompts now. Everyone uses LoRA. Before I argue, tell me what LoRA actually trains.

**Divya:** Think of the model as a stack of layers. Each layer has big weight tables. A soft prompt does not touch any of them. It only adds learned vectors in front of your input.

**Kiran:** And LoRA?

**Divya:** LoRA goes inside the layers. Next to some big weight tables it adds two thin tables, called A and B. The big table stays frozen. During training only A and B learn. The change added to the frozen weight is A times B.

**Kiran:** Why two thin tables, why not one?

**Divya:** Size. A weight table in the 0.5B model is 896 by 896, about 800,000 numbers. With rank 8, A is 896 by 8 and B is 8 by 896, about 14,000 numbers. Same shape of change, much smaller. But LoRA puts these pairs on four attention weights in every layer, so the total is still bigger than a soft prompt.

**Kiran:** And QLoRA?

**Divya:** Same LoRA tables. Only the frozen model is stored in 4-bit instead of 16-bit. So the base model takes less memory. The LoRA tables still train in normal precision.

![Four slow frames: a frozen stack of layers, then a soft prompt in front of the input, then LoRA A x B tables inside every layer, then QLoRA with the frozen layers stored in 4-bit.]({{ '/assets/images/soft-prompts-with-hard-prompts/06-where-it-learns.gif' | relative_url }})

```mermaid
flowchart LR
    T["Ticket text"] --> E["Embeddings"]
    SP["Soft prompt<br/>learned vectors"] --> E
    E --> L1["Layer 1<br/>frozen weights"]
    L1 --> L2["More layers<br/>frozen weights"]
    L2 --> O["Answer: team name"]
    LA["LoRA: A x B<br/>in every layer"] -.-> L1
    LA -.-> L2
    Q["QLoRA: same LoRA,<br/>frozen weights in 4-bit"] -.-> LA
    style SP fill:#ffedd5,stroke:#c2540a,color:#c2540a
    style LA fill:#ede9fe,stroke:#6d28d9,color:#6d28d9
    style Q fill:#cffafe,stroke:#0e7490,color:#0e7490
    style L1 fill:#e8e4de,stroke:#5f574d,color:#5f574d
    style L2 fill:#e8e4de,stroke:#5f574d,color:#5f574d
```

| | <span style="color:#c2540a">Soft prompt</span> | <span style="color:#6d28d9">LoRA</span> | <span style="color:#0e7490">QLoRA</span> |
|---|---|---|---|
| What learns | A few vectors at the input | Small A and B tables in each layer | Same as LoRA |
| Frozen model stored in | 16-bit or 32-bit | 16-bit | 4-bit |
| Trained numbers, 0.5B | 25,984 (0.0053%) | 1,081,344 (0.219%) | 1,081,344 (0.219%) |
| Trained numbers, 1.5B | 44,544 (0.0029%) | 2,179,072 (0.141%) | 2,179,072 (0.141%) |
| Saved file, 0.5B / 1.5B | 102 KB / 174 KB | 4.1 MB / 8.3 MB | 4.1 MB / 8.3 MB |
| Extra cost when serving | A few more input positions | None if merged into the weights | Small, if the base stays in 4-bit |
| Needs the model weights | Yes | Yes | Yes |

**Kiran:** So LoRA trains about 42 times more numbers than the soft prompt on 0.5B, and 49 times more on 1.5B. Still a tiny share of the model.

**Divya:** Yes. Both are parameter-efficient. The real question is accuracy and tooling. So we ran the honest test: same tickets, same labels, same test set, only the method changes.

---

## Episode 10: "Show me the numbers, all methods side by side"

**Kiran:** How did you keep the comparison fair?

**Divya:** Same everything, except the method:
- Same Bitext tickets, same split. The Colab run rebuilt the split with the same seed logic and checked a sha256 hash against the v4 test set. It matched.
- Same label budgets: 2, 8 and 64 per category. Same seeds: 42, 7 and 123 at 2 and 8, and seed 42 at 64.
- Same two models, same 200 steps, batch 8, warmup 20, cosine schedule.
- Same test: 440 unseen messages, strict first-word match.
- One change: the learning rate. LoRA and QLoRA used 2e-4, a common default. The soft prompt used 0.03, because soft prompts need a much higher rate. I also ran one LoRA check at 1e-3.

The soft prompt run was on a Kaggle T4. The LoRA run was on a Google Colab T4.

**Three new setups:**

| Setup | What is trained | Input |
|---|---|---|
| <span style="color:#6d28d9"><strong>L. LoRA</strong></span> | LoRA rank 8 on q, k, v, o. Base in 16-bit | Bare: `Message: ... Category:` |
| <span style="color:#0e7490"><strong>Q. QLoRA</strong></span> | Same LoRA. Base in 4-bit NF4 | Bare |
| <span style="color:#6d28d9"><strong>LH. LoRA + hard prompt</strong></span> | Same LoRA. Base in 16-bit | The full written instruction, like setup D |

**Kiran:** Okay. Numbers?

**Divya:** Here. Mean accuracy in percent. In brackets: lowest to highest seed.

**Qwen2.5-0.5B**

| Method | 2 per category | 8 per category | 64 per category |
|---|---|---|---|
| <span style="color:#1e40af">A. Hard prompt only</span> | 38.4 (no training) | same | same |
| <span style="color:#c2540a">B. Soft only</span> | 65.5 (63.2 to 69.1) | 90.3 (87.7 to 91.8) | 97.5 |
| <span style="color:#c2540a">C. Soft from words</span> | 70.1 (58.6 to 82.3) | 93.0 (92.0 to 94.3) | 99.1 |
| <span style="color:#0d7a45">D. Hard + soft</span> | 79.9 (73.4 to 83.6) | 92.0 (89.3 to 95.2) | 98.0 |
| <span style="color:#6d28d9">L. LoRA</span> | 73.0 (67.5 to 75.9) | 95.5 (92.5 to 97.5) | 99.5 |
| <span style="color:#0e7490">Q. QLoRA</span> | 70.8 (65.7 to 76.1) | 94.2 (91.4 to 95.9) | 99.5 |
| <span style="color:#6d28d9">LH. LoRA + hard prompt</span> | **88.7 (87.5 to 89.8)** | **97.0 (94.8 to 99.3)** | **99.8** |

**Qwen2.5-1.5B**

| Method | 2 per category | 8 per category | 64 per category |
|---|---|---|---|
| <span style="color:#1e40af">A. Hard prompt only</span> | 68.0 (no training) | same | same |
| <span style="color:#c2540a">B. Soft only</span> | 63.4 (55.9 to 77.5) | 88.3 (84.3 to 90.9) | 92.7 |
| <span style="color:#c2540a">C. Soft from words</span> | 79.3 (73.2 to 85.5) | 90.5 (80.5 to 96.1) | 99.5 |
| <span style="color:#0d7a45">D. Hard + soft</span> | 82.2 (79.1 to 86.6) | 91.7 (89.8 to 93.2) | 98.9 |
| <span style="color:#6d28d9">L. LoRA</span> | 77.7 (70.9 to 81.4) | 96.1 (93.4 to 98.2) | 99.8 |
| <span style="color:#0e7490">Q. QLoRA</span> | 80.9 (75.5 to 85.0) | 95.6 (92.7 to 97.3) | 99.3 |
| <span style="color:#6d28d9">LH. LoRA + hard prompt</span> | **90.8 (89.8 to 92.7)** | **97.0 (95.9 to 97.7)** | **99.8** |

![Slow bar chart: soft prompt, hard + soft, LoRA, QLoRA and LoRA + hard prompt accuracy at 2, 8 and 64 labelled examples per category, for both models.]({{ '/assets/images/soft-prompts-with-hard-prompts/07-soft-vs-lora.gif' | relative_url }})

**Kiran:** So LoRA wins?

**Divya:** Mostly, but read it slowly. There are three findings.

1. **With very few labels, the written prompt matters more than the method.** At 2 per category, LoRA + hard prompt (LH) is best on both models: 88.7% and 90.8%. Hard + soft (D) comes next: 79.9% and 82.2%. Plain LoRA is lower: 73.0% and 77.7%. So a soft prompt with the hard prompt beat plain LoRA here.
2. **From 8 labels per category, the LoRA setups pull ahead of the soft prompt setups.** On 0.5B: L 95.5%, Q 94.2%, LH 97.0%, against the best soft prompt C 93.0%. On 1.5B: L 96.1%, Q 95.6%, LH 97.0%, against the best soft prompt D 91.7%.
3. **At 64 per category almost everything is in the high 90s.** Most trained methods are within about 2 points of each other. The clear exception is soft only (B) on 1.5B at 92.7%. This is one seed, so do not rank methods on it.

**Kiran:** And the seed spread?

**Divya:** LH is also the steadiest at 2 per category: 87.5 to 89.8 on 0.5B and 89.8 to 92.7 on 1.5B. Plain LoRA and the soft prompts swing more. For example C on 0.5B: 58.6 to 82.3.

**Kiran:** What about invalid answers, where the model does not say a team name at all?

**Divya:** Same pattern. At 2 per category, LH had only 0.5% invalid on 0.5B and 3.0% on 1.5B. Plain LoRA had 16.2% and 13.2%. D had 4.7% and 3.8%.

**Kiran:** Was 2e-4 a fair learning rate for LoRA?

**Divya:** We checked once, at 8 per category, seed 42. LoRA at 2e-4 got 96.4% on 0.5B and 98.2% on 1.5B. At 1e-3 it got 98.4% and 97.3%. Mixed, and within the seed noise. So 2e-4 was not holding LoRA back in a clear way.

### What does each one cost?

| Method | Trained numbers (0.5B / 1.5B) | Saved file (0.5B / 1.5B) | Train time, 200 steps (0.5B / 1.5B) | Peak GPU memory (0.5B / 1.5B) |
|---|---|---|---|---|
| <span style="color:#c2540a">Soft prompt (B)</span> | 25,984 / 44,544 | 102 KB / 174 KB | 21 s / 47 s | 2.3 GB / 4.7 GB |
| <span style="color:#0d7a45">Hard + soft (D)</span> | 25,984 / 44,544 | 102 KB / 174 KB | 84 s / 196 s | 2.2 GB / 4.6 GB |
| <span style="color:#6d28d9">LoRA (L)</span> | 1,081,344 / 2,179,072 | 4.1 MB / 8.3 MB | 40 s / 47 s | 1.7 GB / 4.0 GB |
| <span style="color:#0e7490">QLoRA (Q)</span> | 1,081,344 / 2,179,072 | 4.1 MB / 8.3 MB | 53 s / 64 s | 1.3 GB / 2.2 GB |
| <span style="color:#6d28d9">LoRA + hard prompt (LH)</span> | 1,081,344 / 2,179,072 | 4.1 MB / 8.3 MB | 151 s / 181 s | 2.3 GB / 5.3 GB |

**Divya:** A few notes on this table:
- **Soft prompt memory** is from the Colab run, with a 16-bit base, 30 steps, memory only. The v4 soft prompt run used a 32-bit base and peaked at 4.2 GB (0.5B) and 11.1 GB (1.5B).
- **QLoRA uses the least memory.** The 4-bit base helps.
- **The soft prompt file is tiny**, about 40 to 50 times smaller than the LoRA file.
- **The hard prompt makes training slow for both methods.** D and LH carry a long instruction in every example.
- Times come from two platforms, Kaggle and Colab, both on a T4. Treat small time gaps with care.

---

## Episode 11: "What does industry actually use?"

**Kiran:** I keep hearing that companies use LoRA and nobody uses soft prompts. Is that true, or is it just noise?

**Divya:** I did not want to trust noise either, so I checked the places where you can count. Here is what I found.

| Where I looked | What it says | Soft prompt there? |
|---|---|---|
| <a href="https://huggingface.co/blog/peft-beyond-lora" target="_blank" rel="noopener">Hugging Face "Beyond LoRA" blog</a> | Of model cards that name one PEFT method, 98.4% name LoRA. Of GitHub code that imports PEFT methods, 71.3% use LoRA. | A small share |
| <a href="https://cloud.google.com/vertex-ai/generative-ai/docs/models/tune-models" target="_blank" rel="noopener">Google Vertex AI, Gemini tuning</a> | Tuning is "adapter tuning" with an adapter size. The RL tuning page says it "updates a parameter-efficient LoRA adapter". | Not offered |
| <a href="https://docs.aws.amazon.com/nova/latest/userguide/nova-sft-1.html" target="_blank" rel="noopener">Amazon Nova customization</a> | Choices are full fine-tuning or a "LoRA PEFT" recipe. | Not offered |
| <a href="https://docs.together.ai/docs/fine-tuning/lora-vs-full" target="_blank" rel="noopener">Together AI fine-tuning</a> | LoRA is the default training type. | Not offered |
| <a href="https://machinelearning.apple.com/research/introducing-apple-foundation-models" target="_blank" rel="noopener">Apple Intelligence</a> | One frozen on-device model, with small rank-16 LoRA adapters swapped in per feature. | No |
| <a href="https://github.com/vllm-project/vllm/issues/13981" target="_blank" rel="noopener">vLLM serving</a> | Prompt adapter support was removed in 2025. Multi-LoRA serving stays. | Removed |
| <a href="https://www.ibm.com/docs/en/watsonx/w-and-w/2.3.x?topic=new-watsonxai" target="_blank" rel="noopener">IBM watsonx.ai</a> | IBM was the big prompt tuning user. In release 2.3.0 the notes say "Prompt tuning is removed". | Removed |

**Kiran:** So the rumour is right.

**Divya:** Yes. LoRA is the default almost everywhere. Soft prompts are now mostly a research and teaching tool. Even IBM, who pushed them hardest, moved away.

**Kiran:** Why did LoRA win, if soft prompts are so small?

**Divya:** Four reasons I can back with sources.

1. **Accuracy holds on harder work.** The Hugging Face PEFT team ran one fair benchmark on maths word problems with Llama-3.2-3B. <a href="https://github.com/huggingface/peft/tree/main/method_comparison/MetaMathQA/results" target="_blank" rel="noopener">LoRA rank 32 got 47.8%</a>. Plain prompt tuning got 5.7% with default settings and 34.3% at its best setting. Our task is a simple 11-way label. Maths needs the model to change how it thinks, not only what it reads first.
2. **Small models.** <a href="https://arxiv.org/abs/2104.08691" target="_blank" rel="noopener">Lester and others (2021)</a> showed prompt tuning matches full fine-tuning only when the model has billions of parameters. <a href="https://arxiv.org/abs/2110.07602" target="_blank" rel="noopener">P-Tuning v2</a> showed plain prompt tuning is weak on normal-size models and on hard labelling tasks.
3. **Few labels.** In the <a href="https://arxiv.org/abs/2106.09685" target="_blank" rel="noopener">LoRA paper</a>, with only 100 training examples on GPT-3, the soft prefix method scored 37.6% (chance is 33.3%) and LoRA scored 63.8%.
4. **No extra cost at serving.** LoRA weights can be merged into the model, so there is no extra latency. Serving stacks like vLLM can hold many LoRA adapters on one base model. That was the one big selling point of soft prompts, and LoRA now has it too.

**Kiran:** And QLoRA?

**Divya:** QLoRA is still LoRA. Only the frozen base is stored in 4-bit. The <a href="https://arxiv.org/abs/2305.14314" target="_blank" rel="noopener">QLoRA paper</a> fine-tuned a 65B model on one 48 GB GPU. People use it when the base model does not fit in memory.

---

## Episode 12: "So when do I pick which?"

**Kiran:** Give me one table I can paste in a design doc.

**Divya:** Here. The first rows are from our runs. The other rows are from research, and I say so.

| Situation | Pick | Why | Evidence (0.5B / 1.5B) |
|---|---|---|---|
| Very few labels, about 2 per category (this run) | <span style="color:#6d28d9"><strong>LoRA + hard prompt (LH)</strong></span> | Best on both models, with a narrow seed range. Keep your written prompt in the input. | LH 88.7 / 90.8. D 79.9 / 82.2. L 73.0 / 77.7 |
| Some labels, about 8 per category (this run) | <span style="color:#6d28d9"><strong>LoRA</strong></span> (L, Q or LH) | All three LoRA setups are ahead of all soft prompt setups on both models. | L 95.5 / 96.1. Best soft: C 93.0 on 0.5B, D 91.7 on 1.5B |
| Plenty of labels, 64 per category (this run) | Any LoRA setup, or <span style="color:#c2540a">C</span> | Most methods are between 97.5% and 99.8%, except soft only (B) on 1.5B at 92.7%. Pick by tooling and cost. One seed. | L 99.5 / 99.8. C 99.1 / 99.5 |
| Small GPU, big base model | <span style="color:#0e7490"><strong>QLoRA</strong></span> | The frozen base sits in 4-bit. Lowest peak memory here. | Peak GPU: Q 1.3 / 2.2 GB, L 1.7 / 4.0 GB. The <a href="https://arxiv.org/abs/2305.14314" target="_blank" rel="noopener">QLoRA paper</a> tuned a 65B model on one 48 GB GPU |
| Many tasks on one frozen model | <span style="color:#6d28d9"><strong>LoRA</strong></span> | One base, one small file per task. Serving tools load many LoRA adapters at once. | File: soft 102 KB / 174 KB, LoRA 4.1 MB / 8.3 MB. <a href="https://github.com/vllm-project/vllm/issues/13981" target="_blank" rel="noopener">vLLM removed prompt adapters</a> in 2025 |
| Harder or generative task (maths, long answers, new style) | <span style="color:#6d28d9"><strong>LoRA</strong></span> | It changes every layer, not only what the model reads first. | Not tested here. <a href="https://github.com/huggingface/peft/tree/main/method_comparison/MetaMathQA/results" target="_blank" rel="noopener">PEFT maths benchmark</a>: LoRA 47.8%, prompt tuning 34.3% at best |
| Closed model behind an API | Neither | Both need the weights. Use a good hard prompt, or the vendor's tuning service. | Gemini and Nova tuning use adapters |
| Team skills, tools, hiring | <span style="color:#6d28d9"><strong>LoRA</strong></span> | Most tools, cloud services and serving engines speak LoRA. | See Episode 11 |

```mermaid
flowchart TD
    A{"Do you have the<br/>model weights?"} -->|No| HP["Hard prompt, or the<br/>vendor's tuning service"]
    A -->|Yes| B{"How many<br/>labelled examples?"}
    B -->|"Very few, about 2 per class"| LH["LoRA + hard prompt<br/>(hard + soft is second)"]
    B -->|"Some, about 8 per class"| LO["LoRA, QLoRA if memory is tight"]
    B -->|"Plenty, 64+ per class"| ANY["Any LoRA setup.<br/>Soft prompt C is close"]
    LO --> M{"Base model fits<br/>in GPU memory?"}
    M -->|No| QL["QLoRA: 4-bit base"]
    M -->|Yes| L2["LoRA"]
    style LH fill:#ede9fe,stroke:#6d28d9,color:#6d28d9
    style LO fill:#ede9fe,stroke:#6d28d9,color:#6d28d9
    style L2 fill:#ede9fe,stroke:#6d28d9,color:#6d28d9
    style QL fill:#cffafe,stroke:#0e7490,color:#0e7490
    style HP fill:#dbeafe,stroke:#1e40af,color:#1e40af
```

**Kiran:** And where does a soft prompt still make sense?

**Divya:** A few cases:
- **Storage is very tight and you have many tasks.** The soft prompt file is 102 KB on 0.5B, against 4.1 MB for LoRA.
- **Very few labels, and you already have a good written prompt.** Hard + soft (D) beat plain LoRA at 2 per category.
- **Learning and teaching.** A soft prompt is the simplest way to see how a frozen model can be steered by a few learned numbers.
- But check your serving stack first. If it cannot load soft prompts, this choice is already made for you.

---

## Episode 13: "What should I not over-read?"

**Kiran:** Before I send this to my lead, what are the limits?

**Divya:** Please keep these in mind:
- **Seeds.** 2 and 8 per category use 3 seeds. At 2 per category the seeds can differ by more than 20 points for some setups. Look at the range, not only the mean.
- **64 per category is one seed.** No range.
- **Small test set.** 440 messages. One message is 0.23 points. A gap of 1 or 2 points is noise.
- **Two platforms.** Soft prompt numbers are from Kaggle, LoRA numbers from Colab. Both on a T4, but library versions differ. The hard prompt baseline (A) was 38.4% on Kaggle and 38.6% on Colab for 0.5B, and 68.0% on both for 1.5B. So the runs agree closely, but not exactly.
- **One LoRA setting.** Rank 8, attention only, LR 2e-4 plus one check. A tuned setup may do better.
- **One easy task, two small models.** An 11-way label on clean tickets. Harder or generative tasks may show a bigger gap, as the research in Episode 11 suggests.

---

## Summary box

<div class="callout">
<p><strong>Summary: soft prompt vs LoRA vs QLoRA</strong></p>
<ul>
<li><strong>Best overall in our runs:</strong> LoRA plus the written hard prompt (LH). 88.7% / 90.8% at 2 per category, 97.0% / 97.0% at 8 (0.5B / 1.5B).</li>
<li><strong>Very few labels:</strong> keep the hard prompt in the input. Hard + soft (D) 79.9% / 82.2% beat plain LoRA 73.0% / 77.7%.</li>
<li><strong>More labels:</strong> from 8 per category, LoRA setups beat soft prompt setups. At 64 per category most methods are close to 99%.</li>
<li><strong>Memory:</strong> QLoRA lowest (1.3 / 2.2 GB), then LoRA (1.7 / 4.0 GB), then soft prompt with a 16-bit base (2.3 / 4.7 GB).</li>
<li><strong>Size:</strong> soft prompt file 102 KB / 174 KB. LoRA file 4.1 MB / 8.3 MB.</li>
<li><strong>Industry:</strong> mostly LoRA. Soft prompts are now mostly for research and teaching.</li>
<li><strong>Limits:</strong> one task, two small models, one LoRA setting, two platforms.</li>
</ul>
</div>

<details>
<summary>Earlier summary: soft prompts only (Episodes 1 to 8)</summary>
<div class="callout">
<p><strong>Summary</strong></p>
<ul>
<li><strong>What:</strong> a soft prompt is a small block of learned vectors put in front of the input. The model stays frozen. Here it is 25,984 numbers on Qwen2.5-0.5B and 44,544 on Qwen2.5-1.5B.</li>
<li><strong>Baseline:</strong> a hand-written prompt alone got 38.4% (0.5B) and 68.0% (1.5B) on 440 unseen tickets. Many of the misses were not valid team names (46.1% and 17.0%).</li>
<li><strong>Soft prompts:</strong> on 0.5B they reached 90.3% to 93.0% with 8 examples per category, and 97.5% to 99.1% with 64.</li>
<li><strong>Few labels:</strong> with 2 per category, hard + soft (D) got 79.9% against 65.5% for soft only on 0.5B, and 82.2% against 63.4% on 1.5B. With 64 per category the gap closes.</li>
<li><strong>Spread:</strong> at 2 per category, the best and worst seed differ by up to 24 points (and 54 for E on 1.5B). At 64 per category I ran one seed only.</li>
<li><strong>Not stable:</strong> hard + soft from words (E) was unstable on 1.5B, with seeds from 60.7% to 92.3% at 8 per category. In 6 of its 7 runs the training loss jumped back up after it had been low.</li>
<li><strong>Cost:</strong> hard + soft trains about 4 times slower than soft only (196 s against 47 s on 1.5B). Peak GPU memory was about 4.1 GB (0.5B) and 11.0 GB (1.5B).</li>
<li><strong>Limits:</strong> one dataset, 440 test messages, strict exact-match scoring, soft prompts do not move between models, and you need open weights.</li>
</ul>
</div>
</details>

## References

- Brian Lester, Rami Al-Rfou, Noah Constant. <a href="https://arxiv.org/abs/2104.08691" target="_blank" rel="noopener">The Power of Scale for Parameter-Efficient Prompt Tuning</a>. EMNLP 2021.
- Xiang Lisa Li, Percy Liang. <a href="https://arxiv.org/abs/2101.00190" target="_blank" rel="noopener">Prefix-Tuning: Optimizing Continuous Prompts for Generation</a>. ACL 2021.
- Xiao Liu and others. <a href="https://arxiv.org/abs/2103.10385" target="_blank" rel="noopener">GPT Understands, Too</a> (P-tuning). 2021.
- Xiao Liu and others. <a href="https://arxiv.org/abs/2110.07602" target="_blank" rel="noopener">P-Tuning v2: Prompt Tuning Can Be Comparable to Fine-tuning Universally Across Scales and Tasks</a>. ACL 2022.
- Hugging Face. <a href="https://huggingface.co/docs/peft/main/en/conceptual_guides/prompting" target="_blank" rel="noopener">PEFT soft prompts guide</a>.
- Hugging Face. <a href="https://huggingface.co/docs/peft/main/en/package_reference/prompt_tuning" target="_blank" rel="noopener">PEFT prompt tuning reference</a> (`PromptTuningConfig`, `PromptTuningInit`).
- Bitext. <a href="https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset" target="_blank" rel="noopener">Customer support LLM chatbot training dataset</a>.
- Qwen team. <a href="https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct" target="_blank" rel="noopener">Qwen2.5-1.5B-Instruct model card</a>.
- Edward Hu and others. <a href="https://arxiv.org/abs/2106.09685" target="_blank" rel="noopener">LoRA: Low-Rank Adaptation of Large Language Models</a>. 2021.
- Tim Dettmers and others. <a href="https://arxiv.org/abs/2305.14314" target="_blank" rel="noopener">QLoRA: Efficient Finetuning of Quantized LLMs</a>. 2023.
- Hugging Face. <a href="https://huggingface.co/blog/peft-beyond-lora" target="_blank" rel="noopener">Beyond LoRA: What PEFT methods are people actually using?</a>.
- Hugging Face PEFT. <a href="https://github.com/huggingface/peft/tree/main/method_comparison/MetaMathQA/results" target="_blank" rel="noopener">Method comparison results (MetaMathQA / GSM8K)</a>.
- Google Cloud. <a href="https://cloud.google.com/vertex-ai/generative-ai/docs/models/tune-models" target="_blank" rel="noopener">Model tuning for Gemini on Vertex AI</a>.
- AWS. <a href="https://docs.aws.amazon.com/nova/latest/userguide/nova-sft-1.html" target="_blank" rel="noopener">Supervised fine-tuning on Amazon Nova</a>.
- Together AI. <a href="https://docs.together.ai/docs/fine-tuning/lora-vs-full" target="_blank" rel="noopener">LoRA vs full fine-tuning</a>.
- Apple. <a href="https://machinelearning.apple.com/research/introducing-apple-foundation-models" target="_blank" rel="noopener">Introducing Apple foundation models</a>.
- vLLM. <a href="https://github.com/vllm-project/vllm/issues/13981" target="_blank" rel="noopener">RFC: remove prompt adapter support</a>.
- IBM. <a href="https://www.ibm.com/docs/en/watsonx/w-and-w/2.3.x?topic=new-watsonxai" target="_blank" rel="noopener">What's new in watsonx.ai 2.3</a>.
- Intelliwise. <a href="https://blogs.theintelliwise.com/posts/peft-lora-qlora-guide/" target="_blank" rel="noopener">PEFT, LoRA and QLoRA guide</a>.
