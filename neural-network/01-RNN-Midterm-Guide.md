# Neural Network — RNN Mid Term: কোনটা Question, কোনটা তোমার Answer

> Source PDF: `Mid Term - RNN_Questions_Answers_Calculations.pdf` (9 pages)।
> PDF টা **Question + Answer মিশিয়ে** দেওয়া — তাই confusing। নিচে আলাদা করে দিলাম।
> **Exam এ sir value change করবে** → মুখস্থ answer কাজ করবে না, **method** শিখতে হবে। Section 3 এ method আছে।

---

## 1. PDF এ কোনটা কী (চেনার উপায়)

| PDF এ যা লেখা | মানে |
|---|---|
| **"Numerical task."** / **"Question."** | ✅ এটা **QUESTION** |
| **"Related theory: a) b) c)"** | ✅ এটাও **QUESTION** (theory অংশ) |
| **"Answer N: ..."** + calculation | ❌ এটা sir এর **ANSWER** (তোমার লিখতে হবে) |
| **"Theory answers. What? Why? How?"** | ❌ **ANSWER** — What/Why/How format এ লেখা |
| "Common information", "Simple classroom initialization" | ℹ️ **Given data** (exam এ প্রশ্নের সাথে দেওয়া থাকবে, sir এই values বদলাবে) |
| "Quick answer sheet" (শেষ page) | ❌ Answer summary |

**Rule:** "Question" / "Numerical task" / "Related theory" = প্রশ্ন। "Answer" / "Theory answers" = উত্তর।

---

## 2. মোট কয়টা Question — তুমি কী answer করবে

### Part A — Numerical + Theory (Q1–Q5): একই "The Titanic sank" example

Given (সব প্রশ্নে common): vocab `[<BOS>, The, Titanic, sank]`, V = 4, `Wx = I`, `Wh = 0.1·I`, `bh = by = 0`, `Wy = 4·(shifted identity)`, `h0 = 0`.

| Q | তোমাকে কী করতে হবে (Numerical) | Theory (a/b/c) |
|---|---|---|
| **Q1** | Vocab size, "The/Titanic/sank" এর one-hot, time step 3 এর target vector | a) One-hot কী? b) 4 component কেন? c) one-hot থেকে "Titanic" কিভাবে চিনবে? |
| **Q2** | `a1`, `h1 = tanh(a1)` (time step 1) | a) Hidden state কী represent করে? b) `h0 = 0` কেন? c) `a` থেকে `h` কিভাবে? |
| **Q3** | `z1` (logits), softmax `p1`, target "The" এর probability | a) Logits কী? b) Softmax কেন? c) Probability valid কিভাবে check? |
| **Q4** | `a2`, `h2` (time step 2, input "The") | a) Weight sharing কী? b) `h1` use কেন, zero কেন না? c) `Wh = 0.1I` কিভাবে contribute করে? |
| **Q5** | `z2`, softmax `p2`, target "Titanic" এর probability | a) `p2(Titanic)` মানে কী? b) Titanic এর probability বেশি কেন? c) Softmax denominator এর effect? |

### Part B — Vanishing / Exploding Gradients (theory only, 3 Q)

- **B1** Vanishing gradient: What? Why problem for far words? How reduce?
- **B2** Exploding gradient: What? Why unstable? How gradient clipping helps?
- **B3** Compare vanishing vs exploding (meaning, effect, remedy) + recurrent connection এর সাথে relate করো।

### Part C — BPTT (theory only, 3 Q)

- **C4** BPTT কী? কেন use? 3-step Titanic RNN কিভাবে represent (unrolled)?
- **C5** Isolated one-step training কেন insufficient? BPTT কিভাবে solve করে?
- **C6** Truncated BPTT কী? কেন useful? Full BPTT থেকে difference? Limitation?

> ⚠️ PDF এ Part B/C এর question নাম্বার আবার 1,2,3 / 4,5,6 — আসলে **আলাদা part**। Part A এর Q1–5 এর সাথে গুলিয়ে ফেলো না।

---

## 3. Exam এর জন্য Method (value বদলালেও কাজ করবে)

Sir `Wx, Wh, Wy, bh, by, h0` বা sentence/vocab বদলাতে পারে। **প্রতি time step এ এই 4 step:**

```
1) a_t = Wx·x_t + Wh·h_{t-1} + bh        (x_t = one-hot)
2) h_t = tanh(a_t)                        (element by element)
3) z_t = Wy·h_t + by                      (logits)
4) p_t = softmax(z_t),  p_i = e^{z_i} / Σ e^{z_j}
```

**Loss (cross-entropy):** `L_t = -ln(p_t[target])` (target one-hot, তাই শুধু correct class এর ln)
**Entropy:** `H(p) = -Σ p_i · ln(p_i)` (সব 4 টা probability দিয়ে)
**Total / average loss:** `L = L1 + L2 + L3`, average = `L / 3`

### টিপস (calculation এ ভুল এড়াতে)
- `Wx = I` হলে `Wx·x_t` = one-hot vector নিজেই।
- `Wh = 0.1·I` হলে `Wh·h` = `h` এর প্রতিটা component × 0.1।
- `Wy` এর **row i** = logit i। `Wy·h` এ row ধরে ধরে dot product করো।
- `tanh(0) = 0`, `tanh(1) ≈ 0.761594`। Calculator এ tanh বের করো।
- Softmax: আগে সব `e^z` বের করো → sum `S` → প্রতিটা ÷ `S`। শেষে **sum = 1** check।
- Natural log `ln` ব্যবহার করো (nats), যদি sir অন্য কিছু না বলে।

---

## 4. ⚠️ PDF এ নেই কিন্তু exam এ আসতে পারে

PDF এর title এ **"Loss, Entropy"** আছে, intro তে formula ও আছে — কিন্তু Q1–Q5 এ **loss/entropy/time step 3 জিজ্ঞেস করেনি**। Sir এগুলো দিতে পারে। তাই এই example এর সম্পূর্ণ answer (Python দিয়ে verify করা):

| t | Input → Target | `a_t` | `h_t` | `z_t` | `p_t` | Loss `-ln p[target]` | Entropy `H` |
|---|---|---|---|---|---|---|---|
| 1 | `<BOS>` → The | [1, 0, 0, 0] | [0.761594, 0, 0, 0] | [0, 3.046377, 0, 0] | [0.041599, **0.875203**, 0.041599, 0.041599] | **0.133300** | 0.513480 |
| 2 | The → Titanic | [0.076159, 1, 0, 0] | [0.076013, 0.761594, 0, 0] | [0, 0.304050, 3.046377, 0] | [0.040993, 0.055560, **0.862454**, 0.040993] | **0.147973** | 0.550097 |
| 3 | Titanic → sank | [0.007601, 0.076159, 1, 0] | [0.007601, 0.076013, 0.761594, 0] | [0, 0.030404, 0.304050, 3.046377] | [0.040941, 0.042205, 0.055489, **0.861364**] | **0.149238** | 0.553421 |

**Total loss = 0.430511**, **Average = 0.143504**। (t=1,2 PDF এর সাথে মিলে ✅)

Time step 3 calc: `a3 = Wx·[0,0,1,0] + 0.1·h2 = [0,0,1,0] + [0.007601, 0.076159, 0, 0]`।

---

## 5. Theory লেখার format (3 marks style)

Sir এর answer সবসময় **What? / Why? / How?** format এ। তুমিও তাই লেখো, প্রতিটা 1–2 line:

- **What?** — definition
- **Why?** — কেন লাগে / কী problem
- **How?** — কিভাবে কাজ করে / কিভাবে solve

### Part B/C এর মুখস্থ key points
- **Vanishing:** backward signal ছোট হয় (factor < 1 বারবার গুণ, saturated tanh derivative ≈ 0) → দূরের word শেখা যায় না। Fix: **LSTM/GRU**, good init, normalization, residual, attention।
- **Exploding:** signal বড় হয় → huge update, unstable, NaN/overflow। Fix: **gradient clipping** (norm threshold এর বেশি হলে rescale)। Clipping vanishing solve **করে না**।
- **BPTT:** RNN কে time এ unroll করে (একই cell এর copy, shared weights), backward signal t=3 → t=1, shared weight এর gradient **যোগ** হয়।
- **Truncated BPTT:** শুধু শেষ k step পর্যন্ত backward। সুবিধা: কম memory/compute। Limitation: window এর বাইরের long-range dependency শেখা কঠিন। Forward hidden state তবু পরের chunk এ যায়।
- **Weight sharing:** `Wx, Wh, Wy` সব time step এ একই (value same না, matrix same)।

---

## 6. Practice (sir value বদলালে এভাবে করো)

**Variant 1:** `Wh = 0.5·I`, বাকি same। Step 2: `a2 = [0,1,0,0] + 0.5·[0.761594,0,0,0] = [0.380797, 1, 0, 0]` → `h2 = [tanh(0.380797), tanh(1), 0, 0] = [0.3634, 0.7616, 0, 0]` → `z2 = [0, 1.454, 3.046, 0]` → আবার softmax।

**Variant 2:** `Wy` এর scale 4 এর বদলে 2 → logits অর্ধেক → probability কম sharp (target এর p কমবে, entropy বাড়বে)।

**Variant 3:** নতুন sentence, যেমন "I love AI" → vocab `[<BOS>, I, love, AI]`, একই 4 step।

> Exam hall এ: প্রথমে **given values** লিখো → প্রতি step এর formula লিখো → substitute → ফল। Step marks আছে।

---

## Checklist
- [ ] Q1–Q5 এর numerical method বুঝেছি (4 step)
- [ ] Loss + entropy formula জানি
- [ ] Time step 3 নিজে করে মেলাতে পারি
- [ ] Part B (3 Q) What/Why/How লিখতে পারি
- [ ] Part C (3 Q) What/Why/How লিখতে পারি
