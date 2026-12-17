---
license: apache-2.0
base_model: Qwen/Qwen3.5-4B
language:
- en
tags:
- scam-detection
- fraud-detection
- india
- lora
- adaption
- autoscientist
---

# TrustLens India: a small, open model that spots scam messages

**TrustLens India** reads a single SMS, WhatsApp message or email received by someone in India and returns a structured verdict: is it a scam, which kind, the exact red-flag phrases in the message, a plain-language explanation, and what to do next.

It is a 4B-parameter model fine-tuned from `Qwen/Qwen3.5-4B` with Adaption's AutoScientist, small enough to run on a bank's or messaging app's own servers instead of sending people's private messages to a cloud chatbot.

> Built for the Adaptive Intelligence Challenge (Adaption × HackCulture), December 2026.

| | Link |
|---|---|
| Model (Hugging Face) | [tabiabegum25042000/trustlens-india-4b](https://huggingface.co/tabiabegum25042000/trustlens-india-4b) |
| Model (Kaggle) | [tabiabegum/trustlens-india](https://www.kaggle.com/models/tabiabegum/trustlens-india) |
| Training dataset | [tabiabegum25042000/adaption-indian-msg-scam-detection](https://huggingface.co/datasets/tabiabegum25042000/adaption-indian-msg-scam-detection) |
| Evaluation notebooks | [notebooks/](notebooks/) (baseline + merge/test/publish) |
| Code | [github.com/tabiabegum/trustlens_repo](https://github.com/tabiabegum/trustlens_repo) |

---

## 1. The problem

Indians reported losing **₹22,495 crore to cyber fraud in 2025**, across more than 24 lakh financial-fraud complaints (Ministry of Home Affairs, reply in Parliament, Unstarred Q. 1341, NCRP data). Many of these scams begin as an ordinary-looking message: a "part-time job" offer, a KYC-suspension warning, an unpaid e-challan, a parcel held at customs, or a "digital arrest" threat from someone claiming to be the police.

General chatbots can recognise a scam if you think to ask, but:

- nobody pastes every message into a chatbot, and people should not paste bank messages and OTPs into the cloud;
- a bank, UPI app or telecom operator screening millions of messages a day cannot pay for a large-model API call per message;
- chatbots answer in free text, which other software cannot act on reliably.

## 2. What TrustLens does

**Input:** the raw text of one message.

**Output:** one JSON object.

```json
{
  "verdict": "scam",
  "category": "fake_job",
  "red_flags": ["earn ₹5,000 daily", "Contact our manager on Telegram"],
  "explanation": "Promises unrealistic pay for simple tasks and moves the conversation to Telegram, a common pattern in task-based job scams.",
  "advice": ["Do not pay any registration or task fee.", "Report the number at cybercrime.gov.in or call 1930."]
}
```

**Categories:** `fake_job`, `kyc_bank`, `courier`, `digital_arrest`, `lottery_prize`, `tax_refund`, `echallan`, `electricity_bill`, `legit`.

**Why a small specialised model instead of a chatbot**

| | General chatbot | TrustLens India |
|---|---|---|
| Where it runs | Vendor's cloud | On-premise or on-device (open weights, 4B) |
| Cost per message | API call | Near zero once hosted |
| Output | Free text | Fixed JSON that apps can act on |
| Indian scam patterns and look-alike genuine messages | Not specifically trained | Trained on them |
| Measured accuracy on this task | Not published | Published below, reproducible |

### How TrustLens relates to existing filters

Telecom spam filters already exist. Airtel's network-level system, launched in September 2024, flags suspected spam SMS as "Airtel Warning: SPAM", mainly from sender behaviour (message frequency and patterns) and a blacklist of known bad links ([GSMA case study](https://www.gsma.com/solutions-and-impact/technologies/security/scams/gsma_study/airtel-spam-detection-solution/)). TrustLens is meant to complement such filters:

- **It reads the content, not the sender.** A scam from a fresh number with a new link can pass a sender-reputation filter; TrustLens judges what the message asks the user to do.
- **It works where telecom filters cannot see.** WhatsApp is end-to-end encrypted, and fraud is moving to such apps; a user can forward a message to TrustLens.
- **It explains.** Instead of a one-word label, it names the red-flag phrases and gives concrete next steps.
- **It is open.** Any bank, UPI app, NGO or developer can run it, not only one operator's customers.

**How end users would reach it** (not built yet; see roadmap): a WhatsApp number that people forward suspicious messages to; a phone app reached through the share menu; automatic SMS labels inside an SMS app or operator network; or a check inside a bank or UPI app.

## 3. Data

### 3.1 Training data: generated with Adaption

The training set was created with **Adaption's Invent a Dataset** (instruction dataset, text): **2,000 rows**, each a message (input) and a JSON verdict (output). It is published as [`data/training_data.jsonl`](data/training_data.jsonl) and on [Hugging Face](https://huggingface.co/datasets/tabiabegum25042000/adaption-indian-msg-scam-detection). Adaption rated it **quality score 7.6 (grade B)** with a **diversity score of 0.22**.

What we asked for:

- **50% scams and 50% genuine look-alike messages** (real recruiter and HR messages, bank OTPs and alerts, courier updates, police/TRAI notices, cashback, income-tax messages, traffic-challan and electricity-bill reminders), so the model learns to tell a scam from a genuine message that resembles one;
- the same **8 scam types** as the evaluation set;
- red flags copied word for word from the message, no real phone numbers or working URLs, and advice that never tells the user to click a link or call a number from the message.

The full generation prompt is in [`data/invent_prompt.txt`](data/invent_prompt.txt).

### 3.2 What dataset analysis revealed (Adaption Visualize + our own checks)

| Finding | Detail |
|---|---|
| **Verdict balance missed the target** | 1,813 scam (90.7%) vs 187 legit (9.3%), not the 50/50 requested ([chart](assets/verdict_share.png)) |
| **Category imbalance** | kyc_bank 890 · fake_job 256 · tax_refund 233 · lottery_prize 215 · courier 79 · electricity_bill 57 · digital_arrest 25 · echallan 11 ([chart](assets/examples_by_category.png)) |
| **Red flags are grounded** | 99.3% of 3,144 red-flag phrases appear verbatim in their message |
| **Format noise** | 39% of answers are wrapped in markdown code fences; about 9% are missing the final `}` |
| **Label noise** | 39 scam answers have no category; 8 have verdict `scam` with category `legit` |
| **Advice pattern** | "Verify through official channels" appears in 88–100% of scam answers per type, but "secure or monitor accounts" in only 0–12% ([chart](assets/protective_actions_by_scam_type.png)) |
| **Length signal** | Scam prompts tend to be longer than genuine ones ([chart](assets/prompt_length_by_verdict.png)), a shortcut the model could learn |
| **No duplicates** | 0 repeated prompts |

![Share of messages by verdict](assets/verdict_share.png)
![Examples by category](assets/examples_by_category.png)

**Why this matters.** The base model's main weakness is false alarms on genuine messages (section 5). A training set that is 91% scams gives the model few genuine examples to learn from, so v1 is not expected to fix false alarms fully. Rebalancing to 50/50 is the first item of the next iteration (section 10).

### 3.3 Evaluation data: real messages, held out

The test set is the **463 non-synthetic rows** (`is_synthetic = False`) of the Kaggle dataset **Indian Social Media Fraud & Scam Detection Dataset** by [Nikhil Chauhan02](https://www.kaggle.com/nikhilchauhan02) ([Kaggle](https://www.kaggle.com/datasets/nikhilchauhan02/indian-social-media-fraud-and-scam-detection-dataset)), licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The extracted test file is redistributed here under that license, with attribution. Each row is a message documented by a news report, bank advisory, government portal or consumer forum, with its source URL.

| | Count |
|---|---|
| Scam | 228 |
| Genuine | 235 |
| Categories | 8 scam types + 8 matching genuine types, about 30 each |
| Language | English (every row's `language` field) |

**Leakage controls**

- The test set was **never uploaded to Adaption** or used in training.
- The 2,737 synthetic rows of the same Kaggle dataset were **not used anywhere**: many are templated near-duplicates (over 1,000 share the same opening words) and could paraphrase test messages.
- The training data was generated from a description only, with no test messages given to the generator. An 8-word-overlap check found 8 of 2,000 training prompts sharing a phrase with a test message, all common scam boilerplate (e.g. "you must pay a refundable security deposit of"), not copied messages.

## 4. Training

| Setting | Value |
|---|---|
| Base model | `Qwen/Qwen3.5-4B` (Apache-2.0) |
| Method | Supervised fine-tuning (SFT) with LoRA, via Adaption AutoScientist |
| Training rows | 2,000 (Invent a Dataset), no augmentation |
| AutoScientist win rate vs. base | **88%** ("Gain: 11.8%" on the dashboard); AutoScientist's own held-out judge, reported as a secondary metric |
| Training run | 92 steps, 4 epochs; validation loss 0.84 → 0.54, tracking training loss (no sign of overfitting) |
| Trained model ID (Adaption) | `adaption_qwen3_5_4b_indian_msg_scam_detectio_aa8e7357` |
| Recipe | Chosen automatically by AutoScientist; full config below |

Recipe used by AutoScientist (it treats this as a starting point and keeps the checkpoint with the best win rate):

```json
{
  "model": "Qwen/Qwen3.5-4B",
  "hyperparams": {
    "base_model_size": "4B",
    "n_epochs": 4,
    "batch_size": "max",
    "learning_rate": 0.00001,
    "lora": true,
    "lora_r": 32,
    "lora_alpha": 64,
    "lora_dropout": 0,
    "lora_trainable_modules": "k_proj,up_proj,o_proj,q_proj,down_proj,v_proj,gate_proj",
    "lr_scheduler_type": "cosine",
    "min_lr_ratio": 0.1,
    "scheduler_num_cycles": 0.5,
    "warmup_ratio": 0.06,
    "max_grad_norm": 1,
    "weight_decay": 0.01,
    "n_evals": 5,
    "training_method": "sft",
    "train_on_inputs": false
  }
}
```

Data augmentation was switched off on purpose: AutoScientist offered to add 18,000 general personal-finance, technology and other-domain rows, but these do not follow TrustLens's message → JSON format and would have diluted the task and multiplied training time.

The released model is the LoRA adapter merged into the base weights, so it loads like any Hugging Face model.

## 5. Evaluation

### 5.1 Method

The base model and the trained model take the **same 463-message test** with the **same system prompt**, greedy decoding (no sampling), max 256 new tokens, on a Kaggle T4 GPU. Thinking mode is off. The only difference between the two runs is the model weights.

**Metrics.** "Scam" is the positive class.

- **Accuracy:** share of messages given the correct verdict.
- **Scam precision:** of the messages flagged as scams, the share that really were.
- **Scam recall:** of the real scams, the share that were caught.
- **Scam F1:** balance of precision and recall.
- **False-positive rate:** share of genuine messages wrongly flagged as scams. This is the number that decides whether people keep trusting the alerts.
- **Strict JSON valid rate:** share of answers that were valid JSON exactly as written.
- **Red-flag grounding rate:** share of red-flag phrases that actually appear in the message (a hallucination check).

**How answers are read.** If an answer is valid JSON except for a missing closing bracket, the scorer adds the bracket before reading the verdict; the verdict is never guessed. The strict JSON rate is reported separately so that format errors stay visible. This rule is applied identically to both models.

### 5.2 Results

| Metric | Base `Qwen3.5-4B` | **TrustLens India v1** | Change |
|---|---|---|---|
| Accuracy | 69.8% | 71.5% | +1.7 pts |
| Scam precision | 62.0% | 63.4% | +1.4 pts |
| Scam recall | 99.6% | 99.6% | 0 |
| Scam F1 | 0.764 | 0.775 | +0.011 |
| **False-positive rate** | **59.2%** | **55.7%** | **−3.4 pts** |
| Strict JSON valid | 51.4% | 68.7% | **+17.3 pts** |
| Red-flag grounding | 98.0% | 99.6% | +1.6 pts |
| Confusion (TP / FN / FP / TN) | 227 / 1 / 139 / 96 | 227 / 1 / 131 / 104 | 8 fewer false alarms |

**What changed.** The clearest gain is reliability: answers that are valid JSON exactly as written rose from 51.4% to 68.7%, and red flags became almost perfectly grounded (99.6%). False alarms fell modestly, from 139 to 131 of 235 genuine messages, with the largest gains on genuine job messages (6.7% → 16.7%) and genuine cashback/lottery messages (43.3% → 56.7%). Scam recall stayed at 99.6%.

**Why the gain is modest.** Comparing the two runs message by message, training fixed 12 verdicts and broke 4 (exact McNemar test p = 0.077), so the accuracy gain is suggestive but not statistically significant at the 5% level. It matches the data analysis in section 3.2: the training set held only 187 genuine messages (9.3%), so the model had little evidence of what a genuine look-alike message is. Genuine KYC/bank messages, the type most often confused with the largest scam category (890 training examples), did not improve at all (13.3%). This is the main target of v2.

**What the baseline shows.** The untrained model is paranoid: it catches almost every scam but flags 59% of genuine messages as scams, including 93% of genuine job messages and 87% of genuine KYC/bank messages. A tool like that gets ignored. The training data's look-alike genuine messages target exactly this weakness.

### 5.3 Accuracy by message type

| Test category | Messages | Base | TrustLens v1 |
|---|---|---|---|
| Courier_Legitimate | 30 | 56.7% | 53.3% |
| Courier_Scam | 29 | 96.6% | 96.6% |
| Digital_Arrest | 28 | 100.0% | 100.0% |
| Digital_Arrest_Legitimate | 30 | 53.3% | 53.3% |
| Echallan_Legitimate | 30 | 60.0% | 63.3% |
| Echallan_Scam | 29 | 100.0% | 100.0% |
| Electricity_Legitimate | 25 | 76.0% | 80.0% |
| Electricity_Scam | 30 | 100.0% | 100.0% |
| Job_Legitimate | 30 | 6.7% | 16.7% |
| Job_Scam | 29 | 100.0% | 100.0% |
| KYC_Legitimate | 30 | 13.3% | 13.3% |
| KYC_Suspension | 28 | 100.0% | 100.0% |
| Lottery_Legitimate | 30 | 43.3% | 56.7% |
| Lottery_Scam | 29 | 100.0% | 100.0% |
| Tax_Legitimate | 30 | 23.3% | 23.3% |
| Tax_Refund_Scam | 26 | 100.0% | 100.0% |

### 5.4 Error analysis

The remaining errors are almost all false alarms on genuine messages, concentrated in the types whose scam twin dominates the training data: genuine KYC/bank messages (13.3% correct), job messages (16.7%) and income-tax messages (23.3%). Genuine messages that mention an account, a deadline or a refund are treated as scams, which suggests the model learned topic words ("KYC", "refund", "job offer") as scam signals rather than the actual tricks (a fee, a strange link, pressure to act). Examples of genuine messages v1 still flags as scams:

- *"Your Axis Bank A/c XX4455 has been credited with Rs 45,000.00 on 28-02-26 by NEFT/Salary. Available balance: Rs 62,300."*
- *"UPI payment of Rs 40.00 to Chai Point is successful from your Canara Bank A/c XX675. Ref: 1234567890. Call 18004250018 for unauthorized txn."*
- *"Dear Candidate, your assessment for the 'LTIMindtree Graduate Program' is live. Access Key: LTI9988. Duration: 90 mins."*

None of these asks for money, a password or a click, yet each mentions an account, an amount or a job, the topics that dominate the scam side of the training data. Per-message predictions for both runs are in [`results/`](results/). The trained model never wrapped its answers in code fences, despite 39% of training answers having them.

## 6. How to use

```python
import json, torch
from transformers import AutoTokenizer, AutoModelForImageTextToText

MODEL = "tabiabegum25042000/trustlens-india-4b"
tok = AutoTokenizer.from_pretrained(MODEL)
model = AutoModelForImageTextToText.from_pretrained(MODEL, dtype=torch.float16, device_map="auto")

SYSTEM_PROMPT = """You analyze a single message (SMS, WhatsApp, or email) received by a user in India and decide whether it is a scam.
Reply with ONLY a valid JSON object, nothing else, in this shape:
{"verdict":"scam" or "legit","category":one of "fake_job","kyc_bank","courier","digital_arrest","lottery_prize","tax_refund","echallan","electricity_bill","legit","red_flags":[short phrases copied word-for-word from the message],"explanation":"1-2 sentences","advice":["1-3 concrete safety steps"]}
If the message is legitimate, use category "legit" and an empty red_flags list."""

message = "Dear customer, your SBI account KYC has expired. Update within 24 hrs or your account will be blocked: sbi-kyc-update.in"
chat = [{"role": "system", "content": SYSTEM_PROMPT}, {"role": "user", "content": message}]
prompt = tok.apply_chat_template(chat, tokenize=False, add_generation_prompt=True, enable_thinking=False)
inputs = tok(prompt, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=256, do_sample=False)
print(tok.decode(out[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

## 7. Reproduce the evaluation

1. Open [`notebooks/trustlens_eval.ipynb`](notebooks/trustlens_eval.ipynb) on Kaggle (GPU T4, Internet on).
2. Add `data/trustlens_test_set.csv` as an input.
3. Baseline: `MODEL_ID = "Qwen/Qwen3.5-4B"`, `RUN_NAME = "baseline"`, then Run All.
4. Trained model: run [`notebooks/trustlens_merge_test_publish.ipynb`](notebooks/trustlens_merge_test_publish.ipynb) with the Adaption checkpoint attached, or set `MODEL_ID = "tabiabegum25042000/trustlens-india-4b"` in the evaluation notebook, `RUN_NAME = "tuned"`, then Run All.
5. Each run writes `metrics_<run>.json` and `predictions_<run>.csv`; ours are in [`results/`](results/).

## 8. Real-world applications

- **Banks, UPI apps and telecom operators:** screen incoming messages in their own infrastructure and act on the JSON (warn, hold, or report).
- **Family safety:** a plain-language "is this a scam?" check for elderly and non-technical users, shared from WhatsApp.
- **Cyber cells and NGOs:** turn reported scam messages into annotated awareness posts with the red flags highlighted.
- **Fraud analysts:** extract scam category and red-flag phrases at scale to track new scam patterns.

## 9. Limitations

- **English only in evaluation.** Training includes some Hinglish, but the test set is English, so Hinglish and regional-language performance is unmeasured.
- **Training data is synthetic.** It was generated by Adaption's Invent a Dataset, not collected from real inboxes.
- **Test messages are documented examples**, reproduced from news reports, advisories and forums, which may be cleaner than messages in the wild.
- **Eight scam types.** Investment, romance, sextortion, loan-app and other scams are out of scope for this version.
- **Not a replacement for verification.** A "legit" verdict is not a guarantee; always confirm with the bank or organisation through its official channel.

## 10. Roadmap

**Next model version (v2):** rebalance the training data to 50% genuine look-alike messages, top up the rare scam types (e-challan, digital arrest, electricity), strip code fences and fix missing brackets before training, then retrain and compare against v1 on the same test set.

**Products:** Android floating assistant · iOS share extension · browser extension · Hindi, Telugu and other Indian languages · more scam types (investment, loan apps, romance) · phishing-URL and QR checks · fake-news and manipulated-image detection.

## 11. Acknowledgements

Training data generation and fine-tuning: [Adaption](https://adaptionlabs.ai) (Invent a Dataset, AutoScientist). Base model: Qwen team. Evaluation messages: *Indian Social Media Fraud & Scam Detection Dataset* by Nikhil Chauhan02 (CC BY 4.0). Fraud statistics: Ministry of Home Affairs / NCRP.
