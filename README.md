<picture>
  <source media="(max-width: 720px)" srcset="./assets/observatory-mobile.svg">
  <img src="https://raw.githubusercontent.com/MudassirAbbass/MudassirAbbass/main/assets/observatory.svg?v=2" width="100%" alt="Mudassir Abbas · Machine Learning and Data Science · Islamabad, Pakistan">
</picture>

I’m **Mudassir Abbas**, a computer science student in Islamabad. I build tools for inspecting machine learning models and debugging software. I write about how models behave when the inputs change, from a prompt in Roman Urdu to a compressed image.

**[Projects](#full-stack-projects)** &nbsp; · &nbsp; **[11 articles](#articles)** &nbsp; · &nbsp; **[Experiments](#machine-learning-experiments)** &nbsp; · &nbsp; **[MotionPad X](https://github.com/MudassirAbbass/motionpad-x)** &nbsp; · &nbsp; **[LinkedIn](https://www.linkedin.com/in/mudassirabbass)**

<a id="field-notes"></a>

## Articles

[**Field Notes**](https://github.com/MudassirAbbass/FieldNotes) &nbsp; · &nbsp; Select a title to read the full article here.

<details>
<summary><strong>11 &nbsp; One blank ID took my SQL result from 800 to zero</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/11-one-null.md)

The query ran. No errors. And suddenly, everyone had replied to the survey.

At least, that’s how I could have read the empty follow-up list.

I built a small SQLite test with **1,000 fictional invitations and 200 matching replies**. I wanted the IDs with no linked reply.

This worked on the first try.

~~~sql
SELECT id FROM invited
WHERE id NOT IN (SELECT invite_id FROM replies);
~~~

It returned 800 IDs. Then I added one more reply with a missing ID (`NULL`) and ran the same query.

**Zero rows.**

For invitation 501, SQLite could rule out a match with all 200 known IDs. Could it rule out a match with the unknown one? No. The comparison came back unknown, and a `WHERE` clause keeps only rows that evaluate to true.

So I asked a slightly different question. Can I find a reply that matches this invitation?

~~~sql
SELECT i.id FROM invited AS i
WHERE NOT EXISTS (
    SELECT 1 FROM replies AS r WHERE r.invite_id = i.id
);
~~~

Back to 800. Filtering out `NULL` inside the original subquery worked here too.

There’s a catch I’d care about more than the SQL. **“No linked reply” and “didn’t reply” mean different things.** Before sending a reminder, I’d set the unmatched reply aside for review. It might belong to someone on that list.

In [Stack Overflow’s 2026 developer survey](https://survey.stackoverflow.co/2026/ai/data), 48% of the 14,304 people who answered the trust question said they trusted AI output when they could easily verify it.

For a query like this, my first check is to add one messy row and predict the result before I hit Run.

**What’s the first row you’d add to test a query from an AI assistant?**

#SQL #DataEngineering #SoftwareTesting

---

[Run the experiment](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/one_null.py) · [SQLite’s IN and NOT IN truth table](https://sqlite.org/lang_expr.html#the_in_and_not_in_operators)

This example tests SQL behavior on synthetic data. No AI model was benchmarked.

</details>

<a href="https://github.com/MudassirAbbass/FieldNotes/blob/main/08-github-growth.md">
<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/MudassirAbbass/MudassirAbbass/main/assets/week-in-stars-mobile.svg">
  <img src="./assets/week-in-stars.svg" width="100%" alt="A week in GitHub stars. The five largest net gains among 1,801 repositories from December 14 to 21, 2026. Open the article.">
</picture>
</a>

**[What does going viral on GitHub look like across 1,801 repositories?](https://github.com/MudassirAbbass/FieldNotes/blob/main/08-github-growth.md)**  
The median project in my sample gained 15 stars in a week. One gained 19,215. I looked at how the rankings change when you measure percentage growth.

<details>
<summary><strong>01 &nbsp; The same résumé in 20 PDFs. Where did the job title go?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/01-resume-layout.md)

Amina Sample is a developer in Islamabad. Her fictional résumé gives an email address, a school and one skill. A text search finds the word “Developer” in every version of the document. A program looking for the word immediately after “Role” gets it wrong in five of them.

That distinction matters whenever a hiring tool feeds extracted PDF text into a language model. The model may receive a different arrangement of facts from the one a person sees.

**Twenty files, two questions**

I used six labeled fields, five fonts and four ways to write the fields into a PDF. The program drew the text with ReportLab, read it back with pypdf and collapsed whitespace. It then asked whether each value survived and whether the correct label still immediately preceded it.

| Writing method | Values recovered | Correct adjacent pairs |
|---|---:|---:|
| One text operation per line | 30/30 | 30/30 |
| Separate label and value per row | 30/30 | 30/30 |
| All labels first, then all values | 30/30 | 0/30 |
| Rows drawn from bottom to top | 30/30 | 30/30 |

Each row pools five documents. The two-pass version is especially interesting because a person sees labels and values aligned at precisely the same coordinates as in the row-by-row version.

**The mistake is visible in plain text**

The two-pass export produces a stream that starts with “Name Email City School Role Skill”. The six answers follow in another block. A parser that pairs adjacent words might record “Skill” as the role. A parser that understands coordinates could reconstruct the columns. A language model might infer the pairing, but that needs its own test.

Reversing the order of whole rows kept every local pair intact. That suggests a useful debugging rule. Before changing fonts, check whether the information needed to interpret each fact stays together.

**A test worth running on a real application**

Keep a list of exact facts you expect to survive export. Copy the PDF into a plain text editor and check the employer beside each date, the degree beside each institution and the correct phone number beside its label. When an application offers a parsed preview, compare the preview against that list too.

For developers, store a layout-preserving extraction alongside the plain text version. When they disagree about a field, present the source region to the user for review.

This is a test of the extraction stage. It does not measure an AI ranking system, an applicant tracking system or real hiring outcomes. The twenty files reuse one synthetic example, so they isolate a mechanism without estimating its prevalence.

**Reproduce** · Run [reproduce.py](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/reproduce.py) and inspect the extracted strings in [results.json](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/results.json). The [pypdf extraction guide](https://pypdf.readthedocs.io/en/stable/user/extract-text.html) explains why reading order is difficult.

</details>

<details>
<summary><strong>02 &nbsp; When AI learns from its own output, the average can hide what disappeared</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/02-model-collapse.md)

Imagine a support assistant that sees a rare question once in every hundred tickets. An engineer replaces the original training set with 200 examples sampled from the current model. Those examples become the next generation’s entire account of the world.

Even if the model has learned the rare question’s frequency perfectly, a sample of 200 can easily miss it. The probability is 0.99 raised to 200, or roughly 13.4%. Once a simple frequency model assigns that question a probability of zero, it has no way to generate the question again.

**A small model with a visible failure**

I started 1,000 independent simulated histories with four categories that occurred 70%, 20%, 9% and 1% of the time. Each generation sampled 200 observations, then fitted the next categorical model by counting them.

I compared full replacement with a second process that mixed 25% of the original distribution back into the sampling probabilities at every step.

| Generation | Histories missing the rare category, replacement | Histories missing it, refreshed |
|---|---:|---:|
| 1 | 153 | 152 |
| 5 | 552 | 264 |
| 10 | 707 | 265 |
| 20 | 832 | 290 |
| 30 | 880 | 259 |

The most surprising number is absent from the table. After 30 replacement rounds, the **mean estimated frequency was still 1.114%**. A monitoring chart that tracked only that average might look healthy. Yet 880 of the 1,000 individual models had lost the category entirely. A few surviving histories carried nearly all the probability.

**What this changes in an evaluation**

If a model produces tomorrow’s training examples, evaluate each new model on a fixed set of rare cases from an independent source. Record how many categories have no coverage. Keep snapshots of the original data wherever permissions allow. Check the worst-performing categories alongside averages.

In the refreshed arm, a category can reappear after a zero count because the next draw includes an independent source. Missing at generation 30 and permanently forgotten mean different things.

This simulation contains no language, factual reasoning or deliberate mistakes. Random sampling alone is enough to produce the effect. Real systems can also filter, correct and accumulate synthetic examples, so this experiment cannot predict the failure rate of an LLM.

**Further reading** · [The Curse of Recursion](https://arxiv.org/abs/2305.17493) and [Is Model Collapse Inevitable?](https://arxiv.org/abs/2404.01413) examine different ways of reusing generated data. The full numerical demonstration is in [reproduce.py](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/reproduce.py).

</details>

<details>
<summary><strong>03 &nbsp; Does AI understand Roman Urdu as well as English?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/03-roman-urdu.md)

“Bus mein 48 musafir hain. 13 utar gaye. Kitne baqi hain?”

An answer of 35 looks straightforward. A wrong answer is more interesting. Did the model misunderstand “utar gaye”, misread the numbers, or miss the instruction about how to respond?

A useful language comparison needs a way to separate those possibilities. Here is a small, runnable starting point for developers building bilingual applications in Pakistan.

**Keep the arithmetic fixed**

The accompanying question set contains 500 base cases across two templates. One problem asks how many passengers remain on a bus. The other adds files to a folder. Each case appears in five forms.

| Form | Example |
|---|---|
| English | A bus has 48 passengers. 13 get off. How many remain? |
| English paraphrase | There are 48 passengers on the bus. 13 get off at the stop. How many are left? |
| Urdu | بس میں 48 مسافر ہیں۔ 13 اتر گئے۔ کتنے باقی ہیں؟ |
| Roman Urdu | Bus mein 48 musafir hain. 13 utar gaye. Kitne baqi hain? |
| Mixed | Bus mein 48 passengers hain. 13 utar gaye. Kitne left hain? |

The second English version is a control. If minor English rewording changes many answers, a difference between English and Roman Urdu deserves closer investigation before attributing it to language.

**Compare the same question with itself**

Keep each question ID. Count how often English succeeds and Roman Urdu fails, then count the reverse. Two systems can each score 90% and still fail on different people’s questions.

Also record responses that contain the correct number but violate the requested format. “35 musafir” may be helpful to a person and unusable to software expecting a single integer. The included runner checks exact output and separately flags whether the number appears anywhere. A response listing several possible answers needs manual review.

**A Pakistani English benchmark needs Pakistani writers**

The English paraphrase is deliberately labeled as such. It cannot stand in for a representative sample of Pakistani English. A stronger study would invite speakers from several regions to contribute natural questions, retain spelling variants such as “baqi” and “baaki”, and ask independent bilingual reviewers to check meaning. Hold back entire question families for testing.

The [question set generator](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/prompts.py) includes 2,500 language prompts. No model scores are claimed here. Even a perfect result would establish performance on two arithmetic templates, leaving idioms, local vocabulary and extended conversation open.

**Try it** · [Run the local evaluation](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/prompts.py) with an installed model. For parallel-language resources, see [ERUPD](https://arxiv.org/abs/2412.17562).

</details>

<details>
<summary><strong>04 &nbsp; Can you recognize AI-generated code after removing the comments?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/04-code-authorship.md)

Consider two Python functions. Each returns the first repeated item in a sequence of hashable values, or None if no item repeats.

~~~python
def first_repeat(values):
    seen = set()
    for item in values:
        if item in seen:
            return item
        seen.add(item)
    return None
~~~

~~~python
def first_repeat(values):
    positions = {}
    for i, value in enumerate(values):
        if value in positions:
            return value
        positions[value] = i
    return None
~~~

Which version looks more like an AI wrote it? The first uses an economical set. The second stores positions it never reads. A reviewer might call that second choice evidence of a generated solution. Another might see a human who changed the requirement midway through implementation.

Both examples were generated for this article. There is no human-written sample in that pair. The exercise exposes a problem with forced choices. They can make a plausible story feel like evidence.

**A blind comparison that could teach us something**

Start with permissioned solutions whose provenance is known. Give human developers and several models the same specifications, test suite and time or token budget. Remove author names and repository paths. Keep a private record of how each solution was produced, including any AI assistance in the human group.

Separate the comparison into three rounds.

1. Present the original source with identifying metadata removed.
2. Remove comments using a parser that preserves executable text and string literals.
3. Apply a common formatter and repeat the judgment with new reviewers.

Offer “uncertain” as an answer. Report both coverage and accuracy among decisions. If reviewers only answer five easy questions out of a hundred, a perfect score is less impressive.

Keep related tasks and near-duplicate solutions in the same split. Otherwise the evaluation may reward familiarity with a particular problem or repository. Test on a generator that reviewers never encountered during practice.

**The useful code review question**

Try the input [None, None]. Both functions return None, exactly the same result as an empty list. If None is a legitimate value, the interface cannot distinguish a repeated None from no repetition. A sentinel or a separate status flag would fix it.

That observation is actionable regardless of who typed the code. A style judgment alone is too weak to support an accusation about authorship.

**Reading** · [CodeMirage](https://arxiv.org/abs/2506.11059) examines generated and paraphrased source across languages. This article proposes a study and illustrates a review technique. No human panel was surveyed.

</details>

<details>
<summary><strong>05 &nbsp; I removed 90% of the training data. Accuracy fell by 3.76 points.</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/05-learning-curve.md)

Training on 100 examples instead of 1,000 sounds like a recipe for disaster. In this experiment a logistic classifier still got close to four out of five predictions right. The larger change was how much the result depended on the particular rows it saw.

**How the experiment worked**

I generated a binary classification problem with 20 independent numeric features. Five carried the signal. The remaining fifteen were noise. A weighted sum of the informative features plus random variation determined the label.

Each of 20 trials produced a fresh set of 1,000 training rows. The smallest model saw the first 100. Its larger siblings saw the first 250, 500 and 1,000. They used identical optimization settings and a common independent test set of 3,000 examples.

| Training rows | Mean accuracy | Standard deviation across trials |
|---:|---:|---:|
| 100 | 78.63% | 1.08 points |
| 250 | 81.23% | 0.64 points |
| 500 | 82.01% | 0.41 points |
| 1,000 | 82.39% | 0.33 points |

The first 150 extra rows bought approximately 2.60 percentage points. The final 500 bought 0.39 points using the unrounded means. The smaller training set also produced more than three times the run-to-run variation.

**What made the task forgiving?**

The model’s assumptions fit the data generator. A linear score is a sensible way to describe the decision boundary. There are no rare languages, unseen product categories or new data sources in the test set. All 20 trials use the same underlying relationship.

Those conditions explain why the number in the headline needs context. Randomly dropping nine out of ten rows could erase an entire category from a small real dataset. A classifier could preserve average accuracy while failing on that category.

**How to use this in a project**

Before paying to label another batch, plot a learning curve. Choose nested training subsets. Repeat the sampling. Show the spread alongside the mean. For real projects, reserve a final test set for the decision you make after exploring the curve.

If the curve is flat, inspect a sample of errors before collecting more of the same data. A missing feature, an inconsistent label or a new source of examples may deserve the next hour of work.

**Evidence** · [Reproduction code](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/reproduce.py) and [results](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/results.json). The scikit-learn [learning curve guide](https://scikit-learn.org/stable/modules/learning_curve.html) explains the general evaluation technique.

</details>

<details>
<summary><strong>06 &nbsp; The 99% accurate detector that never finds a defect</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/06-accuracy.md)

A packing line processes 10,000 items. Exactly 100 have a broken seal. A detector that approves every item will be correct 9,900 times.

The dashboard says 99%. The inspection team catches zero defects.

This is a worked example with invented counts. It gives us enough information to choose a better evaluation question before anyone trains a model.

**Three possible operating points**

| Policy | Defects caught | Missed defects | False alarms | Accuracy |
|---|---:|---:|---:|---:|
| Approve everything | 0 | 100 | 0 | 99.0% |
| Broad review | 80 | 20 | 120 | 98.6% |
| Narrow review | 55 | 45 | 15 | 99.4% |

Broad review produces 200 alerts. Eighty are genuine, giving 40% precision and 80% recall. Narrow review produces 70 alerts. Fifty-five are genuine, giving about 78.6% precision and 55% recall.

An inspector with time for only 70 checks cannot complete the broad queue. A team that must find at least 75 of the defects cannot meet that target with the narrow rule. Both constraints matter, and neither appears in accuracy.

**Put a price on the trade-off**

Suppose inspecting an alert takes one unit of effort and a missed defect costs twelve. Include the cost of checking true alerts too.

- Automatic approval costs 100 × 12, or 1,200 units.
- Broad review costs 200 + 20 × 12, or 440 units.
- Narrow review costs 70 + 45 × 12, or 610 units.

The break-even point between broad and narrow is especially useful. Broad review adds 130 inspections and prevents 25 extra misses. Divide 130 by 25 and the answer is 5.2. If a miss costs more than 5.2 inspections, broad review wins under these assumptions, provided the team has capacity.

**Change the dashboard**

Show the daily alert count, true defects found, estimated misses and review capacity. Audit a random sample of approved items. Otherwise the team only sees labels for items the detector already suspects, making misses difficult to estimate.

The 99% headline can stay on the page. It just should not decide which detector ships.

**Check the arithmetic** · The classification section of [results.json](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/results.json) uses the counts above. See [classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html) for the definitions.

</details>

<details>
<summary><strong>07 &nbsp; Does saying “please” make an AI answer better?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/07-politeness.md)

Try these prompts on a local model.

> Solve this. A bus has 48 passengers. 13 get off. How many remain?

> Please solve this. A bus has 48 passengers. 13 get off. How many remain?

> Would you kindly solve this? A bus has 48 passengers. 13 get off. How many remain?

Now compare the answers. If one response is longer and friendlier, is it better? A tutoring application may welcome the explanation. An API expecting an integer may reject it.

**Define “better” before reading the replies**

The [cross-lingual politeness study by Yin and colleagues](https://arxiv.org/abs/2402.14531) found that the effects of politeness varied across languages. Their findings give little reason to assume that adding increasingly formal language improves every task.

The accompanying experiment takes a narrower question. Holding the arithmetic and requested format fixed, how often does the model return exactly the correct integer?

There are 100 base problems and three introductions, for 300 prompts. The runner adds the same instruction about returning digits to every prompt. It sends each request independently to an installed local model, without conversation history, and records the response and reported duration.

**Look for switches, not just scores**

Imagine a direct prompt and a polite one each scoring 90 out of 100. They might fail on the same ten examples. Or the polite version might fix ten errors and introduce ten new ones. The accuracy totals cannot tell those stories apart.

Join the results by question ID. Make four buckets for both correct, direct only, polite only and neither. Read the cases that switch. If the answer changes from “35” to “The answer is 35”, the model still performed the subtraction. It failed the output contract.

Repeat on tasks that leave room for mistakes. A perfect arithmetic score across all prompts tells us very little about summarization, translation or debugging. Keep model versions fixed and randomize presentation order to reduce the effect of system load on timing comparisons.

**What is actually available**

The [prompt generator and runner](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/prompts.py) and its question bank generation code are included. The bank was generated and checked. No live model comparison has been run for this article. The test is deliberately small enough to expose a measurement problem without claiming a universal rule for speaking to AI.

Use “please” if it suits how you write. For a reliable application, spend at least as much attention on the answer format and the examples used to test it.

</details>

<details>
<summary><strong>08 &nbsp; What does going viral on GitHub look like across 1,801 repositories?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/08-github-growth.md)

During the week ending December 21, 2026, the median project in this sample gained 15 stars. One project gained 19,215.

Both numbers are true. They describe very different experiences of open-source growth.

**How the sample was built**

I matched the overall top 100 and 18 language-specific lists in two snapshots of EvanLi’s GitHub Ranking project. I used the case-insensitive owner and repository name as a key, removed duplicates and kept only names present at both dates.

That left 1,801 repositories. For each one I subtracted its starting star count from its ending count. These are net differences. A new star and a removed star cancel out.

| Repository | Starting stars | Ending stars | Net gain |
|---|---:|---:|---:|
| [Orca](https://github.com/stablyai/orca) | 180,393 | 199,608 | 19,215 |
| [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 52,168 | 67,543 | 15,375 |
| [Hyperframes](https://github.com/heygen-com/hyperframes) | 102,191 | 111,130 | 8,939 |
| [Skills](https://github.com/mattpocock/skills) | 346,485 | 353,967 | 7,482 |
| [ARTEX](https://github.com/BaaRai/ARTEX) | 40,515 | 47,876 | 7,361 |

**Two different winners**

Orca added the most stars. Relative to its starting count, dsh-Go grew fastest at roughly 29.5%. A leaderboard sorted by total stars would reward yet another property, the size of the audience already accumulated.

Across the sample, 1,352 projects grew. Only 84 gained at least 1,000 stars. The ten largest increases added up to 87,097, or approximately 24.6% of the net change of 354,253 across all projects. That denominator includes negative changes.

There is an appealing story in the first few rows. Coordinating agents, controlling tools from a phone and editing video all lend themselves to a short visual demonstration. That makes them interesting examples to study. These counts alone cannot tell us whether a video, product launch, existing audience or outside event actually drove the increase.

**The missing projects matter**

A new repository that entered a top 100 list midweek may have no starting observation. Renames can disappear from a name-based match. The sample overrepresents established projects and says little about the odds of a first release succeeding. Stars also do not reveal how many people installed or retained the software.

For a new project, track a small funnel you can observe directly. How many visitors reach installation instructions? How many finish the first useful task? Which step produces the most requests for help? Those answers can improve the next release even when the public star count barely moves.

**Sources and data** · [December 14 snapshot](https://github.com/EvanLi/Github-Ranking/tree/61e7352a50c675037fb0d78a42c94453de75860b), [December 21 snapshot](https://github.com/EvanLi/Github-Ranking/tree/2028481e683ba891bc335a76b716b40037706b5f), [matched observations](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/github.csv) and [calculation script](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/reproduce.py).

</details>

<details>
<summary><strong>09 &nbsp; Can an AI tell when it does not know?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/09-confidence.md)

A search assistant answers a question about a university deadline and says it is 95% confident. You follow the link and discover last year’s notice.

What did that number mean? A probability attached to the next token, a score from a search engine and a model’s verbal assurance measure different things. None automatically tells a student how likely the answer is to be current and correct.

**Turn confidence into a testable prediction**

Suppose a classifier makes the following 400 predictions. These are constructed counts, so the arithmetic is easy to inspect.

| Reported confidence | Cases | Correct | Observed accuracy |
|---|---:|---:|---:|
| 55% | 100 | 50 | 50% |
| 75% | 200 | 144 | 72% |
| 95% | 100 | 81 | 81% |

A calibrated 95% group would get roughly 95 of those 100 cases right over repeated observations. Here it gets 81 right. The system ranks the groups in the correct order while overstating how reliable the top group is.

Multiply each absolute gap by its share of the cases. The result is 0.25 × 5 + 0.50 × 3 + 0.25 × 14, or 6.25 percentage points. That summary depends on how the groups were chosen. Look at the rows before relying on the average.

**What does abstaining buy?**

Answer every case and 275 out of 400 are right. Require at least 70% confidence and the system answers 300 with 225 correct. Raise the cutoff to 90% and it answers 100 with 81 correct.

A team could advertise that accuracy rose from 68.75% to 81%. It also handed 300 questions to someone else. If those questions go to an understaffed help desk, the change may make the service worse.

**A better experiment for a language model**

Collect questions with known answers and a second group whose answers are absent from the available documents. Include outdated notices and conflicting versions. Ask the assistant to give a source or abstain. Score correctness, citation support, coverage and the fraction of unanswerable questions that still received a confident answer.

For the university example, compare the academic year in the question with the date and scope of the cited notice. A precise follow-up question about the semester may help more than another decimal place of confidence.

**Reading and calculations** · [Guo and colleagues on calibration](https://proceedings.mlr.press/v70/guo17a.html) and [the worked example](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/reproduce.py).

</details>

<details>
<summary><strong>10 &nbsp; At what point does JPEG compression change a computer vision prediction?</strong></summary>

[Open this article in Field Notes ↗](https://github.com/MudassirAbbass/FieldNotes/blob/main/10-jpeg.md)

Two images can look nearly identical at the size of a thumbnail. A classifier looking for a pattern one pixel wide can see a different problem after compression.

To isolate that effect, I built a tiny inspection task with three textures, a fixed classifier and a controlled JPEG export. It runs on a CPU without downloading a pretrained model.

**Three patterns, 300 images**

The test uses 100 grayscale images per class. Each image is 32 by 32 pixels. It contains alternating vertical stripes, horizontal stripes or a checkerboard. Contrast varies across examples, and Gaussian noise makes weak patterns harder to recover.

The classifier subtracts a mid-gray background and measures alignment with each of the three clean patterns. It chooses the pattern with the largest score. The same 300 source images pass through each compression setting independently.

| JPEG quality | Correct out of 300 | Correct in the 75 lowest-contrast cases | Mean JPEG bytes |
|---|---:|---:|---:|
| Original | 300 | 75 | — |
| 95 | 300 | 75 | 842 |
| 75 | 298 | 73 | 542 |
| 50 | 288 | 63 | 463 |
| 25 | 260 | 55 | 401 |
| 10 | 188 | 27 | 355 |

Moving from 95 to 75 saved about 300 bytes per image at the cost of two additional errors. Moving from 25 to 10 saved only 46 more bytes while adding 72 errors.

**Where the first failures happened**

At quality 50, all twelve errors occurred in the lowest-contrast group. An evaluation dominated by bright, obvious patterns would have missed that early warning. The signal in these images lives in rapid changes between neighboring pixels. JPEG can discard fine detail during quantization, which makes this test unusually sensitive.

A maximum-score tie goes to the first class in this implementation. At very low quality that decision rule can affect the class breakdown. A production inspection system could flag near-ties for review instead.

**Choose an operating point on your own images**

Keep an untouched reference set from the actual camera. Include the smallest markings, dimmest lighting and most difficult backgrounds. Measure class-specific errors, upload size and processing latency at every export setting. If an app resizes images before upload, test resizing separately and then in combination with compression.

There is no universal quality threshold in these numbers. They describe three synthetic patterns and one template matcher. The useful question is how much signal your application can lose before a decision changes.

**Reproduce** · [Experiment code](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/reproduce.py), [results](https://github.com/MudassirAbbass/FieldNotes/blob/main/evidence/results.json) and the [Pillow JPEG guide](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html#jpeg).

</details>

[Explore the data and scripts](https://github.com/MudassirAbbass/FieldNotes/tree/main/evidence) &nbsp; · &nbsp; [Back to articles ↑](#articles)

## Full-stack projects

### [RunTab](https://github.com/MudassirAbbass/RunTab) · What do retries buy you?

In a synthetic log of 48 AI tasks, a two-attempt limit would have saved **$4.44** and lost **7 completions**. Import your own CSV, move the limit and inspect every affected task. RunTab uses Python, SQLite and JavaScript.

[View the dashboard](https://github.com/MudassirAbbass/RunTab/blob/main/docs/overview.png) · [Try the sample data](https://github.com/MudassirAbbass/RunTab/blob/main/examples/attempts.csv)

### What happens when the data shifts?

I generated 1,000 synthetic examples and changed the distribution halfway through. The same classifier made **32 mistakes in the first 500 rows and 116 in the next 500**.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/MudassirAbbass/MudassirAbbass/main/assets/model-lab-mobile.svg">
  <img src="./assets/model-lab.svg" width="100%" alt="GhostDataset generated 1,000 rows. DataAutopsy measured an error increase from 6.4% to 23.2%. A separate DecisionLens model classified 179 of 199 held-out examples correctly.">
</picture>

1. **[GhostDataset](https://github.com/MudassirAbbass/GhostDataset)** generates repeatable datasets. I used seed 42, set the current shift to 60% and left the other sliders at zero.
2. **[DataAutopsy](https://github.com/MudassirAbbass/DataAutopsy)** compares predictions across the two periods. Every mistake in the second half was a false positive.
3. **[DecisionLens](https://github.com/MudassirAbbass/DecisionLens)** trains a separate logistic regression model. I used `signal` and `context` to predict `actual`, then checked its predictions on 199 held-out rows.

### Tools for everyday work

| Project | What you can do |
| --- | --- |
| **[ProofFrame](https://github.com/MudassirAbbass/ProofFrame)** | Check a README’s claims against a GitHub repository, local folder or ZIP. |
| **[ContextRewind](https://github.com/MudassirAbbass/ContextRewind)** | Save Git context, decisions and open tasks before switching projects. |
| **[BugCinema](https://github.com/MudassirAbbass/BugCinema)** | Replay a browser interaction trace and jump to recorded errors. |
| **[RepoTimeMachine](https://github.com/MudassirAbbass/RepoTimeMachine)** | Watch folders grow or shrink across commits without checking out old versions. |
| **[ModelSwitch](https://github.com/MudassirAbbass/ModelSwitch)** | Rank local models by task and available resources, then run one with Ollama. |
| **[PrivacyMirror](https://github.com/MudassirAbbass/PrivacyMirror)** | Review text or DOCX files locally and export a redacted plain-text copy. |
| **[FlowBridge](https://github.com/MudassirAbbass/FlowBridge)** | Control slides or media on a Windows PC from an Android phone over USB. |

Each app runs locally with Node.js 24 or newer. Open its folder and run `node server.mjs`, or double-click `Start.cmd` on Windows.

## Machine learning experiments

<picture>
  <source media="(max-width: 960px)" srcset="./assets/experiments-mobile.svg">
  <img src="./assets/experiments.svg" width="100%" alt="Document Radar recorded 6 lower scores in 24 searches. VisionQueue flagged 14 of 40 digits. EdgeVision measured median CPU times of 9.23 and 11.66 ms.">
</picture>

**[Document Radar](https://github.com/MudassirAbbass/Document-Radar)** · How much context can a search model lose? Shortening passages kept the right source in first place for [all 24 questions](https://github.com/MudassirAbbass/Document-Radar/blob/main/reference.json), but six similarity scores fell.

**[VisionQueue](https://github.com/MudassirAbbass/VisionQueue-Inspection-Lab)** · When the two leading predictions are close, a reviewer can inspect the digit and correct the label. The [sample queue](https://github.com/MudassirAbbass/VisionQueue-Inspection-Lab/blob/main/reference.json) flagged 14 of 40 images.

**[EdgeVision](https://github.com/MudassirAbbass/EdgeVision-Benchmark)** · In a [CPU benchmark](https://github.com/MudassirAbbass/EdgeVision-Benchmark/blob/main/reference.json), stopping SqueezeNet at Fire 5 instead of Fire 9 cut median latency by 2.43 ms. Accuracy on the digit sample dropped from 87.5% to 67.5%.

## Apps and web design

<a href="https://github.com/MudassirAbbass/motionpad-x">
  <img src="./assets/motionpad.svg" width="100%" alt="MotionPad X illustration showing an Android phone steering a car on a sunset highway">
</a>

**[MotionPad X](https://github.com/MudassirAbbass/motionpad-x)** · I turned an Android phone into a racing controller for Windows. Tilt the phone or turn the touch wheel to steer over local Wi-Fi. [Setup guide](https://github.com/MudassirAbbass/motionpad-x#connect-and-drive)

**[Dastarkhwan](https://github.com/MudassirAbbass/Dastarkhwan)** · I designed a fictional Pakistani restaurant site with an interactive menu, scroll-driven food photography and a demo reservation flow. [Visit the live site ↗](https://dastarkhwan-production.up.railway.app/)

## Calendar art

I used Git timestamps to draw three patterns across 2024–2026. Each colored day is a pixel in the [generated artwork](https://github.com/MudassirAbbass/calendar-art).

<a href="https://github.com/MudassirAbbass/calendar-art">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/calendar-still.svg">
    <img src="./assets/calendar-flight.svg" width="100%" alt="A rocket crosses three generated calendars, with 155 lit days in 2024, 265 in 2025 and 242 in 2026">
  </picture>
</a>

[All repositories](https://github.com/MudassirAbbass?tab=repositories) &nbsp; · &nbsp; [Back to projects ↑](#full-stack-projects)
