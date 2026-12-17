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
| Model (Hugging Face) | `TODO: https://huggingface.co/<user>/trustlens-india-4b` |
| Model (Kaggle) | `TODO: https://www.kaggle.com/models/<user>/trustlens-india` |
| Training dataset | `TODO: Adaption Share link / HF dataset link` |
| Evaluation notebook | `TODO: public Kaggle notebook link` |
| Code | `TODO: https://github.com/<user>/trustlens` |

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

## 3. Data

### 3.1 Training data: generated with Adaption

The training set was created with **Adaption's Invent a Dataset** (instruction dataset, text): **2,000 rows** (`TODO: final row count after any filtering`). Each row is a message (input) and the correct JSON verdict (output).

Design choices:

- **50% scams, 50% genuine messages.** The genuine half deliberately mirrors each scam type: real recruiter and HR messages, real bank OTPs and alerts, real courier updates, official police and TRAI notices, genuine cashback, real income-tax and ITR messages, real traffic-challan and Parivahan messages, and real electricity-bill reminders. This teaches the model to tell a scam from a genuine message that looks like one, which is exactly where the base model fails (section 5).
- **Scam types match the evaluation set**, so the model is tested on what it was trained for.
- **Rules:** red flags must be copied word for word from the message; genuine messages have no red flags; advice never tells the user to click a link or call a number from the message; no real phone numbers or working URLs.

The full generation prompt is in [`data/invent_prompt.txt`](data/invent_prompt.txt).

**Dataset analysis (Adaption Visualize):** `TODO: add 3–4 screenshots (category mix, message length, language mix) and one sentence on what each shows.`

### 3.2 Evaluation data: real messages, held out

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
- The training data was generated from a description only, with no test messages given to the generator.

## 4. Training

| Setting | Value |
|---|---|
| Base model | `Qwen/Qwen3.5-4B` (Apache-2.0) |
| Method | Supervised fine-tuning (SFT) with LoRA, via Adaption AutoScientist |
| Training rows | `TODO` |
| AutoScientist win rate vs. base | `TODO` (AutoScientist's own held-out judge; reported as a secondary metric) |
| Recipe | Chosen automatically by AutoScientist; full config below |

```json
TODO: paste the AutoScientist config JSON (job_id, hyperparams, lora_r, epochs, learning rate)
```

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

| Metric | Base `Qwen3.5-4B` | **TrustLens India** | Change |
|---|---|---|---|
| Accuracy | 69.8% | `TODO` | `TODO` |
| Scam precision | 62.0% | `TODO` | `TODO` |
| Scam recall | 99.6% | `TODO` | `TODO` |
| Scam F1 | 0.764 | `TODO` | `TODO` |
| **False-positive rate** | **59.2%** | `TODO` | `TODO` |
| Strict JSON valid | 51.4% | `TODO` | `TODO` |
| Red-flag grounding | 98.0% | `TODO` | `TODO` |
| Confusion (TP / FN / FP / TN) | 227 / 1 / 139 / 96 | `TODO` | |

**What the baseline shows.** The untrained model is paranoid: it catches almost every scam but flags 59% of genuine messages as scams, including 93% of genuine job messages and 87% of genuine KYC/bank messages. A tool like that gets ignored. The training data's look-alike genuine messages target exactly this weakness.

### 5.3 Accuracy by message type

| Test category | Messages | Base | TrustLens |
|---|---|---|---|
| Courier_Legitimate | 30 | 56.7% | `TODO` |
| Courier_Scam | 29 | 96.6% | `TODO` |
| Digital_Arrest | 28 | 100.0% | `TODO` |
| Digital_Arrest_Legitimate | 30 | 53.3% | `TODO` |
| Echallan_Legitimate | 30 | 60.0% | `TODO` |
| Echallan_Scam | 29 | 100.0% | `TODO` |
| Electricity_Legitimate | 25 | 76.0% | `TODO` |
| Electricity_Scam | 30 | 100.0% | `TODO` |
| Job_Legitimate | 30 | 6.7% | `TODO` |
| Job_Scam | 29 | 100.0% | `TODO` |
| KYC_Legitimate | 30 | 13.3% | `TODO` |
| KYC_Suspension | 28 | 100.0% | `TODO` |
| Lottery_Legitimate | 30 | 43.3% | `TODO` |
| Lottery_Scam | 29 | 100.0% | `TODO` |
| Tax_Legitimate | 30 | 23.3% | `TODO` |
| Tax_Refund_Scam | 26 | 100.0% | `TODO` |

### 5.4 Error analysis

`TODO: 3–5 example messages the trained model still gets wrong, and what they have in common.`

## 6. How to use

```python
import json, torch
from transformers import AutoTokenizer, AutoModelForImageTextToText

MODEL = "TODO/<user>/trustlens-india-4b"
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
4. Trained model: `MODEL_ID = "<user>/trustlens-india-4b"`, `RUN_NAME = "tuned"`, then Run All.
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

Android floating assistant · iOS share extension · browser extension · Hindi, Telugu and other Indian languages · more scam types (investment, loan apps, romance) · phishing-URL and QR checks · fake-news and manipulated-image detection.

## 11. Acknowledgements

Training data generation and fine-tuning: [Adaption](https://adaptionlabs.ai) (Invent a Dataset, AutoScientist). Base model: Qwen team. Evaluation messages: *Indian Social Media Fraud & Scam Detection Dataset* by Nikhil Chauhan02 (CC BY 4.0). Fraud statistics: Ministry of Home Affairs / NCRP.
