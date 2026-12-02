# Demo video: narration script (2:05)

You are the narrator. The video is already cut; each line below is timed to its scene and
already appears on screen as a subtitle, so read it word for word.

**The one idea judges should remember:** Unmuddle turns a pile of student answers into a
specific thing a teacher can do in the next 2 minutes.

## How to record

- Record each numbered line as its own short clip, named by its number: `01.m4a`, `02.m4a`,
  and so on. Separate clips are easier: I place each one at its exact start time, so you
  never have to match the video while speaking. One long take also works.
- Speak a little slower than normal, warm and clear, like explaining to a friend.
  Leave half a second of silence at the start and end of each clip.
- Phone voice memo is fine. Use a quiet room, phone 20 cm from your mouth, no music.
- Lines in **bold** are the moments to lean on.

## The sketch (0:00 to 0:27)

| # | Starts | Max length | Say |
|---|---|---|---|
| 01 | 0:00 | 3.5 s | This is Priya. She runs her school's AI club. |
| 02 | 0:04 | 4 s | Today she asks her group one question: how does ChatGPT answer you? |
| 03 | 0:08 | 3 s | Thirty answers come back. Most are wrong. |
| 04 | 0:11 | 3.5 s | But wrong how? And where does she even start? |
| 05 | 0:15 | 5 s | Unmuddle reads every answer and groups the wrong ones by the idea behind them. |
| 06 | 0:21 | 3.5 s | **Then it hands her a two-minute fix.** |
| 07 | 0:25 | 1.5 s | This is Unmuddle. |

## The app (0:27 to 1:51)

| # | Starts | Max length | Say |
|---|---|---|---|
| 08 | 0:27 | 4 s | Here's how it works. Learners answer in their own words. |
| 09 | 0:31 | 8.5 s | Unmuddle finds the misconceptions behind the wrong answers, ranks them, and gives you a fix for each. |
| 10 | 0:41 | 6.5 s | Start with one of twelve beginner AI lessons, or write your own questions for any subject. |
| 11 | 0:48 | 5.5 s | Learners join with a code or a QR code. No accounts, no app. |
| 12 | 0:54 | 8.5 s | Maya answers on her phone, in her own words. She thinks ChatGPT searches Google. |
| 13 | 1:03 | 3.5 s | Her answer shows up live on the dashboard. |
| 14 | 1:07 | 9.5 s | Then one click. Unmuddle checks every answer, groups the wrong ones by meaning, and names each misconception. |
| 15 | 1:18 | 2.5 s | Four learners think ChatGPT searches the internet. |
| 16 | 1:21 | 4.5 s | **And here's a two-minute fix to use in class, right now.** |
| 17 | 1:26 | 4.5 s | You can always see the real answers behind each group. |
| 18 | 1:31 | 4.5 s | The class map shows the whole room at a glance. |
| 19 | 1:36 | 8.5 s | Each learner gets kind feedback on their own answer, and a quick check question. Maya tries again. |
| 20 | 1:46 | 4.5 s | She gets it, and her dot turns plum. |

## The close (1:51 to 2:05)

| # | Starts | Max length | Say |
|---|---|---|---|
| 21 | 1:51 | 7 s | Does the grouping really work? We test it against hand-labeled misconceptions, and against a word-overlap baseline. |
| 22 | 1:59 | 5 s | **Unmuddle. See what your class got wrong, why, and what to do next.** |

Once your MiniLM or Gemini score is in, line 21 becomes: "Does the grouping really work?
Word overlap scores 0.29. Meaning-based grouping scores [your number]." Record that version.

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
