# grill-my-content

Paragraph-by-paragraph pressure testing for manuscripts, articles, figure captions, and technical prose.

`grill-my-content` is a writing-focused companion to, and inspired by, Matt Pocock's [`/grill-me`](https://github.com/mattpocock/skills). `/grill-me` interrogates a plan before implementation. `grill-my-content` interrogates prose before publication.

The idea came from using `/grill-me` on my own manuscript workflow. The pressure-test style worked well: it forced unclear assumptions, missing definitions, and weak claims into the open. This skill turns that interaction pattern into a dedicated content-review workflow.

## When To Use It

Use it when you want an agent to push back on writing instead of polishing it passively:

- manuscript introductions and discussion sections
- technical blog posts
- figure captions
- referee replies
- project notes that are becoming paper prose
- article drafts where claims need sharper evidence

## Example

This example uses a short excerpt from:

Federer LM, Belter CW, Joubert DJ, Livinski A, Lu Y-L, Snyders LN, et al. (2018) Data sharing in PLOS ONE: An analysis of Data Availability Statements. PLoS ONE 13(5): e0194768. https://doi.org/10.1371/journal.pone.0194768

The article page states that the work is available under a CC0 public domain dedication. PLOS also documents its article reuse policy here: https://journals.plos.org/plosone/s/licenses-and-copyright

### Case

> "However, only about 20% of statements indicate that data are deposited in a repository, which the PLOS policy states is the preferred method. More commonly, authors state that their data are in the paper itself or in the supplemental information, though it is unclear whether these data meet the level of sharing required in the PLOS policy. These findings suggest that additional review of Data Availability Statements or more stringent policies may be needed to increase data sharing."

**Agent reply**

> "only about 20% of statements"

This is the key number, but "statements" is too loose. Do you mean all Data Availability Statements, all coded statements, or all papers in the analysis? I would make the denominator explicit: "Only about 20% of coded Data Availability Statements..."

> "the level of sharing required in the PLOS policy"

This phrase is vague. The issue is not just a "level" of sharing; it is whether paper-only or supplement-only material contains the complete underlying dataset needed for reuse, reanalysis, or verification. Would this be stronger as: "though it is unclear whether these materials contain the full underlying datasets required by the policy"?

> "additional review ... or more stringent policies"

These are two different interventions. Review checks whether authors filled out the statement clearly; stricter policy changes what authors are required to do. I would split the logic: "These findings support closer review of Data Availability Statements and suggest that stronger requirements may be needed to shift authors toward repository-based sharing."

Blocking question before moving on: do you want this paragraph to make the narrow claim that statement review should improve, or the broader claim that the policy itself should become stricter?
