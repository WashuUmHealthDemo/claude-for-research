[← All demos](../README.md)

# 01 · Claude Edu chat: from rough notes to a study plan

**Tool:** Claude Edu (desktop app or claude.ai). No setup, no code.
**Data:** fictional lab-meeting notes for "STEADY-2", the follow-up to the STEADY pilot.

| file | what it is |
|---|---|
| `rough_study_notes.txt` | messy notes after a lab meeting: the starting point |
| `project_instructions.md` | instructions to paste into a Claude Project so Claude acts as a skeptical research partner every time |

## 1. Prompting: from vague to sharp, then make it push back
Try the vague version first and notice how generic the answer is:
```
Help me plan a study about a sleep app.
```
Now brief it the way you'd brief a smart new intern:
```
I'm a clinical researcher at WashU planning a follow-up to a pilot RCT of a smartphone
sleep-and-stress program for shift-working residents and nurses. Pilot: n=120, 8 weeks,
PHQ-9 improved ~3 points more than control, adherence predicted benefit, EMA response
dropped to ~40% in control by week 6.

Give me 3 candidate designs for the next trial in a comparison table (arms, primary outcome,
rough sample-size driver, biggest risk). Keep it to one screen.
```
Then ask it to argue with you. This is the most underused move:
```
Now act as a skeptical NIH study-section reviewer. What are the 3 weakest assumptions
in what I just told you, and what would you want to see before you believed them?
```

## 2. Rough notes → study plan
Attach `rough_study_notes.txt`:
```
These are my messy notes after a lab meeting. Turn them into a one-page study plan draft:
1. Aims (primary + secondary)
2. Design and arms
3. Population, recruitment and retention considerations
4. Measures and data flow (note where IRB will ask about vendor cloud data)
5. A "Decisions the PI still needs to make" table with options and trade-offs

Do not invent facts that aren't in my notes. Mark inferences as [inferred].
```
Look at: the decisions table (Claude organizes, you decide) and the `[inferred]` tags.

## 3. Literature, and knowing when to use other tools
Turn on **web search**:
```
Find 4–6 peer-reviewed studies (2019 or later) on digital CBT-I or sleep interventions
for shift workers or medical residents. For each: citation, design, n, main finding, and
a link. Then tell me which claims you could NOT verify.
```
```
Pick the second citation. Quote the exact sentence from the abstract that supports
the finding you attributed to it.
```
Click every link. Claude is great for getting oriented, but it isn't a systematic review. For that, use PubMed, Scopus, or Covidence, and Becker Library's librarians.

## 4. Reusable instructions: a Project
Create a Project called **Research Partner: STEADY-2**. Paste `project_instructions.md` into its instructions and add
`rough_study_notes.txt` to its knowledge. In a new chat inside the Project:
```
What's the biggest risk to recruitment, and what should I decide first?
```
You don't have to re-explain anything. The Project carries your context into every chat.

## 5. Check the work
```
Audit your last answer. List every factual claim, mark each as (a) from my notes,
(b) general knowledge you're confident in, or (c) needs verification, and tell me
how I'd verify each (c).
```
Claude can help check its work, but you're the final check.
