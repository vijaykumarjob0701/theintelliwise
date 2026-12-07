---
title: "Soft Prompts in Plain Words: A Frozen LLM, 29 Learned Tokens, and Your Hand-Written Prompt"
date: 2026-12-07 03:00:00 +0000
tags: [llm, prompt-tuning, soft-prompts, peft, prompt-engineering, kaggle, qwen, fine-tuning]
excerpt: "A podcast-style chat about soft prompts. A small open-weight model routes real support tickets on a free Kaggle GPU. We compare a hand-written prompt, a learned soft prompt, and both together, with real numbers."
card_image: /assets/images/soft-prompts-with-hard-prompts/04-results.gif
permalink: /posts/soft-prompts-with-hard-prompts/
---

<div class="callout">
<p><strong>How to use this post</strong></p>
<ul>
<li>This is a <strong>podcast-style dialogue</strong>. Kiran is a backend developer who has written a lot of prompts. Divya is a senior ML engineer. A summary box sits at the end if you want the short version.</li>
<li>The running example is a real one: <strong>routing customer support messages</strong> of an online shop into 11 teams. The data is the public <a href="https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset" target="_blank" rel="noopener">Bitext customer support dataset</a> (CDLA-Sharing-1.0).</li>
<li>The models are <a href="https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct" target="_blank" rel="noopener">Qwen2.5-0.5B-Instruct</a> and <a href="https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct" target="_blank" rel="noopener">Qwen2.5-1.5B-Instruct</a>. Both are open-weight, Apache-2.0, and download without any sign-up.</li>
<li>Every number in this post comes from one run of the Kaggle notebook on a free T4 GPU (PEFT 0.21.2, transformers 5.20.2). The notebook is on <a href="https://www.kaggle.com/code/vijaykr0701/soft-prompt-tuning-ticket-router" target="_blank" rel="noopener">Kaggle</a>, and a copy sits next to this post.</li>
<li>I checked the theory against <a href="https://arxiv.org/abs/2104.08691" target="_blank" rel="noopener">Lester, Al-Rfou and Constant (2021)</a>, <a href="https://arxiv.org/abs/2101.00190" target="_blank" rel="noopener">Li and Liang (2021)</a>, <a href="https://arxiv.org/abs/2110.07602" target="_blank" rel="noopener">Liu and others (P-Tuning v2, 2022)</a> and the <a href="https://huggingface.co/docs/peft/main/en/conceptual_guides/prompting" target="_blank" rel="noopener">Hugging Face PEFT soft prompts guide</a> and its <a href="https://huggingface.co/docs/peft/main/en/package_reference/prompt_tuning" target="_blank" rel="noopener">prompt tuning reference</a>.</li>
<li>The wider family (LoRA, QLoRA, adapters) is in <a href="https://blogs.theintelliwise.com/posts/peft-lora-qlora-guide/" target="_blank" rel="noopener">the PEFT, LoRA and QLoRA guide</a>. This post goes deep on one member of that family. In this run, prompt tuning gave a big jump with only tens of labels on a narrow routing task, which is the case that guide says to look at first.</li>
</ul>
</div>

**Colour code used in every picture and table:**
<span style="background:#dbeafe;color:#1e40af;font-weight:600;padding:1px 7px;border-radius:4px">Hard prompt</span>
<span style="background:#ffedd5;color:#c2540a;font-weight:600;padding:1px 7px;border-radius:4px">Soft prompt</span>
<span style="background:#d4f0e4;color:#0d7a45;font-weight:600;padding:1px 7px;border-radius:4px">Hard + soft</span>
<span style="background:#e8e4de;color:#5f574d;font-weight:600;padding:1px 7px;border-radius:4px">Frozen model</span>

## The short story, numbers first

A frozen **Qwen2.5-0.5B** model with a hand-written prompt routes only **38.4%** of 440 unseen support tickets to the right team. Train a soft prompt of just **25,984 numbers** and the same model reaches **90.3% to 99.1%** (8 to 64 examples per category).

- **Hard prompt only, 0.5B:** 38.4% correct. 46.1% of its answers were not a valid team name at all.
- **Hard prompt only, 1.5B:** 68.0% correct, 17.0% invalid.
- **Soft prompt, 0.5B:** 90.3% to 93.0% with 8 examples per category, 97.5% to 99.1% with 64. Trainable: 25,984 numbers, which is 0.0053% of the model.
- **Hard + soft helps most when labels are very few.** With 2 examples per category on 0.5B: **79.8%** (hard + soft) against **65.5%** (soft only). On 1.5B: 84.8% against 63.4%.
- **At 64 per category the gap closes.** On 0.5B: 98.6% against 97.5%, a gap of only 1.1 points. On 1.5B soft-only still trails by 5.5 points, but starting the soft prompt from words (C) gets 99.5%.
- **Not everything worked.** Setup E (hard + soft from words) was unstable on the 1.5B model. Its seeds ranged from 27.7% to 91.8% at 8 per category.
- **Cost:** training took about 21 s (soft only) or 85 s (hard + soft) on 0.5B, and 46 s or 194 s on 1.5B, on a free Kaggle T4. Peak GPU memory was about 4.1 GB (0.5B) and 11.0 GB (1.5B).

<span style="color:#5f574d">Read the numbers with care: the test set has 440 messages, so one message is 0.23 points. Seeds change the 2-per-category results by as much as 24 points (setup C on 0.5B), and by 47 points for setup E on 1.5B, so look at the min and max, not only the mean. The 64-per-category results use one seed.</span>

![Accuracy bars for the five setups on both models, drawn from the real Kaggle run. Hard only is 38.4% on 0.5B and 68.0% on 1.5B. Soft prompts reach the 90s.]({{ '/assets/images/soft-prompts-with-hard-prompts/04-results.gif' | relative_url }})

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
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 79.8% (73.4 to 83.6) | 92.2% (89.3 to 94.5) | 98.6% (1 seed) |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 71.4% (53.9 to 83.0) | 91.1% (90.0 to 92.3) | 96.1% (1 seed) |

**Qwen2.5-1.5B-Instruct** (accuracy on 440 unseen messages)

| Setup | 2 per class (3 seeds) | 8 per class (3 seeds) | 64 per class |
| --- | --- | --- | --- |
| <span style="color:#1e40af"><strong>A hard only</strong></span> (no training) | 68.0% | same | same |
| <span style="color:#c2540a"><strong>B soft only</strong></span> | 63.4% (55.9 to 77.5) | 88.3% (84.3 to 90.9) | 92.7% (1 seed) |
| <span style="color:#c2540a"><strong>C soft from words</strong></span> | 79.3% (73.2 to 85.5) | 90.5% (80.5 to 96.1) | 99.5% (1 seed) |
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 84.8% (84.3 to 85.5) | 92.2% (89.8 to 94.1) | 98.2% (1 seed) |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 70.6% (39.5 to 86.4) | 60.2% (27.7 to 91.8) | 54.5% (1 seed) |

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
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 4.3% / 1.5% / 0.0% | about 85 s | 4.1 to 4.2 GB |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 6.4% / 1.6% / 0.2% | about 85 s | 4.1 to 4.2 GB |

**Qwen2.5-1.5B-Instruct**

| Setup | Invalid answers (2 / 8 / 64 per class) | Train time (200 steps) | Peak GPU memory |
| --- | --- | --- | --- |
| <span style="color:#1e40af"><strong>A hard only</strong></span> | 17.0% (same for all) | none | not measured |
| <span style="color:#c2540a"><strong>B soft only</strong></span> | 21.1% / 3.4% / 1.4% | about 46 s | 11.0 to 11.1 GB |
| <span style="color:#c2540a"><strong>C soft from words</strong></span> | 3.9% / 5.9% / 0.5% | about 46 s | 11.0 to 11.1 GB |
| <span style="color:#0d7a45"><strong>D hard + soft</strong></span> | 2.3% / 0.4% / 0.2% | about 194 s | 10.5 to 11.0 GB |
| <span style="color:#0d7a45"><strong>E hard + soft from words</strong></span> | 4.3% / 4.5% / 14.1% | about 194 s | 10.5 to 11.0 GB |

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
| 2 (3 seeds) | **79.8%** | 65.5% | **+14.3** | **84.8%** | 63.4% | **+21.4** |
| 8 (3 seeds) | 92.2% | 90.3% | +1.9 | 92.2% | 88.3% | +3.9 |
| 64 (1 seed) | 98.6% | 97.5% | +1.1 | 98.2% | 92.7% | +5.5 |

**Divya:** With 2 examples per category, D beat B in all three seeds on both models. That is the strongest result in this post. The hard prompt gives the model the team descriptions. The soft tokens only have to fix the answer format. With very few labels, that division of work helps.

![Test accuracy while training on 0.5B with 2 examples per category. Hard + soft climbs fastest and ends highest.]({{ '/assets/images/soft-prompts-with-hard-prompts/05-learning-speed.gif' | relative_url }})

**Kiran:** And with more data?

**Divya:** The gap shrinks. On 0.5B at 8 per category it is 1.9 points, and at 64 it is 1.1. At that point the soft prompt has seen enough real tickets and does not need the descriptions. On 1.5B the gap at 64 is still 5.5 points, but that is one seed, and the soft prompt that starts from words (C) reaches 99.5% anyway.

**Kiran:** So what about C, the soft prompt that starts from my words?

**Divya:** C is a cheap and good middle path. It costs the same as B, because the hard text is not in the input. On 1.5B with 2 per category it gave 79.3% against 63.4% for random start. At 64 per category it was the best setup on both models: 99.1% and 99.5%. But on 0.5B with 2 per category its seeds ranged from 58.6% to 82.3%, so it is not reliable at the smallest size.

**Kiran:** And E, which does both?

**Divya:** E is the honest failure of this experiment. On 0.5B it was fine. On 1.5B it was unstable.

| E on 1.5B | Mean | Lowest seed | Highest seed | Invalid answers |
| --- | --- | --- | --- | --- |
| 2 per category | 70.6% | 39.5% | 86.4% | 4.3% |
| 8 per category | 60.2% | 27.7% | 91.8% | 4.5% |
| 64 per category (1 seed) | 54.5% | same | same | 14.1% |

**Divya:** I looked at the training loss. In 6 of the 7 E runs on 1.5B, the training loss jumped up to a value between 1.7 and 12.0 after an earlier low value (I printed the loss every 20 steps, so I may have missed smaller jumps). Some runs came back down and some did not. D, which starts from random vectors, never did this. My guess is that the learning rate of 0.03 is too high when the vectors start from real word embeddings and sit next to a long prompt. I did not test that. If you try E, lower the learning rate and watch the loss.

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

---

## Summary box

<div class="callout">
<p><strong>Summary</strong></p>
<ul>
<li><strong>What:</strong> a soft prompt is a small block of learned vectors put in front of the input. The model stays frozen. Here it is 25,984 numbers on Qwen2.5-0.5B and 44,544 on Qwen2.5-1.5B.</li>
<li><strong>Baseline:</strong> a hand-written prompt alone got 38.4% (0.5B) and 68.0% (1.5B) on 440 unseen tickets. Many of the misses were not valid team names (46.1% and 17.0%).</li>
<li><strong>Soft prompts:</strong> on 0.5B they reached 90.3% to 93.0% with 8 examples per category, and 97.5% to 99.1% with 64.</li>
<li><strong>Few labels:</strong> with 2 per category, hard + soft (D) got 79.8% against 65.5% for soft only on 0.5B, and 84.8% against 63.4% on 1.5B. With 64 per category the gap closes.</li>
<li><strong>Spread:</strong> at 2 per category, the best and worst seed differ by up to 24 points (47 for E on 1.5B). At 64 per category I ran one seed only.</li>
<li><strong>Not stable:</strong> hard + soft from words (E) collapsed on 1.5B, with seeds from 27.7% to 91.8% at 8 per category. The training loss spiked.</li>
<li><strong>Cost:</strong> hard + soft trains about 4 times slower than soft only (194 s against 46 s on 1.5B). Peak GPU memory was about 4.1 GB (0.5B) and 11.0 GB (1.5B).</li>
<li><strong>Limits:</strong> one dataset, 440 test messages, strict exact-match scoring, soft prompts do not move between models, and you need open weights.</li>
</ul>
</div>

## References

- Brian Lester, Rami Al-Rfou, Noah Constant. <a href="https://arxiv.org/abs/2104.08691" target="_blank" rel="noopener">The Power of Scale for Parameter-Efficient Prompt Tuning</a>. EMNLP 2021.
- Xiang Lisa Li, Percy Liang. <a href="https://arxiv.org/abs/2101.00190" target="_blank" rel="noopener">Prefix-Tuning: Optimizing Continuous Prompts for Generation</a>. ACL 2021.
- Xiao Liu and others. <a href="https://arxiv.org/abs/2103.10385" target="_blank" rel="noopener">GPT Understands, Too</a> (P-tuning). 2021.
- Xiao Liu and others. <a href="https://arxiv.org/abs/2110.07602" target="_blank" rel="noopener">P-Tuning v2: Prompt Tuning Can Be Comparable to Fine-tuning Universally Across Scales and Tasks</a>. ACL 2022.
- Hugging Face. <a href="https://huggingface.co/docs/peft/main/en/conceptual_guides/prompting" target="_blank" rel="noopener">PEFT soft prompts guide</a>.
- Hugging Face. <a href="https://huggingface.co/docs/peft/main/en/package_reference/prompt_tuning" target="_blank" rel="noopener">PEFT prompt tuning reference</a> (`PromptTuningConfig`, `PromptTuningInit`).
- Bitext. <a href="https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset" target="_blank" rel="noopener">Customer support LLM chatbot training dataset</a>.
- Qwen team. <a href="https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct" target="_blank" rel="noopener">Qwen2.5-1.5B-Instruct model card</a>.
