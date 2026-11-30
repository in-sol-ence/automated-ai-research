# How to read and take notes

## Where everything goes

| What you want to save | Where to put it |
| --- | --- |
| Notes about one paper | Its page in [`papers/`](papers/) |
| A confusing equation, claim, or passage | The paper page's **Questions** section; include a page or section reference |
| Your understanding of the method and experiments | The paper page's **Reading notes** section |
| Your conclusion after reading | The paper page's **My assessment** section |
| An idea for an experiment | **My assessment → Experiment to try**, or a linked issue if it needs discussion |
| A comparison across papers | [`comparisons.md`](comparisons.md), linking to the relevant paper notes |
| A question you want other people to discuss | A GitHub issue linking to the paper notes |
| A new paper | Copy [`templates/paper.md`](templates/paper.md) into `papers/` and add it to the README |
| PDF highlights | Your PDF reader; copy the useful takeaway and page number into the paper notes |

## Editing directly on GitHub

1. Open the repository's paper table and click **Notes** next to the paper.
2. Click the pencil icon to edit the Markdown file.
3. Add your notes below **Reading notes**. Leave the source summary separate from your interpretation.
4. Select **Preview** to check the formatting, then **Commit changes**. Direct commits to `main` are fine for your own notes. Collaborators can propose changes in a pull request.

The repository is public: notes committed here are part of the shared collection. Keep any private scratch notes outside it.

## While reading

First read the abstract, introduction, and main result figures. Write the problem and claimed contribution in your own words. Set **Reading status** to `skimmed`.

Then trace one complete iteration of the method: what enters, what the model proposes, how the proposal is evaluated, what is retained, and what information the next iteration receives. Write that sequence under **Method**.

For each important result, record the comparison, metric, compute budget, and source location. Add the paper version to the metadata so page references stay interpretable. An author-reported result is not an independent replication.

Add questions as you encounter them. You do not need to fill every field before saving. Use a dated entry with your name or handle if more than one person is reading the paper.

After a full reading, set **Reading status** to `read` and add a short assessment. Use **Reproduction status** separately: `not attempted`, `partial`, or `reproduced`, with evidence describing what was run.

## Questions that matter for this collection

- **Goal:** What is fixed, and what is the actual intended outcome behind the metric?
- **Search:** What can change: a solution, prompt, search strategy, agent code, training rule, or model weights?
- **Novelty:** Is the result new to the run, different from known methods, or demonstrably beyond a previously known result?
- **Evidence:** What baseline was beaten? Were model, time, compute, and evaluation budgets comparable?
- **Integrity:** Can the agent change the evaluator, read test labels, influence the judge, or exploit a proxy?
- **Generalization:** Was the final method tested on data or tasks that were not used to select it?
- **Recursion:** Does an accepted improvement become part of the system producing the next improvement?

For claims about preventing cheating, write down the enforcement mechanism and tested threat model. A fixed evaluator can still have bugs or an incomplete objective. A judge's approval is evidence to inspect, not a proof of correctness.

## A small note is enough

> Your name/handle — YYYY-MM-DD — §4, Figure 8  
> Claim: evolving prompts helps the search.  
> Evidence: compare the full system with the ablation that disables prompt evolution.  
> My interpretation: this supports changing one part of the discovery process.  
> Question: do the evolved prompts transfer to a different task family?

This is an example of note structure, not a completed review.
