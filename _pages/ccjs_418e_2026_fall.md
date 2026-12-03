---
toc: true
layout: splash
author_profile: false
title: "CCJS 418E: Coding for Criminology (Fall 2026)"
collection: teaching
permalink: /teaching/ccjs_418e_2026_fall
classes: wide
---

<style>
h3 + p + ul,  /* Targets lists after headings and paragraphs */
h3 + p + ol {
  font-size: 0.9em;
}

/* If you want the "Required Reading:" and "Optional Reading:" text to be smaller too */
h3 + p {
  font-size: 0.9em;
}


.section-heading {
    font-size: 1.1em;
    font-weight: bold;
    margin-top: 1em;
    margin-bottom: 1em;
}

/* Compact styling for the top info section only */
.compact-info p {
  margin-bottom: 0.3em; /* Very tight spacing */
  line-height: 1.3;
}

.compact-info p:last-child {
  margin-bottom: 1em; /* Normal spacing after the last item */
}
</style>


# CCJS 418E: Coding for Criminology (Fall 2026)
<div class="compact-info" markdown="1">
**Location:** [SQH 1117](https://25live.collegenet.com/pro/umd#!/home/location/2377/details)

**Time:** Tuesday (Online) / Thursdays (SQH) 3.30 to 4.45 p.m. 

**Instructor:** Zubin Jelveh (zjelveh@umd.edu)

**Office:** 2220F LeFrak

**Office Hours:** Fridays 1 to 2pm, by appointment through [ELMS](https://umd.instructure.com/courses/1407296)

</div>

## Course Description
This course teaches criminology students to answer questions about crime and criminal justice using data. Criminal justice increasingly relies on data for major decisions—from setting bail to deploying patrols—and the questions that matter are usually easy to ask and hard to answer. Did arrests actually fall after this policy changed? Are some neighborhoods policed differently than others? By the end of the semester you'll be able to take a question like that, work through it with real data, and arrive at an answer you can explain and defend.

We begin with computational thinking, which is essentially a structured way to approach complex problems. A large part of it is decomposition: breaking a question into steps small enough that a computer can carry them out. "Did crime go up?" can't be answered until you've decided what counts as crime, over what stretch of time, and measured how. "High-crime neighborhood" can't be either, until you've decided what counts as high.

Being precise isn't the same as being right. Once a question is exact, you still have to decide what to compare against—last year, the rest of the city, or the same months before a policy took effect. Different comparisons can point in different directions, and this is a judgment the code will not make for you. We start on it in the first weeks of the semester and keep coming back to it.

Once the steps are clear, you need something to carry them out on more data than you could work through by hand, and something that lets you redo the whole thing when the question changes. That's where Python comes in. Python has become the standard language for data analysis in many fields. You'll learn the fundamentals through real examples from criminal justice—instead of printing "Hello World," you'll be calculating crime rates. Instead of abstract math problems, you'll analyze actual arrest data. Most of the course focuses on pandas, Python's data manipulation library, covering data cleaning, filtering, aggregation, and data visualization. Each new piece of pandas arrives when we need it to answer something we couldn't answer the week before.

We embrace AI tools like ChatGPT and Claude from day one because they're becoming standard in programming work. They can help at every stage—from sharpening a question and suggesting comparisons to writing and explaining code. But a fluent answer is not evidence that the analysis is sound. You remain responsible for deciding what you want to know, what should be compared, what the data actually measures, and what the result allows you to say. The assessments in this class are designed to develop that judgment.

You'll complete three problem sets throughout the semester plus a final project and presentation. You're encouraged to use AI tools to help complete these assignments. However, grading happens through one-on-one code reviews where you'll walk me through your solution and explain what your code does. During these conversations, you should be prepared to answer questions about how your code works, what would happen if we changed certain parts, and interpret your results. These collaborative discussions focus on making sure you understand the tools you are using.


## Course Objectives
After completing this course, students will be able to:
1. Turn a broad question about crime or criminal justice into one precise enough to answer with data
2. Write and modify Python code to load, clean, and analyze criminal justice datasets, using pandas to filter, group, aggregate, and merge
3. Create meaningful visualizations that communicate findings from criminological data
4. Work effectively with AI tools while understanding what the generated code actually does
5. Explain their code and analytical choices in plain English during code review discussions, and adapt that code when the question changes

## Prerequisites
CCJS 100, CCJS 105, CCJS 200, and CCJS 300. Permission of the department is also required.

**No prior Python experience is needed.** CCJS 300 introduces R, and that experience helps, but this course starts Python from the beginning and assumes no coding background beyond it.

CCJS 300 is the natural companion to this course. It covers research you design and data you collect — surveys, sampling, interviews, field observation. This course works with data that already exists: police records, 311 complaints, court data. You do not control how any of it was recorded, which changes what you can ask of it and what you can conclude.

## Technical Requirements
Students will need:
- A laptop 
- Access to an AI assistant (free and university-provided options will be discussed in class)
- No software purchases required - we'll use free, open-source tools

## AI Tools and Resources
UMD provides and supports several AI tools for students. See [AI Resources at UMD: Available Services](https://ai-resources.umd.edu/resources/services) for current options, access information, and data privacy guidance.


## Assessment
<details>
<summary class="section-heading">Problem Sets (60% total - 20% each)</summary>
You will complete three problem sets throughout the semester that build on each other:
<ul>
    <li><strong>Problem Set 1 (9/27)</strong> </li>
    <li><strong>Problem Set 2 (11/1): Investigating Changes in DC Crime Reports</strong> &mdash; <a href="https://umd.instructure.com/courses/1407296/assignments">ELMS</a></li>
    <li><strong>Problem Set 3 (11/22)</strong> </li>
</ul>
Problem-set files will be distributed and submitted through ELMS. They will not be posted on the
public course website.

<strong>How Problem Sets Work:</strong>
<ul>
<li>You submit working code through ELMS on the Sunday that it is due (use any resources, including AI tools)</li>
<li>The next Tuesday, you'll have a one-on-one code review session with me</li>
<li>During the review, you'll walk me through your code and answer questions about:
  <ul>
    <li>What specific lines of code do</li>
    <li>What would happen if we changed certain parts</li>
  </ul>
</li>
<li>Grading is based primarily on your explanation and understanding during the review, less on whether the code works</li>
</ul>
</details>
<details>
<summary class="section-heading">Project Proposal (10%)</summary>
Due November 10, you will submit a 2&ndash;3 page proposal for your final project. The proposal must
include: (1) a focused question and why it matters, (2) a dataset and a brief data check confirming
that you can open it and that it contains the records and measures your question requires, (3) an
exact comparison and an explanation of why it is useful, along with one important complication,
and (4) an ordered list of analysis steps using course tools. Charts are not required in the
proposal.
</details>
<details>
<summary class="section-heading">Final Project (30%)</summary>
The final project consists of an executed analysis notebook (20%) and a results presentation (10%).
<ul>
  <li><strong>Presentation slides due:</strong> Wednesday, December 9 at 11:59 p.m., through ELMS.</li>
  <li><strong>Presentations:</strong> Thursday, December 10. Each student has eight minutes: five to six minutes presenting, followed by two to three minutes for questions.</li>
  <li><strong>Final notebook due:</strong> Wednesday, December 16 at 11:59 p.m. Submit one executed <code>.ipynb</code> notebook through ELMS.</li>
</ul>
<p>
  <a href="https://umd.instructure.com/courses/1407296/pages/final-project-presentation-guide">Presentation Guide</a> &middot;
  <a href="https://umd.instructure.com/courses/1407296/pages/final-project-final-notebook-submission-guide">Final Notebook Submission Guide</a>
</p>
</details>

## Weekly Schedule

### Week 1: Questions, Comparisons, and Code (9/3)
- Slides: [Introduction](/files/ccjs418e_fall2026/lecture_1.pptx)

Resources: 
- [BBC Bitesize: Computational Thinking](https://www.bbc.co.uk/bitesize/topics/z7tp34j)
- [Video: Making Cocount Stew](https://www.youtube.com/watch?v=dHWmnayy8MY)
- [Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/)

---

### Week 2: Getting Started - Python and Colab (9/8, 9/10)
- Notebook: [Intro to Colab and Python](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/1_intro_to_colab_and_python.ipynb)

- Slides: [Intro to Jupyter and Python](/files/ccjs418e_fall2026/Intro_to_Python_and_Jupyter.pptx)

Required Reading: Nick Huntington-Klein, *The Effect: An Introduction to Research Design and Causality*

- [Chapter 1: Designing Research](https://theeffectbook.net/ch-TheDesignofResearch.html)
- [Chapter 2: Research Questions](https://theeffectbook.net/ch-ResearchQuestions.html)

Resources:
- [Resources for Learning Python](https://umd.instructure.com/courses/1407296/pages/resources-for-learning-python)

---

### Week 3: Doing It for Every Case - Loops and Functions (9/15, 9/17)
- Notebook: [Loops](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/2_loops.ipynb)

Required Reading:

- Nick Huntington-Klein, *The Effect*: [Chapter 3: Describing Variables, Sections 3.1–3.4](https://theeffectbook.net/ch-DescribingVariables.html) (stop before “Theoretical Distributions”)
- Data Collaborative for Justice: [Understanding New York City’s 311 Data](https://datacollaborativeforjustice.org/work/low-level-enforcement/justice-data-brief-understanding-new-york-citys-311-data/)

Resources:
- 30-Days-of-Python: [Loops](https://github.com/Asabeneh/30-Days-Of-Python/blob/master/10_Day_Loops/10_loops.md)

---

### Week 4: From Question to Steps (9/22, 9/24)
- Notebook: [Functions](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/3_functions.ipynb)
- Final Project: [Choosing a Dataset](https://umd.instructure.com/courses/1407296/pages/final-project-choosing-a-dataset)
- Final Project: [Proposal Guidelines](https://umd.instructure.com/courses/1407296/pages/final-project-proposal-guide)

Required Reading:

- Nick Huntington-Klein, *The Effect*: [Chapter 4: Describing Relationships, Sections 4.1–4.3](https://www.theeffectbook.net/ch-DescribingRelationships.html) (stop after Figure 4.4)
- ProPublica: [Here's How We Analyzed the Data Underlying Texas Gov. Greg Abbott's Claims About His Border Initiative](https://www.propublica.org/article/heres-how-we-analyzed-the-data-underlying-texas-gov-greg-abbotts-claims-about-his-border-initiative)

Resources:
- 30-Days-of-Python: [Functions](https://github.com/Asabeneh/30-Days-Of-Python/blob/master/11_Day_Functions/11_functions.md)
- GeeksforGeeks: [Functions](https://www.geeksforgeeks.org/python/python-functions/)

**Problem Set 1 Due: 9/27 11:59pm** (covers Weeks 2-4)<br>
**Code Review: 9/29** (Tuesday session)
{: style="color: red"}

---

### Week 5: Meeting Your Data (9/29, 10/1)
- Slides: [Intro to Pandas](/files/ccjs418e_fall2026/Intro_to_Pandas.pptx) 
- Notebook: [Intro to Pandas](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/4_pandas_intro_lecture.ipynb)

Required Reading:

- Jeff Asher, [“When 100% Doesn't Mean 100%”](https://jasher.substack.com/p/when-100-doesnt-mean-100)

As you read: What is in the numerator, what is in the denominator, and do they describe the same cases over the same period?

Resources:
- [Resources for Learning Pandas](https://umd.instructure.com/courses/1407296/pages/resources-for-learning-pandas)

---

### Week 6: Building the Two Groups - Filtering (10/6, 10/8)
- Notebook: [Filtering](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/5_pandas_filtering_lecture.ipynb)

Required Reading:

- National Institute of Justice, [Police Body-Worn Cameras in Washington, D.C.](https://crimesolutions.ojp.gov/ratedprograms/police-body-worn-cameras-washington-dc)

Read the **Program Summary**, **Evaluation Outcomes**, and **Evaluation Methodology** sections. Stop before “Cost.”

As you read: Who was in each group, how were officers placed into those groups, and what made the groups useful for comparison?

Resources:
- Kaggle: [Filtering and Sorting](https://www.kaggle.com/code/residentmario/indexing-selecting-assigning-reference)
- Real Python: [Pandas DataFrames](https://realpython.com/pandas-dataframe/)

---

### Week 7: Comparing Many Groups at Once - Groupby (NO CLASS 10/13 - Fall Break, 10/15)
- Notebook: [Groupby](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/6_groupby.ipynb)

Resources:
- Kaggle: [Grouping and Sorting](https://www.kaggle.com/code/residentmario/grouping-and-sorting-reference)
- Real Python: [Pandas GroupBy](https://realpython.com/pandas-groupby/)

---

### Week 8: Working with Dates and Time (10/20, 10/22)
- Notebook: [Dates and Time](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/7_datetime_operations.ipynb)

Resources:
- Seaborn Tutorial: [Introduction to Seaborn](https://seaborn.pydata.org/tutorial/introduction.html)
- Real Python: [Python Plotting with Seaborn](https://realpython.com/python-seaborn/)
- Storytelling with Data: [Chart Chooser](https://www.storytellingwithdata.com/chart-guide)
- Kaggle: [Data Visualization](https://www.kaggle.com/learn/data-visualization)

---

### Week 9: Seeing Comparisons - Data Visualization (10/27, 10/29)

- Notebook: [Data Visualization](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/8_visualization.ipynb)

Required Reading:

- Emily Widra, Prison Policy Initiative: [New national data help fill 20-year data gap: Offense data for people in local jails](https://www.prisonpolicy.org/blog/2025/04/17/jdi_jail_offenses/)

Read the introduction, **Our unique, representative sample of jail records**, and **One-third of annual jail admissions are for misdemeanor charges**, including its chart.

As you read: How does the offense mix differ between admissions over a year and the population held on one day? How does length of stay help explain the difference?

**Problem Set 2 Due: 11/1 11:59am** ([Files and submission on ELMS](https://umd.instructure.com/courses/1407296/assignments))
{: style="color: red"}

---

### Week 10: Bringing Two Tables Together - Merging (11/3, 11/5)

- **11/3:** Problem Set 2 code reviews.
- **11/5:** Merging: match records across tables, add population information, and calculate rates.
- Notebook: [Plotting with Dates](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/8b_plotting_with_dates.ipynb)

Required Reading:

- ACLU: [A Tale of Two Countries: Racially Targeted Arrests in the Era of Marijuana Reform](https://www.aclu.org/publications/tale-two-countries-racially-targeted-arrests-era-marijuana-reform) (2020)

Open the report PDF. Read the data sources discussion in **Methodology and Limitations**, the **Calculating Rate Ratios** subsection, and **Table 6**.

As you read: Which sources supply the arrest counts and population figures? What details must match when combining those records to compare arrest rates for Black and white populations?

**Project Proposal Due: 11/10 11:59am** ([Proposal Guidelines](https://umd.instructure.com/courses/1407296/pages/final-project-proposal-guide))
{: style="color: red"}

---

### Week 11: From Question to Complete Analysis (11/10, 11/12)

- Work through a complete analysis: question, data preparation, comparison, chart, and explanation of the results.
- Continue merging practice as needed and apply the workflow in hands-on work.
- Notebook: [Merging](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/9_merging.ipynb)
- Notebook: [Complete Analysis](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/10_complete_analysis.ipynb)

Required Reading:

- Jennifer Mascia, The Trace: [What Have Trump’s Troops Done for Crime in D.C.?](https://www.thetrace.org/2025/10/dc-shooting-data-trump-national-guard/) (October 31, 2025)

Read the full article.

As you read: Which time periods does the article compare, and what does the preceding trend add to the comparison? How does its measure of shootings compare with the crime reports counted in Problem Set 2?

---

### Week 12: Strengthening Comparisons and Project Lab (11/17, 11/19)

- **11/17:** Compare changes across two groups using a simple difference-in-differences example.
- **11/19:** Project lab and Problem Set 3 help.
- Notebook: [Strengthening Comparisons](https://github.com/zjelveh/zjelveh.github.io/blob/master/files/ccjs418e_fall2026/11_strengthening_comparisons.ipynb)

In class, revisit an earlier course reading and identify how an additional comparison could strengthen the answer to its research question.

**Problem Set 3 Due: 11/22 11:59am**
{: style="color: red"}

---

### Week 13: Code Review (11/24 - NO CLASS 11/26, Thanksgiving Recess)

- **11/24:** Problem Set 3 code reviews.

---

### Week 14: Interpreting Results (12/1, 12/3)

- Interpret patterns in tables and charts, describe the size of differences, and connect findings to the research question.
- **12/3:** Yankees/noise results demonstration: explain the comparisons, present the findings, and connect them to an answer.
- Slides: [Yankees Noise Analysis Demonstration](/files/ccjs418e_fall2026/Yankees_Noise_Analysis_Presentation.pptx)
- The demonstration includes more analysis than students need for their projects. Use it as a model for explaining a main finding and a connected follow-up.

---

### Week 15: Project Check-ins and Final Presentations (12/8, 12/10)

- **12/8:** One-on-one progress check-ins. Come prepared to show your current notebook and discuss questions you would like help with.
- **12/10:** Final presentations. Each student has eight minutes: five to six minutes presenting, followed by two to three minutes for questions.
- [Presentation Guide on ELMS](https://umd.instructure.com/courses/1407296/pages/final-project-presentation-guide)

**Presentation Slides Due: 12/9 11:59pm** (Wednesday; submit through ELMS)
{: style="color: red"}

---

### Final Analysis Notebook Submission (12/16)

Submit one executed **`.ipynb` notebook** through ELMS. See the [Final Notebook Submission Guide](https://umd.instructure.com/courses/1407296/pages/final-project-final-notebook-submission-guide).

**Final Analysis Notebook Due: 12/16 11:59pm**
{: style="color: red"}

---

## Course Policies

### Contacting the Instructor
Students should contact me via email at zjelveh@umd.edu. Please begin your subject line with **"CCJS418E"** or **"Coding for Criminology"** to ensure your email receives prompt attention. I typically respond to emails within 24-48 hours during weekdays.

### Course-Related Policies
Policies relevant to Undergraduate Courses are found [here](https://ugst.umd.edu/courserelatedpolicies.html). Topics that are addressed in these various policies include academic integrity, student and instructor conduct, accessibility and accommodations, attendance and excused absences, grades and appeals, copyright and intellectual property.

### Academic Integrity
The University of Maryland, College Park has a nationally recognized Code of Academic Integrity, administered by the Student Honor Council. This Code sets standards for academic integrity at Maryland for all undergraduate and graduate students. As a student you are responsible for upholding these standards for this course. It is very important for you to be aware of the consequences of cheating, fabrication, facilitation, and plagiarism. For more information on the Code of Academic Integrity or the Student Honor Council, please visit [http://www.studentconduct.umd.edu](http://www.studentconduct.umd.edu).


### Accessibility and Disability Support
The University of Maryland is committed to creating and maintaining a welcoming and inclusive educational, working, and living environment for people of all abilities. The University of Maryland is also committed to the principle that no qualified individual with a disability shall, on the basis of disability, be excluded from participation in or be denied the benefits of the services, programs, or activities of the University, or be subjected to discrimination.

Students with disabilities who require accommodations for this course should contact the Accessibility and Disability Service (ADS) at 301-314-7682 or adsfrontdesk@umd.edu. Please inform me of any accommodations you need as soon as possible, preferably within the first two weeks of the semester.

More information about ADS and accommodations can be found at [https://www.counseling.umd.edu/ads/](https://www.counseling.umd.edu/ads/)
