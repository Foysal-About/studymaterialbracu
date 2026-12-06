# Study Material (BRACU) — Pattern Recognition & Data Mining

Mid exam এর জন্য **Bangla + English** মিশিয়ে লেখা study notes। প্রতিটা topic course এর slides/docs থেকে বানানো, সাথে step-by-step math আর practice questions।

> Notes are written from the course's "All Study Materials" Drive folder. The original slides/videos are **not** uploaded here — শুধু নিজের ভাষায় লেখা notes আছে।

## Mid Syllabus (20 Marks)

দুইটা class note মিলিয়ে বানানো (Mid Syllabus page + Lecture-07, 14/11/26)।

| Topic | Marks | Question type | Teacher's hints | Note |
|---|---|---|---|---|
| Introductory EDA + Pattern Recognition & DM Overview | **6** | **Descriptive** | EDA: Bivariate analysis **imp**, Chi-square math | [01-EDA-Intro-and-Chi-Square](notes/01-EDA-Intro-and-Chi-Square.md), [02-PR-and-DM-Overview](notes/02-Pattern-Recognition-and-Data-Mining-Overview.md) |
| Anomaly Detection | **4** | Mainly Math + **Short Que** | 15e question list, 15d step-by-step. **Cov matrix দেওয়া থাকলে পরের part করতে হবে, অথবা শুধু Cov matrix পর্যন্ত** | [03-Anomaly-Detection](notes/03-Anomaly-Detection.md) (see Section 3A) |
| Perceptron | **4** | Mainly Math + **Short Que** | Linear boundary; limitation – linear. **Many at a time → more stable, better convergence** | [04-Perceptron](notes/04-Perceptron.md) (see Section 6A) |
| ZeroR, OneR, Confusion Matrix, Decision Tree | **3** | Math (**Moodle / quiz-like**) | — | [05-ZeroR-OneR-CM-DT](notes/05-ZeroR-OneR-Confusion-Matrix-Decision-Tree.md) |
| Regression Analysis | **3** | Math | — | [06-Regression-Analysis](notes/06-Regression-Analysis.md) |

**Total:** 6 + 4 + 4 + 3 + 3 = **20**। Descriptive ~6 (5–7), বাকি সব math।

> একটা note এ Decision Tree আলাদা করে আরো ~3 marks লেখা ছিল; Lecture-07 এ "ZeroR, OneR, CM, DT = 3" আর "Regression = 3" — তাই সম্ভবত DT ঐ 3 এর ভিতরেই। নিশ্চিত হতে teacher কে জিজ্ঞেস করো।

## কিভাবে পড়বে (How to study)

1. প্রথমে **Overview (02)** আর **EDA (01)** — descriptive answer গুলো মুখস্থ না, বুঝে লেখার practice করো।
2. তারপর math topics: **Anomaly Detection → Perceptron → ZeroR/OneR/CM/DT → Regression**।
3. প্রতিটা note এর শেষে **Practice Problem** আছে — খাতায় নিজে solve করে answer মিলাও।
4. Exam এর আগের দিন শুধু প্রতিটা note এর **Exam Tips / পরীক্ষার টিপস** section দেখো।

## Not in mid syllabus (পরে লাগবে)

02b Minimum Distance Classifier, 02c Probabilistic Classifiers (MLE/MAP/Naive Bayes), 03 ACO on TSP, 04 Clustering, 06a Gradient Descent on Regression Variants, 06b Logistic Regression, 07 Data Preprocessing.

## Quiz (Moodle-style MCQ)

| File | কী আছে |
|---|---|
| [quiz/01-Moodle-Quiz-ZeroR-OneR-CM-DT-Solutions](quiz/01-Moodle-Quiz-ZeroR-OneR-CM-DT-Solutions.md) | Moodle quiz এর 11টা প্রশ্নের step-by-step solution (answer key verified ✅) |
| [quiz/02-Extra-Practice-Questions](quiz/02-Extra-Practice-Questions.md) | 15টা extra practice MCQ — ZeroR/OneR/CM/DT + Anomaly, Perceptron, Regression, Chi-square (hidden answers) |
| [quiz/03-Moodle-Quiz2-Decision-Tree-Solutions](quiz/03-Moodle-Quiz2-Decision-Tree-Solutions.md) | Fall-2026 Quiz #2 (Decision Tree) এর 12টা প্রশ্নের step-by-step solution + exam patterns |
| [quiz/04-Anomaly-Detection-and-Perceptron-QA](quiz/04-Anomaly-Detection-and-Perceptron-QA.md) | Anomaly Detection (4 marks) + Perceptron (4 marks): সব formula, 22টা short question, 10টা step-by-step math (Drive এর 15–15e আর Perceptron Tutorial থেকে) |

## CSE200 — Python (Final Exam Package)

BBA/non-CS student দের জন্য zero-basic থেকে শুরু করা Python package: Recursion, Tuple, Dictionary, Sets, Exception, Class/Object, Files, PyGame। Practice questions (answers সহ) আর cheat sheet আছে।

👉 [cse200-python/README](cse200-python/README.md)
