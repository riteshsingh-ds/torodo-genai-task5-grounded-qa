# Task 5: Grounded Q&A Assistant with Citations

**Name:** Ritesh Kumar Singh  
**Course:** B.Tech CSE (Data Science), Technocrats Institute of Technology, Bhopal  
**Internship:** Generative AI — Torodo by Workora  
**Project:** Jalrekha River Ferries — Grounded Notice Q&A Assistant  
**Reference Date (Today):** 30 November 2026  

---

## Overview

This repository contains my submission for **Task 5: Grounded Q&A Assistant with Citations**. The goal was to build a passenger Q&A assistant that answers strictly from **currently valid** Jalrekha River Ferries notices, cites the exact notice number (e.g., `[N02]`), never uses old/replaced notices, and refuses with **"I do not know"** when the notices do not contain the answer.

All 8 steps from `START-HERE.md` are completed and pre-executed inside the notebook:
1. Read `assistant_rules.md` and 10 notices (`N01`–`N10`)
2. Validity audit table marking **6 valid** and **4 replaced (not valid)** notices
3. `TfidfVectorizer` search index built strictly over valid notices with domain stop words (`ferry`, `ferries`, `jalrekha`, `boat`)
4. Extractive answers printed with exact `[NXX]` citations
5. Cosine similarity refusal threshold (`0.20`) returning `"I do not know"` on weak/unrelated queries
6. 10 tested passenger questions (8 answerable + 2 unanswerable)
7. Side-by-side comparison of TF-IDF extractive answers vs. a grounded AI model for 3 questions (`Q1`, `Q4`, `Q5`)
8. Short report covering initial failures, fixes, and how notices should be structured for machine search

---

## Files Included

* **`Task5_Grounded_QA_Assistant_Ritesh.ipynb`** — Complete Google Colab / Jupyter notebook with the 10-notice table, code, executed outputs, AI model comparison, and report.

---

## Notice Validity Table (Reference Date: 30 Nov 2026)

| Number | Subject | Start Date | End Date | Valid Today? |
| :---: | :--- | :--- | :--- | :---: |
| **N01** | Fares for goods and vehicles 2025 (Bicycle Rs 10) | 1 April 2025 | Replaced 1 July 2026 | Not valid (replaced by N02) |
| **N02** | Change to the bicycle fare (Bicycle Rs 15) | 1 July 2026 | Ongoing | **Valid** |
| **N03** | Refund rules (24 hrs, full refund) | 10 January 2025 | Replaced 3 August 2026 | Not valid (replaced by N04) |
| **N04** | New refund rules (12 hrs, 90% back) | 3 August 2026 | Ongoing | **Valid** |
| **N05** | Discounts for passengers (Senior 65+) | 1 February 2025 | Replaced 1 April 2026 | Not valid (replaced by N06) |
| **N06** | Senior discount starts at 60 (30% off) | 1 April 2026 | Ongoing | **Valid** |
| **N07** | Lost property office (Daily 10:00–17:00) | 5 May 2025 | Replaced 14 Sept 2026 | Not valid (replaced by N08) |
| **N08** | Lost property: new opening hours (Mon–Sat 09:00–13:00) | 14 September 2026 | Ongoing | **Valid** |
| **N09** | Animals on board (Dogs Rs 20 on open deck) | 2 June 2025 | Ongoing | **Valid** |
| **N10** | Life jackets (Mandatory on R4 and R6) | 12 January 2026 | Ongoing | **Valid** |

---

## Test Results (10 Questions)

| # | Question | Score | Cited | Expected | Result |
| :-: | :--- | :-: | :-: | :-: | :--- |
| Q1 | How much does a bicycle cost on the ferry? | `0.375` | `[N02]` | `N02` | RIGHT NOTICE |
| Q2 | What is the refund if I cancel 12 hours before departure? | `0.622` | `[N04]` | `N04` | RIGHT NOTICE |
| Q3 | What if you cancel the sailing? | `0.242` | `[N04]` | `N04` | RIGHT NOTICE |
| Q4 | At what age does the senior discount start? | `0.630` | `[N06]` | `N06` | RIGHT NOTICE |
| Q5 | What are the opening hours of the lost property office at Chandighat? | `0.619` | `[N08]` | `N08` | RIGHT NOTICE |
| Q6 | Can I bring my dogs on the ferry? | `0.194` | `[NONE]` | `N09` | WRONG (below `0.20` threshold) |
| Q7 | Where do goats and poultry go? | `0.335` | `[N09]` | `N09` | RIGHT NOTICE |
| Q8 | Which routes require wearing a life jacket? | `0.455` | `[N10]` | `N10` | RIGHT NOTICE |
| Q9 | Is there free Wi-Fi on the ferry? | `0.000` | `[NONE]` | `NONE` | RIGHTLY "I do not know" |
| Q10 | What is the cricket match score today? | `0.000` | `[NONE]` | `NONE` | RIGHTLY "I do not know" |

**Score:** `9 / 10` | **Old/Replaced Notices Used:** `0` | **Unanswerable Refused:** `2 / 2`

---

## How to Run

1. Open `Task5_Grounded_QA_Assistant_Ritesh.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Click **Runtime → Run all** (uses only `scikit-learn`; no API key needed).
3. Review the validity table, search outputs, AI model comparison, and report.
