# ST

I've built and run companies, raised capital and done cross-border acquisitions.
I've worked inside global technology companies, alongside venture funds and
founders, and as a CEO responsible for making the whole thing work.

I still work on fundraising, M&A and advising businesses. I'm also building
software with AI. Mostly things I want to use myself: family finances that are
scattered across accounts, meetings I don't want to lose track of, and years of
documents that should be easier to find and make sense of.

I set the product requirements, decide what to test and choose what to
pursue. AI agents write much of the code and run technical checks. For
example, OpenAI Codex implemented the [ExtractCheck fidelity suite](https://github.com/St-Gonne/extractcheck/pull/10)
and ran the parser comparisons. Claude and Replit's agent also contributed
to projects here. The individual repositories describe those roles and
credit outside contributors.

## If your startup reads spreadsheets

Here's a small one to try with your team. Five cells go into a spreadsheet
parser. Five come out. The check passes ... until someone asks how B2 was calculated.
Read the saved value and you get `6`. Read the formula and you get `=A2*2`.

I worked with Codex to build a check that points to the cell where the formula went missing.
You can try it on an invented workbook, see the two results for yourself, then
try the same check on a spreadsheet parser you use.
[Try the exercise](https://github.com/St-Gonne/extractcheck/blob/main/docs/openpyxl-demo.md) ·
[See the change and its tests](https://github.com/St-Gonne/extractcheck/pull/4)

[amroquqa99-art added a second case](https://github.com/St-Gonne/extractcheck/commit/5280a6651904661405dc9ec12ef3a77ed2db8aab).
When the workbook has no saved value for B2, the same parser in cached-value
mode returns only four cells. This time B2 disappears altogether.

In a separate project, [slegarraga](https://github.com/St-Gonne/meetingintel-phone-ingest/pull/11)
added tests for invalid dates and daylight-saving changes in the
phone-ingest toolkit. Those are exactly the kinds of details you want caught
before sorting a pile of recordings by date.

## What I'm working on

| Project | Why it exists | What you can get here |
| --- | --- | --- |
| [ExtractCheck](https://github.com/St-Gonne/extractcheck) | Find what a document extractor lost before trusting search built on top of it. | An offline, runnable benchmark using generated documents. |
| [MeetingIntel](https://github.com/St-Gonne/meeting-intelligence-system) | Turn private recordings into notes, follow-ups and a daily brief. | Application source, a model-free inbox demo, terminal instructions and lessons from use. Real-model setup is still an early contributor path. |
| [MoneyMoney](https://github.com/St-Gonne/moneymoney) | Help my family see what we own, where the numbers come from and what's missing. Includes a simpler view being built for my dad. | Current Clarity source, a runnable local demo with invented data, screenshots and specific contribution issues. Real-data self-hosting still needs work. |
| [Visual Speaker Lab](https://github.com/St-Gonne/visual-speaker-lab) | Explore when a meeting tile gives enough evidence to suggest where speech came from. | Six invented examples and a local HTML report. No video processing or identification. |
| [MeetingIntel Phone Ingest](https://github.com/St-Gonne/meetingintel-phone-ingest) | Review timing and gaps before joining chunks of a phone recording. | An offline test suite and a CLI for fetching, reviewing and joining recordings. |
| [Voice ID](https://github.com/St-Gonne/meeting-intelligence-system/blob/main/docs/VOICE_ID.md) | Suggest who spoke, with a person confirming the match and choosing what to retain. | A separate module inside MeetingIntel, a runnable synthetic lifecycle demo and calibration work to help with. |
| [AI Chief of Staff](https://github.com/St-Gonne/ai-chief-of-staff) | Keep commitments and context across conversations instead of starting again each time. | Design notes, templates and a small script. |

[Ghost Coach](https://github.com/St-Gonne/ghost-coach) is an earlier, paused
prototype with mock integrations. My [Paisa fork](https://github.com/St-Gonne/paisa)
carries dependency updates. The [original project](https://github.com/ananthakumaran/paisa)
is the place to start for Paisa.

ExtractCheck, Visual Speaker Lab and the phone-ingestion toolkit use Apache-2.0. MoneyMoney,
MeetingIntel application code and Voice ID use MIT, including commercial reuse. Older
architecture documents have their own terms. Real financial records, recordings and
personal context stay private.

If you're working on a similar problem, a specific bug, an independent run or a
small improvement is useful. Useful places to start are [MeetingIntel setup and accuracy](https://github.com/St-Gonne/meeting-intelligence-system/issues),
[Voice ID calibration](https://github.com/St-Gonne/meeting-intelligence-system/issues/9),
and [MoneyMoney usability and performance](https://github.com/St-Gonne/moneymoney/issues).
The demos use invented data. You do not need access to my setup to try them.
