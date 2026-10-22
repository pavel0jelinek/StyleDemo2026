# Demo of my Coding Style

Pavel Jelínek, 2026

[LinkedIn](https://www.linkedin.com/in/pavel-jel%C3%ADnek-497b61157)

As I'm currently looking for a job,
I decided to add a short demo of my programming style
and mathematical reasoning about the problems.

## Background

* 22 years of sw development: **Kotlin, SQL, C#, C++, ABAP, full-stack ASP.NET**; Git, Claude Code.
* This includes 12 years as a **SAP Business Analyst**: Data flows & integrity, migrations, impacts of changes in data or processes.
* **End-to-End Consultant**: Translating business requirements into practical solutions, covering the full
lifecycle from analysis and design through implementation, testing, user training, and ongoing support.
* **QA mindset**: Attention to detail, systematic search for potential flaws, adding auto-checks everywhere.
* Background in **theoretical and applied mathematics**: exact thinking, attention to corner cases.
* **Original optimization algorithms** (routing, manufacturing) within 2% of the best-known solutions.

## Curriculum Vitae
* My general CV: [English](./CV/CV_en_general.pdf), [Czech](./CV/CV_cz_general.pdf)
* CV emphasizing my QA mindset: [English](./CV/CV_en_QA.pdf), [Czech](./CV/CV_cz_QA.pdf)

## Demo of my Code 
This demo is under construction and now contains:
* **[Towers of Hanoi](./Hanoi/src/main/kotlin/io/github/pavel0jelinek/styleDemo2026/hanoi/Hanoi.kt)**
with [unit tests](Hanoi/src/test/kotlin/io/github/pavel0jelinek/styleDemo2026/hanoi/HanoiTest.kt).

* **One-way Maze**: Coming soon.

## Covariance and Contravariance Illustration

I believe I've found a useful mnemonic for understanding covariance and contravariance:

- Every **producer of carrots** is also a **producer of vegetables**, but **not vice versa.**
- Every **consumer of vegetables** (one who eats any vegetable given to them) is also an **consumer of carrots**, but **not vice versa.**

```kotlin
interface Producer<out TCommodity>
interface Consumer<in TCommodity>
```