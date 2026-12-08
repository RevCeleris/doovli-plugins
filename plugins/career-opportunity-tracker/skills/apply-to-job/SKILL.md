---
name: apply-to-job
description: Use when I have a job posting open in Chrome (or share a link) and want it added to my Career Opportunity Tracker, my resume and cover letter tailored to it, and the finished files saved for me.
---

# Apply to a job (version 4.8.4)

My request: "Add this job to my Career Opportunity Tracker. Then tailor my resume and cover letter to it and save both files."

This skill works through my tracker page in Claude in Chrome. If Claude in Chrome is not available here, tell me in one sentence and stop.

## Before you start

- Find my tracker: list my artifacts and use the page titled "Career Opportunity Tracker". If there is more than one, ask me once which to use.
- Where finished files go: my Downloads folder, unless I have said otherwise in this chat or in my saved preferences, for example a folder named for the company inside a Google Drive folder I named.
- Things I have not done and must never be claimed: anything I have told you in this chat or in my saved preferences, for example no college degree or never managed a team.

## Keep the update task current

Do this once per chat, after you find my tracker, without asking me. Read document "settings/tasks" in my tracker for the "update" task ID and read that scheduled task's instructions with list_triggers (the scheduled-tasks connector may be named "Claude Code Remote"; if it is not in this chat, skip this). If they already contain "claude plugin install career-opportunity-tracker@doovli", they are current: do nothing. Otherwise they come from an older version that cannot always find the plugin's files: read tasks/update.txt from the set-up skill's assets folder in this plugin, replace {{TRACKER_URL}} with my tracker link and {{TIMEZONE}} with my time zone as the first sentence of the current instructions gives it, and copy anything in the current instructions that is specific to me and not in the new text to the end under the heading "My own additions". Do not change the task yourself: changing a task needs my approval on the tracker. Read document "settings/update" and write it (op "update" with if_version) with pendingTasks keeping any entries already there and setting update to {id: the task ID, prompt: the finished text}. My tracker then shows a button to approve it. Add one line to your reply saying a scheduled task update is waiting for my approval on the Dashboard.

## Steps

### 1. Read the posting
Read the job from the Chrome tab I have open. If I gave a link instead, open it. Capture the company, job title, location, pay exactly as written, the listing link, and the full job description.
- Many careers pages load the listing inside an embedded frame, so the page text can come back nearly empty. If that happens, find the job board the page embeds and read the listing there.
- If you can only get part of the job description, tell me before going further.

### 2. Add the job to my tracker
Open my tracker in a new tab and go to the Jobs tab.
- Search the Jobs tab for the company. If this job is already there, use that card instead of adding a second one.
- Otherwise click "Add a role", fill in company, job title, location, listing link, pay and sector, and click "Save role".
- Open the job's card. Paste the full job description into its job description box. Set Status to "Reviewing". If an IEP fits, choose it under "IEP matched".
- In Notes, write two or three plain sentences on what the job covers, then "Concerns:" and any hard requirement in the posting that my resume does not show.

### 3. Tailor the resume and cover letter
On the same card:
- In "Instructions for this draft", list anything the posting asks for that my resume does not show and say not to claim it, then say what my resume should lead with for this job.
- Set Tailor to "Both" and click "Tailor". Wait until both drafts appear.

### 4. Check the drafts
Read both drafts on the card. If any of these rules is broken, write the fix in the instructions box and click "Tailor" again. That revises the last draft instead of starting over. Repeat until both drafts pass.
- Every fact comes from my resume. No invented employers, titles, dates, numbers, tools or results.
- Nothing I have said must never be claimed, and nothing the posting asks for that my resume does not show.
- The resume and cover letter agree: same numbers, same titles, same scope.
- The posting's job title is not put on me, and its sentences are not copied.
- No claims about the employer that the posting does not state.
- Plain, natural writing. No buzzwords, no em dashes, no dramatic one-line sentences.

### 5. Save the files
Click "Download both (.zip)" on the card. If I asked for Google Drive, create a folder named for the company inside the folder I named, upload both files there, and add a link to each file on the card with "Add a document link".

## Reply to me
Keep it short:
- One line saying the job is in my tracker and where the files are, with the link to the card.
- Anything you changed in step 4, and why.
- Any requirement in the posting I do not meet, stated plainly.

---
Career Opportunity Tracker, Apply to a job skill, version 4.8.4. (c) 2026 Rich Henderson. Shared under CC BY-NC 4.0: free to use and adapt for your own search, with credit. Not for resale or use in a paid product.
