# Demo video script (3 minutes)

**The one idea judges should remember:** Unmuddle turns a pile of student answers into a
specific thing the teacher can do in the next 2 minutes. Everything in the video builds
to the 2-minute fix.

## Before you record

- Run the app with your Gemini key, and do one full run first so the real misconception
  names and fixes are ready and you know what they say.
- Have the README results table filled in with your real MiniLM and Gemini numbers.
  Scene 6 depends on them.
- Two windows: the dashboard (laptop, 1280x800 or larger) and the learner page (phone,
  or a narrow browser window).
- Record with QuickTime (File > New Screen Recording) or OBS. Speak slowly; the script is
  about 420 words, which fits 3 minutes with pauses.
- Turn off notifications. Zoom the browser to 110% so text is readable on YouTube.

## Scene by scene

| Time | On screen | Say |
|---|---|---|
| 0:00 | Landing page, hero animation playing | "I'm a TA for a data science class of 50 students. After I grade, I know who got a question wrong. I don't know why. And if I can't see why, I can't fix it." |
| 0:15 | Hero animation clusters form | "That's even harder for student leaders teaching AI to beginners. Beginners pick up myths fast: ChatGPT searches the internet, computers can't be biased. Unmuddle finds those myths, and tells you what to do about them." |
| 0:30 | Click Lesson 8, dashboard with QR code | "A leader picks a lesson, or writes their own questions for any subject. Learners scan the code. No accounts." |
| 0:40 | Phone: answer "It searches Google and summarizes the results" | "Learners answer in their own words, not multiple choice, because the wording is where the misconception shows." |
| 0:55 | Laptop: open the demo class, press Find misconceptions, the three progress steps light up | "Three steps. Gemini checks each answer against the reference answer. Sentence embeddings group the wrong answers by meaning. Then the model names each group and writes a fix." |
| 1:15 | Results appear; point at the top misconception card | "Here's what I'd want as a teacher. Not '42 percent got it wrong'. Instead: 5 learners believe ChatGPT searches the internet." |
| 1:30 | **Hold on the 2-minute fix. Read it out.** | "And here's what to do about it, in class, right now: [read the fix on screen]. That's the core of Unmuddle. Every misconception comes with a 2-minute action." |
| 1:50 | Open "What they wrote"; show the example answers | "The leader can always check the reasoning: these are the actual answers in this group, so nothing is hidden behind the AI." |
| 2:00 | Class map at the top | "The class map shows the whole room at once: who got it right, and which misconception everyone else is in." |
| 2:10 | Phone: feedback card and check question; answer it correctly | "Each learner gets feedback on their own answer, and a new quick understanding check." |
| 2:20 | Laptop: the learner's dot turns plum | "When they pass the check, their dot turns plum. It's a quick check, not proof they've learned it for good, but it tells the leader whether the fix landed." |
| 2:30 | README results table | "Does the grouping actually work? We hand-labeled the misconception behind every wrong answer and scored the groups with the Adjusted Rand Index. Word overlap scores 0.29. Meaning-based embeddings score [your number]. And the code runs the same test on Eedi, where experts labeled real students' mistakes." |
| 2:50 | Landing page | "Unmuddle: see what your class got wrong, and why, and what to do next." |

## Questions a judge may ask, and short answers

- **"Isn't this just an LLM wrapper?"** The LLM is one step. The grouping is done by
  embeddings and clustering, which we measured against hand labels and a word-overlap
  baseline. The value is the workflow: answers, then misconceptions, then a teaching
  action, then a quick check.
- **"How do you know a cluster is a real misconception?"** We score clusters against
  labeled misconception categories with ARI, and compare meaning-based embeddings with
  TF-IDF. The LLM also merges groups that turn out to be the same misconception, and the
  leader sees the actual answers in each group.
- **"What if the AI is wrong?"** Grading is anchored to the leader's reference answer, and
  every misconception shows the real answers behind it, so the leader stays in control.
  Flagging low-confidence grades is the next step.
- **"Does a plum dot mean they learned it?"** No. It's a quick understanding check that
  tells the leader whether the fix landed, not a measure of long-term learning.
