> A research project for CSCE 625 (Artificial Intelligence) at Texas A&M. We built a log anomaly detection pipeline from scratch on 11 million raw HDFS log lines and asked a precise question: **when does the order of events in a log actually help catch failures?**
>
> [Download the full paper (PDF)](/papers/hdfs-log-anomaly-detection.pdf)

## The problem

Large distributed systems like the Hadoop Distributed File System (HDFS) write millions of log lines a day. When something breaks, such as a failed replica write, a block deleted twice or an interrupted pipeline, the evidence is spread across many machines and often never prints the word *error*.

That makes keyword search a poor alarm. It **misses failures that never log an error**, and it **floods operators with benign warnings** that happen to contain error words.

Most classical detectors summarise a session of logs as event counts: how many times each kind of message appeared. Counts can't tell `A → B → C` apart from `A → C → B`, even though the second may mean a broken workflow. Our hypothesis was that adding **event transitions** (which event follows which) and **timing** (the gaps between events) would improve detection.

## What we built

An end-to-end pipeline, written from scratch in Python: raw log → parsed events → per-block sessions → features or sequences → anomaly score, plus a hint pointing at the suspicious step.

- **Parsing.** All **11.18M lines (1.5 GB)** matched against 29 hand-written templates with 100% coverage. The file is split into byte ranges and parsed on all CPU cores in about a minute.
- **Sessions.** Lines grouped by HDFS data block into **575,061 sessions**, of which 2.93% are labelled anomalous.
- **Features.** Event counts, **606 transition features** and **36 timing features**, with transitions computed in three orders: file order, a canonical order that removes arbitrary same-second interleaving, and a **shuffled control** that keeps the counts identical but destroys order.
- **Detectors.** More than 20, under one evaluation protocol: keyword and WARN grep, Isolation Forest, PCA, a Markov-chain transition model, a DeepLog-style LSTM, a LogBERT-style masked Transformer, Random Forest, gradient boosting, logistic regression and supervised LSTM/Transformer classifiers.
- **Efficient training.** The 575k blocks contain only 18,373 distinct event sequences, so the neural models train on unique sequences weighted by frequency. Each one trains in about two minutes on a laptop GPU.
- **A command-line demo** that runs on a raw log and shows, for each block, the model's verdict, the grep verdict and the most surprising transition as a root-cause hint.

The shuffled control was the key design choice. Transitions also encode counts, so a gain from adding them only counts as an *order* effect if real-order transitions also beat shuffled ones.

## Results

![Precision–recall curves for keyword grep, Isolation Forest, a Markov chain, DeepLog and supervised models on the random and chronological splits](/case-studies/log-anomaly-pr-curves.png)

- **Keyword search fails.** Grep flags 24% of all blocks and reaches **F1 0.15**. It misses 5,432 anomalies that contain no error word at all.
- **A Random Forest on event counts reaches F1 0.998** (PR-AUC 0.9996), about 13 errors out of 115,000 test blocks and in line with published HDFS results. It also catches **100% of the "silent" anomalies** that grep can't see.
- **Supervised detection is saturated on HDFS.** Every supervised model, including a plain lookup table on count vectors, scores F1 ≥ 0.994. Counts alone explain 99.85% of the label entropy.
- **Order didn't help supervised detection.** Adding transitions or timing changed results by a few blocks out of 115k, and never improved F1 in any seed.

## Where order does help

The interesting part was finding the settings where order matters:

- **Few labels.** With only 300 labelled blocks, transitions raised PR-AUC from **0.81 to 0.89**, while the shuffled control fell below counts alone.
- **No labels.** A Markov chain fitted only on normal logs catches **98–99% of anomalies** with real order, versus 72% when the order is shuffled.
- **Order-only faults.** We injected protocol violations that leave counts unchanged, such as a block confirmed before any data arrived. Count models are blind to them by construction. The label-free Markov chain caught **100%** of them at a 0.4% false-positive rate.
- **Early warning.** Transitions help detect failures from partial logs, before the tell-tale events appear, and on a second dataset (BlueGene/L) they improved failure prediction on unseen nodes (PR-AUC **0.59 → 0.67**).
- **Root cause.** The most surprising transition pointed at the faulty step in **99.9%** of cases on our proxy evaluation.

**The takeaway:** event order is a prior that saves labels, not extra signal once failures are spelled out by event types. In practice we'd recommend a hybrid: a count-based classifier for known fault types, plus a label-free transition model for order faults and unseen behaviour.

## Team

A two-person project with Harshini Kondepundi, completed in December 2026.

<!-- TODO(Aditya): what you personally owned (parsing pipeline, deep models, order-fault experiments, BGL, demo?) and a GitHub link if the code is public. -->
