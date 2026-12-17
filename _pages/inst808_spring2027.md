---
toc: true
layout: splash
author_profile: false
title: "INST 798/808: Coding Text with Large Language Models (Spring 2027)"
collection: teaching
permalink: /teaching/inst808_spring2027
classes: wide
---

<style>
.compact-info p { margin-bottom: 0.3em; line-height: 1.3; }
.compact-info p:last-child { margin-bottom: 1em; }
.page__content table { font-size: 0.75em; }
</style>

# INST 798/808: Coding Text with Large Language Models (Spring 2027)
<div class="compact-info" markdown="1">
**Full title:** Coding Text with Large Language Models: Inductive, Deductive, and Abductive Methods

**Section:** IM02, 3 credits

**Class time:** Thursdays 11:00 a.m. to 1:45 p.m., January 28 to May 6 (no class March 18)

**Location:** EDU 3236

**Instructor:** Zubin Jelveh (zjelveh@umd.edu)

**Office hours:** By appointment

Topics, assignments and readings are subject to change.
</div>

## Course description

This course covers methods for coding text with large language models (LLMs), with an emphasis on evaluating the results. Coding means assigning labels to text, such as the topic of a news article, the tone of an online post or the themes in an interview. The methods come from both qualitative research and machine learning, which often do the same task under different names and with different procedures.

The course covers three approaches. Deductive coding starts with categories that are set in advance, and the goal is usually measurement. It is a form of classification. Inductive coding starts with the text and develops the categories from it, as clustering and topic modeling do, and the goal is discovery. Abductive analysis starts with a finding that existing theory does not predict, proposes competing explanations, and tests them.

Topics include codebook development and intercoder reliability, text embeddings and clustering, how LLMs work, prompting and classification, validation against human codes, synthetic data, correcting estimates for labeling errors, topic models, grounded theory, and the debate over using AI in qualitative research. Evaluation is a central theme. Deductive codes can be checked against a person's codes. Inductive coding has no single correct answer. The course looks at how different research traditions define good work and how much results change with the model, the prompt and the researcher. Abductive explanations are compared with rivals and tested on new data.

Students will complete four assignments on a shared collection of texts: a codebook, a deductive pipeline, an inductive pipeline and an abductive analysis. They will compare their results with those of their classmates. In most weeks, one student will present two or three related papers and another will be the discussant. Each student will also write a paper for a journal or conference in their field.

## Learning outcomes

By the end of the course you should be able to:

1. Write a codebook, train a second coder on it, and measure how well the two of you agree.
2. Turn a codebook into an LLM classifier and measure its precision and recall against human codes.
3. Measure how much your results change with the model, the prompt and the person running it.
4. Test a pipeline on synthetic data where you already know the right answer, and say what that test misses.
5. Correct an estimate that rests on imperfect LLM labels, using a random sample coded by people.
6. Compare the categories that different people, LLMs and topic models come up with for the same texts.
7. Carry out an abductive analysis: start from an unexplained finding, propose competing explanations, and test them.
8. Explain how content analysis, grounded theory, thematic analysis, abductive analysis and machine learning each define good work.
9. Write up an LLM-assisted analysis for a journal or conference in your field and follow its rules on disclosing AI use.

## Prerequisites

Working knowledge of Python or R, and basic probability (means, variances, sampling). Exposure to Natural Language Processing is helpful but not required.

## How the course works

**Shared corpus.** All four assignments use the same public collection of texts, and we'll compare results in class.

**Paper presentations.** Each student presents once and is the discussant once. The presenter takes the class through two or three related papers and then asks the discussant three questions about them. This will take about 30 minutes in most weeks.

**Research paper.** You will write an original research paper that uses LLMs to code text, formatted for a journal or conference in your field. You can use your own data or the shared corpus. Deliverables are staged out:

- Idea: a paragraph on your question and the data you might use.
- Proposal: your question, data and coding approach, and the journal or conference you are writing for.
- Draft: your methods and first results.
- Final presentation: a short talk on your results.
- Final paper: the complete paper.

**Tools.** We'll use AI tools that UMD provides to students. I'll post a list with access instructions before the semester starts.

## Schedule and readings

Topics and readings are subject to change. If a paper is behind a paywall, try the UMD Libraries' [Reload button](https://lib.guides.umd.edu/reload-button).

| Date | Topic | Required reading | Presented in class | Due |
|---|---|---|---|---|
| Jan 28 | **1. Measuring concepts in text.** What coding is; a short history, quantitative and qualitative; the three approaches; the shared corpus | [White and Marsh 2006](https://hdl.handle.net/2142/3670), pp. 29-39; [Silberzahn et al. 2018](https://doi.org/10.1177/2515245917747646); [Auspurg and Brüderl 2021](https://doi.org/10.1177/23780231211024421). Optional: [Prasad 2019](https://doi.org/10.17169/fqs-20.3.3392); [Bail 2024](https://doi.org/10.1073/pnas.2314021121) | None |  |
| Feb 4 | **2. Coding traditions.** Grounded theory, thematic analysis and machine learning, and how each defines good work | [Braun and Clarke 2021](https://doi.org/10.1080/14780887.2020.1769238); [Glaser 1965](https://doi.org/10.2307/798843); [Nguyen et al. 2020](https://doi.org/10.3389/frai.2020.00062), pp. 3, 6-7 and 10 | None |  |
| Feb 11 | **3. Codebooks and reliability.** Writing a codebook; measuring agreement between coders | [MacQueen et al. 1998](https://doi.org/10.1177/1525822x980100020301); [Artstein and Poesio 2008](https://doi.org/10.1162/coli.07-034-R2), pp. 555-562; [Bayerl and Paul 2007](https://doi.org/10.1162/coli.2007.33.1.3) | [Fonteyn et al. 2008](https://doi.org/10.1016/j.apnr.2006.08.005); [DeCuir-Gunby et al. 2011](https://doi.org/10.1177/1525822x10388468) | Paper idea |
| Feb 18 | **4. Text as numbers.** Word counts, embeddings and similarity | [Jurafsky and Martin 2026, chapter 5](https://web.stanford.edu/~jurafsky/slp3/5.pdf), sections 5.2-5.4; [Rodríguez and Spirling 2022](https://doi.org/10.1086/715162) | None |  |
| Feb 25 | **5. How LLMs work, and how to use them.** What a language model does; randomness; cost; where your data goes | [Alammar 2018](https://jalammar.github.io/illustrated-transformer/); [Jurafsky and Martin 2026, chapter 7](https://web.stanford.edu/~jurafsky/slp3/7.pdf), sections 7.5-7.8 | [Palmer et al. 2023](https://doi.org/10.1038/s43588-023-00585-1); [Törnberg 2024](https://doi.org/10.6092/issn.1971-8853/19461) | Assignment 1 |
| Mar 4 | **6. Deductive coding and classification with LLMs.** Turning a codebook into a prompt | [Gilardi et al. 2023](https://doi.org/10.1073/pnas.2305016120); [Halterman and Keith 2026](https://doi.org/10.1017/pan.2025.10017) | [Than et al. 2025](https://doi.org/10.1177/00491241251339188); [Görnemann et al. 2026](https://doi.org/10.1177/16094069261501459) |  |
| Mar 11 | **7. Evaluating LLM coding.** Testing against human codes; how much the model, the prompt and the person matter | [Pangakis et al. 2023](https://doi.org/10.48550/arxiv.2306.00176); [Nakamura et al. 2026](https://doi.org/10.48550/arxiv.2609.22133), pp. 1-12. Optional: [Calderon et al. 2025](https://doi.org/10.18653/v1/2025.acl-long.782) | [Reiss 2023](https://doi.org/10.31219/osf.io/rvy5p); [Barrie et al. 2026](https://doi.org/10.1017/psrm.2026.10159); [Sclar et al. 2024](https://doi.org/10.48550/arxiv.2310.11324) | Paper proposal |
| Mar 18 | **Spring break** |  |  |  |
| Mar 25 | **8. Synthetic data.** Testing a pipeline on text where you already know the answer | [Maheshwari et al. 2024](https://doi.org/10.48550/arxiv.2409.11968); [Alzyood et al. 2026](https://doi.org/10.1017/ice.2026.10444). Optional: [Kikuchi et al. 2026](https://doi.org/10.2196/86365); [Li et al. 2023](https://doi.org/10.18653/v1/2023.emnlp-main.647) | [Bisbee et al. 2024](https://doi.org/10.1017/pan.2024.5); [Santurkar et al. 2023](https://doi.org/10.48550/arxiv.2303.17548); [Wang et al. 2025](https://doi.org/10.1038/s42256-025-00986-z) | Assignment 2 (human codes) |
| Apr 1 | **9. From labels to estimates.** What label errors do to results, how to correct for them, and how to report what you did | [Gligorić et al. 2025](https://doi.org/10.18653/v1/2025.naacl-long.179); [Feuerriegel et al. 2026](https://doi.org/10.1038/s41562-026-02492-7) | [Baumann et al. 2025](https://doi.org/10.48550/arxiv.2509.08825); [Ashwin et al. 2025](https://doi.org/10.1177/00491241251338246) |  |
| Apr 8 | **10. Inductive coding with LLMs.** Building categories from data; how to compare two people's categories | [Armstrong et al. 1997](https://doi.org/10.1177/0038038597031003015); [Bijker et al. 2024](https://doi.org/10.2196/59050) | [De Paoli 2023](https://doi.org/10.1177/08944393231220483); [Gerlach 2026](https://doi.org/10.1016/j.rmal.2026.100361) | Assignment 2 (synthetic data) |
| Apr 15 | **11. Topic models.** LDA, embedding-based and LLM topic models; comparing the categories that students and models came up with | [Blei 2012](https://doi.org/10.1145/2133806.2133826); [Hoyle et al. 2022](https://doi.org/10.18653/v1/2022.findings-emnlp.390); [Chen et al. 2026](https://doi.org/10.18653/v1/2026.findings-acl.2073). Optional: [Alizadeh et al. 2026](https://doi.org/10.48550/arxiv.2606.11456) | [Pham et al. 2024](https://doi.org/10.18653/v1/2024.naacl-long.164); [Lam et al. 2024](https://doi.org/10.1145/3613904.3642830); [Stammbach et al. 2023](https://doi.org/10.18653/v1/2023.emnlp-main.581) |  |
| Apr 22 | **12. Abductive analysis.** How it differs from grounded theory; proposing and testing competing explanations for a finding | [Timmermans and Tavory 2012](https://doi.org/10.1177/0735275112457914); [He and Puranam 2026](https://doi.org/10.1002/smj.70149); [Vila-Henninger et al. 2024](https://doi.org/10.1177/00491241211067508) | [Karell and Freedman 2019](https://doi.org/10.1177/0003122419859519); [Movva et al. 2025](https://doi.org/10.48550/arxiv.2502.04382); [Gillespie 2026](https://doi.org/10.1037/qup0000374) | Assignment 3 |
| Apr 29 | **13. The researcher's role.** How a researcher's background shapes the analysis (reflexivity), and the debate over using AI in qualitative research | [Braun and Clarke 2019](https://doi.org/10.1080/2159676x.2019.1628806); [Jowsey et al. 2025](https://doi.org/10.1177/10778004251401851); [Ibrahim et al. 2026](https://doi.org/10.1177/10778004261456208). Optional: [Friese 2026](https://doi.org/10.1177/10778004251412871); [Turpin et al. 2023](https://doi.org/10.52202/075280-3275) | [Plank 2022](https://doi.org/10.18653/v1/2022.emnlp-main.731); [Prashanth et al. 2026](https://doi.org/10.18653/2026.woah-1.38) | Paper draft |
| May 6 | **14. Final presentations** |  |  | Assignment 4 |
| Finals week |  |  |  | Final paper |

## Assignments and grading

| Component | What it involves | Due | Weight |
|---|---|---|---|
| Assignment 1: codebook | Write a codebook, have a classmate code with it, and measure how well you agree | Feb 25 | 10% |
| Assignment 2: deductive pipeline | Have an LLM apply your codebook, then test it against human codes and on synthetic data | Mar 25 (human codes), Apr 8 (synthetic data) | 10% |
| Assignment 3: inductive pipeline | Come up with categories yourself, then with an LLM, and compare them with your classmates' | Apr 22 | 10% |
| Assignment 4: abductive analysis | Take one unexpected result from assignments 2 and 3, propose competing explanations, and test them on new texts | May 6 | 10% |
| Research paper | Idea, proposal, draft and final paper | Feb 11, Mar 11, Apr 29, finals week | 30% |
| Paper presentation | Present two or three related papers | To be assigned | 10% |
| Discussant | Answer a presenter's three questions | To be assigned | 5% |
| Final presentation | Give a short talk on your paper | May 6 | 10% |
| Participation | Join the discussion, and send a question on the readings before each class | Every week | 5% |

## Policies

**Attendance.** Unexcused absences can lower your final grade by more than the 5% for participation. The Graduate School's [course-related policies](https://academiccatalog.umd.edu/graduate/policies/course-related-policies/) say which absences are excused.

**AI programming assistants.** You can use them to build your pipelines. Say so in your code's README and in your paper's methods section.

**LLMs for reading.** You are encouraged to use an LLM to help you understand the papers, including the equations. Check what it tells you against the paper itself.

**Human-subjects data.** If your own data involve human subjects, don't put the data into an AI tool unless your IRB approval and consent forms allow it. Check your consent language early in the semester. [UMD's AI guidelines](https://ai.umd.edu/resources/guidelines) say personal information about research subjects should not be shared with generative AI tools, and the Privacy Office can answer questions.

**University policies.** The Graduate School's [course-related policies](https://academiccatalog.umd.edu/graduate/policies/course-related-policies/) apply, including those on academic integrity, accessibility and student rights.
