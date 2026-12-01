# Weekly editorial discussion workflow

Updated October 29, 2026 to match the user's clarification: this original chat creates weekly chats and attaches a separate daily scheduled task to each weekly chat. It does not route daily messages.

## Original chat: weekly setup
Every Wednesday at 06:00 America/Denver, create the next Tuesday issue's fresh discussion chat (window preceding Tuesday through Monday) and create a daily 06:00 heartbeat targeted directly to that chat's threadId. The Wednesday opening discussion must include the preceding Tuesday's news releases. Save both IDs in .newsroom/editorial-discussions.json. Reconcile existing chats and automation files before retries; never create duplicates. For late runs use the appropriate upcoming Tuesday and combine missed research days.

## Weekly chat: its own daily task
Each weekly chat receives its daily heartbeat directly, rather than messages from the original chat. Research meaningful latest AI developments, discuss 3–5 strong candidates with primary links, relevance, evidence stage and limitations, and invite the user's views. Cover positive applications and broader AI news: models, interpretability, safety, wealth, labor and access. Explain for skeptical nontechnical readers. Avoid repeats, stay quiet on no news, and save concise source-linked notes under editorial/research/weeks/ISSUE-DATE/ without overwriting existing material.

On its issue-date Tuesday at 06:00, or first later run, review that chat's entire conversation, notes and user feedback. Present story choices and 2–3 deep-dive angles, then collaborate with the user to create the draft and deep dive together. Do not automatically finalize selections. After posting that invitation, delete that week's daily task using the heartbeat automation_id and mark reviewRequested in private state. If the invitation already exists, delete without repeating. This retirement prevents old chats continuing to collect news.

## Editorial boundaries
Read editorial/brief.md and editorial/pipeline.md for evidence and approval requirements. The scheduled discussion phase described here replaces their older automatic weekly-drafting timing. Preserve 3–4 worthwhile current good-news stories where supported, one nonrepeated historical story from before September 2026, an educational AI fact, a data-center fact and collaboratively chosen deep dive. Retain honest revision-bound source reviews and required checks. No automatic approval, publication, release, credentials, commit/push or email scheduling/sending.

## State and setup
Private state .newsroom/editorial-discussions.json maps issue dates to threadIds, dailyAutomationIds and review state. Never archive prior chats automatically. User explicitly authorized weekly creation and daily tasks in those chats. Use a matching saved local project if available (list_projects first); otherwise a local projectless chat with explicit repo paths, not an invented project ID or new checkout. Repository /home/jtvanwage/dev/ai-actually, Windows \\wsl.localhost\Ubuntu\home\jtvanwage\dev\ai-actually.

The November 3 daily task completed its review and retired. The next coordinator run is Wednesday November 4 at 06:00, creating the November 10 chat and a daily 06:00 task; its news window is November 3–9. Existing issue 007 dated October 27 stays pending in the original chat.

Runs are local and depend on Codex being available. Catch up missed days in one discussion; do not replay a backlog.
