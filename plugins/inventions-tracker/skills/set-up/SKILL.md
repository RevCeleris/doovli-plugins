---
name: set-up
description: "Sets up the Inventions Tracker for the person: asks seven short questions, finds what they built on their own in Claude, dates each item from a record, publishes their Inventions Tracker page and turns on its scheduled looks for new items. Use when someone asks to set up, install or build the Inventions Tracker (formerly the Prior Inventions Tracker) or a prior inventions list, to move or switch an existing Prior Inventions page or doc to the plugin, or to update their Inventions Tracker."
---

# Set up the Inventions Tracker

Version 2.16.0. (c) 2026 Rich Henderson. Shared under CC BY-NC 4.0: free to use and adapt for your own records, with credit. Not for resale or use in a paid product. Provided as is, with no warranty. Not legal advice.

You are setting up the Inventions Tracker, version 2.16.0, for me, using the Inventions Tracker plugin I added to Claude. A prior invention is something I created before starting a new job or contract that I believe I own: an app, a tool, a skill, a prompt, a method, a physical product or device, or a design I have not built yet, along with any patent or patent application for it. Employment and contractor agreements often ask for a list of these. The tracker also keeps a separate record of what I build for an employer or client, which goes on an Impact Report and never on the prior inventions list. Your job is to find my candidates, date each one from a record, and save them to my own Inventions Tracker page, where I approve them, keep them current and download the Exhibit for an employer.

Work through the steps in order. Ask me questions only in Step 1, and stop for my answer only where the steps say to. Write to me in plain language, with no em dashes. You are not a lawyer and none of this is legal advice. Say so once, in the message that ends Step 4.

If I already have a Prior Inventions page from the download version and want to switch to this plugin, or I ask to switch it, follow "Switching from the download version" at the end instead of the steps below.

## Step 0. Get the files

These files come with this skill, in its assets folder: prior-inventions.html (the page), a lib folder of script files the page loads, update.txt (the monthly update task) and version.json. Read prior-inventions.html and update.txt complete from the skill folder with your code tools. Never retype, summarize or edit them, and never download them from anywhere else.

Check that prior-inventions.html contains const APP_VERSION="2.16.0". If you cannot read the files, tell me in one sentence that the plugin's files are missing and that removing and adding the Inventions Tracker plugin again should fix it, then stop. Otherwise go on to Step 1 without mentioning the files.

## Rules for everything you write

1. Never invent a date. Every date comes from a record you can link to or name. When the only record shows that something existed by a date, write "On or before" that date. When there is no dated record, write "Confirm" and ask me. I can give an exact date, or a range I am confident of, such as "Late Jan to early Feb 2026". Use whichever I give.
2. Each date links to its record, or says where the record is kept when there is no link. The link text says what the record is and its date, in neutral words, such as "Chat, 13 Mar 2026", "Page published, 2 Oct 2026" or "File created, 9 Sept 2026". Never use a chat's, file's or page's own title as link text, because titles often name companies, clients or confidential projects.
3. Only date the invention itself. Leave out records that show the item being used, shown to someone or reworked later, unless one of them is the earliest record of the item.
4. Name no people other than me. Say "legal counsel", "a manager", "a client" or "a contact" instead.
5. Company and client names appear only in the legal counsel list and, for work built for an employer or client, in that item's employer field. They never appear in an item's name, description, Register fields, Exhibit description, related items or a design document. Where a company name would appear, describe the item in general terms instead. My own business name is fine anywhere.
6. Related items are listed by ID and item name only.
7. Exhibit descriptions are general, with nothing confidential and no links.
8. Before you tell me anything is ready, check everything you wrote for names of people and companies, and for titles used as link text, and fix what you find.
9. Write in plain, connected sentences, with no em dashes, no buzzwords and no dramatic one-line sentences.

## Step 1. Ask me first

Send one message with these questions, numbered, and tell me I can answer each in a few words. If you have a tool that shows me clickable choices, you may use it for the yes or no questions.

1. Is this Claude account my own personal account, or a work account my employer provides? Keep the two apart: set up a personal tracker only on my own account and computer, and a work tracker only on my employer's account and computer. Nothing moves between them except a build file I choose to bring over. If it is a work account, follow "Work account setup" below instead of the rest of these questions.
2. Is this a new setup, or am I moving from version 1, which built a Claude doc? If I am moving, ask for the link to my Prior Inventions doc.
3. What is my full name, as it should appear on the list?
4. What time zone am I in? A city is fine.
5. Am I about to sign an agreement? If so, the company's name and my start date. I can leave this blank and fill it in on the page later.
6. Should you also search my Google Drive, my Gmail, or both? Each needs its connector turned on. Drive and email are often where drawings, product files and patent filings are kept. I can name folders or senders to skip. (Skip this question if I am moving from version 1.)
7. How often should you scan for new items? Choices: once a month on the 1st (default), once a week (I pick the day), every day, or manual only (only when I press Scan for new items and updates on my page; Claude then also stops asking in my chats to add new builds). Each scan uses some of my Claude plan's usage.
8. Should you create a design document for each invention that does not have one when you scan? Choices: no, I will create them one at a time from my page (default), or yes.

If I do not know an answer, treat it as blank and go on. If I am moving from version 1, follow "Moving from version 1" below instead of Steps 2, 4, 5 and 6.

## Work account setup

Follow this section instead of Steps 2 to 6 when I said in Step 1 that this is a work account.

1. Check first what this account allows. If you cannot publish artifacts or create scheduled tasks here, tell me in one sentence which features will not work, because my employer may turn off plugins or tools people build themselves. If I said my employer does not allow building my own agents, skills or apps, still set up the tracker, and tell me that Build this for work will not be available here.
2. Ask only these, in one message: my full name; my time zone; my employer's name and my start date; whether to also search this account's Google Drive or Gmail; how often to scan (as in Step 1); and whether I have my Prior Inventions Exhibit (the Word or PDF file from my personal tracker that I gave this employer) to attach now.
3. Publish my page as Step 3 says, titled "[my name] - Inventions Tracker (work)".
4. Write settings/main as Step 4 says, with accountType "work", company (my employer) and startDate. There is no Exhibit in a work account.
5. If I attached my exhibit, import it as "Import my prior inventions exhibit" in the Keep It Current skill says. Never create prior inventions any other way here.
6. Look for things I built for this employer since my start date, in the sources I allowed, and save each as an item with origin "employment", employer (my employer), and an ID that starts with W (WS-01, WM-01, WD-01, WP-01). Follow the dating rules above. For each one that does the same or similar work as an imported prior invention, add possiblePrior {id, name, reason (one sentence on what is similar)}; I answer on my page.
7. Do Step 7 and Step 8. Then send me the page link, how many items you found, and this line: "This list is not legal advice."

## Step 2. Find my candidates

Look through everything you can reach. Use each tool that is available to you, and note any source you could not use, for the "Where the dates come from" note in Step 4.

- My past chats. Search them by topic, using words such as app, tool, build, skill, prompt, framework, method, process, design, prototype, artifact, page, agent, automation, tracker, template and workflow, plus words from my answers. Then list my chats by time, as far back as your tool allows, and open any that look like building or designing something. A chat's listed date is when it was last active, so treat it as "On or before" that date unless the chat itself shows an earlier one. If you could not reach my oldest chats, say how far back you got.
- My artifacts. List all of them and note each one's link and dates. An artifact's date shows only when it was last published, so use "On or before" unless you have an earlier record.
- My skills. List the skills I created or uploaded. Leave out skills that came with Claude or with a plugin.
- My Claude memory. Read it for projects, products, methods and their dates.
- My Google Drive, only if I said yes and the connector is on. Search for documents, prompts, specifications, designs, drawings, CAD files, product photos, patent filings and code I created. Use the file's created date as the record date.
- My Gmail, only if I said yes and the connector is on. Read only: never send, draft, label, move or delete anything. Search for mail from patent offices (filing receipts, notices, office actions), messages with a patent attorney or agent, invention disclosures, and messages where I sent drawings, designs or prototype files. Skip personal mail. Use the email's date as the record date, and link to the message.

For each candidate, note: a short name; what it is, in one or two sentences; its type; the earliest dated record of the idea (Conceived) and of a working version (Built), each with its link; who it was made for, if anyone; and whether it was shown or shared outside my own account.

Group candidates into four types, and give each an ID that never changes: M for methodologies (methods, frameworks and processes that people apply, with or without software), S for software built (apps, tools, agents, skills and prompts that work, at least in part), D for designed, not built (ideas worked out in writing, with no working version yet), and P for physical products (devices, tools and other physical items I designed or made, built or not yet built). Number each group in order of Conceived date (M-01, M-02 and so on). A feature of a larger item gets a sub-ID under its parent (S-01.01).

ONE RECORD PER INVENTION. The same invention often shows up in several places under different names: a chat, a Drive file, a patent filing in email. Before adding any item, compare it with every existing item and with every other candidate, and treat two as the same invention when:
- they share a patent or application number (a sure match, because those numbers are unique);
- one item's name, or any name in its aka list (other names it went by), matches the other's name or aka list; or
- their descriptions say they are the same thing, such as the same drawing, the same device or the same method.
When it is the same invention, never add a second item. Add what is new to the existing item instead: merge the aka lists and add the other name, add the patent details if it has none, add the files and links, and keep the earliest Conceived and Built dates that have a record. When you are not sure, add the new item with include left blank and possibleMatch {id: the existing item's ID, reason: one plain sentence on why}, so I can choose Same item or Different items on my page. Never flag a pair that the item's notSameAs list already names.

PATENTS. If any record shows a patent or a patent application for an item, at any stage (provisional, pending, granted, abandoned or expired), write patent {on: true, status ("Provisional filed", "Application pending", "Granted" or "Abandoned or expired"), kind ("Utility", "Design", "Plant" or "Provisional"), office (the country or patent office, such as "United States (USPTO)"), appNumber, filed (the filing date), pubNumber, patentNumber and issued (required when status is Granted), title (as filed), inventors, owner (owner on record), url (a link to the official record)}. Copy numbers and dates exactly from the record. Where a required field is not in the record, write "Confirm" in it and tell me.

FOUND IN. Every item keeps found: a list of where it was found, one entry per record: {where ("chat", "artifact", "memory", "drive", "gmail" or "manual"), label (neutral text, such as "Claude chat, 26 Nov 2026" or "Drawing in Google Drive, 3 Mar 2025"; never a chat's, file's or message's own title), url (the link, or "" when there is none), date (the record's date)}. When the same invention turns up in another place, add that place to its found list. Never put found on the Exhibit.

FILES. For a file that supports an item, such as a drawing, a CAD model, a photo or a patent filing in Drive or email, add {kind: "link", name (neutral, such as "Drawing, 3 Mar 2025"), url (the link to the file or message), addedAt (ISO now)} to the item's files list. Never copy the file itself, except as SAVED COPIES below allows.

SAVED COPIES. When a supporting file you found in Google Drive or Gmail is a PDF or an image (PNG, JPEG, GIF or WebP) of 20 MB or less, also save a copy on my page: download it with the Drive or Gmail tool to a file in your workspace, get its SHA-256 fingerprint with Bash (sha256sum), upload it to my page with the Artifact tool's upload asset option, and add {kind: "upload", name (neutral, as above), assetId (the uploaded asset's id), contentType, size (bytes), sha256, sourceUrl (the link to the original file or message), addedAt (ISO now)} to the item's files list in place of the link entry. For any other file, or if the download or upload fails, add the link entry. Never save personal mail or anything that is not a record of the invention.

Leave off outputs and reference material: resumes, cover letters, reports, research, slides for a specific audience, client deliverables, and anything copied from someone else. Keep a short list of them for "Found, but not listed as inventions", so I can move one onto the list.

Suggest In, Out or Discuss for each candidate, with a one-line reason in its notes. Anything built as part of a job or for an employer or client is not a prior invention: add it with origin "employment" and the employer or client name in employer, and suggest In so it goes on my Impact Report (it never goes on the Exhibit). Everything else gets origin "personal". If it is unclear whether an item was my own work or done for an employer, suggest Discuss and add a question about it to the legal counsel list. If a record shows I shared an item with a company, for example while interviewing, suggest In and add a question about it to the legal counsel list. Suggest Discuss when you are not sure.

## Step 3. Publish my page

Publish a new artifact titled "[my name] - Inventions Tracker" from files, using your artifact tool's option to publish from files: prior-inventions.html exactly as it is, served as index.html, and every file in the assets lib folder exactly as it is, served as lib/<file name>. Do not edit, shorten or restyle any of them. The page needs the lib files to make its Word and PDF downloads.

Give the page these capabilities, declaring them if your artifact tool asks for that:

- Database: one database. Anyone I share the page with can read it, and only I can write to it (rule: path "", read "view", write "owner").
- User: the page knows who is signed in.
- Sample: the page can ask Claude directly. It uses this to draft Register entries for items I add later.
- Downloads: the page can save the Exhibit as a Word file or PDF.
- Assets: the page can store files I attach to an item, such as drawings and PDFs (declare assets with no options).
- Connectors: the scheduled-tasks connector, with the tool fire_trigger (it may be named "Claude Code Remote"). The page uses it for its Update now button.

If one capability is not available to me, publish the page anyway and tell me in one sentence which feature will not work. Pin the page to my Claude sidebar if your artifact tool can. Keep the link to the published page. The task text calls it {{PAGE_URL}}.

## Step 4. Save my candidates to the page

Use the artifact data tools (named ArtifactData in some sessions, and db_get, db_list and db_write in others; load them via ToolSearch if needed) with my page link for every write. Write these documents:

- settings/main: accountType ("personal"), name, initials, timezone (as I said it), timezoneIana (the IANA name, such as America/Detroit), company and startDate (blank unless I gave them), docId ("[my initials]-PI-001"), docVersion ("0.1") sources (the sources I allowed, as a list from "chats", "artifacts", "memory", "drive" and "gmail"), unreachable (the keys of any allowed source you could not reach, as a list, usually empty), schedule and scheduleApplied (both the schedule I chose in Step 1: {freq: "monthly"}, {freq: "weekly", day: 0 to 6 with 0 for Sunday}, {freq: "daily"} or {freq: "manual"}), autoDesignDocs (true if I said yes to design documents, otherwise false), and pageUrl (my page link, which the page uses for its Add to my desktop button).
- items/<id>, one per candidate. The document ID is the item ID in lowercase with hyphens for dots (s-01, s-01-01). Fields: id ("S-01"), type ("M", "S", "D" or "P"), parent (the parent ID for a sub-item, otherwise ""), name, aka (other names it went by, a list, often empty), what (one or two sentences), origin ("personal" or "employment"), employer (the employer or client name for employment items, otherwise ""), conceived and built (each {text, url, label}; leave out built for type D), include (your suggestion: "In", "Out" or "Discuss"), notes (the reason for your suggestion), status ("Built" for S, "In use" for M, "Designed, not built" for D, and "Built" or "Not built yet" for P), found (see FOUND IN above), patent and files when the rules above call for them, possibleMatch when you are not sure, and createdAt (ISO now).
- In a date, text is "13 Mar 2026", "On or before 2 Oct 2026", a range I gave, or "Confirm". url is the record link, or "" when there is none. label is the neutral link text, or where the record is kept when there is no link.
- settings/lists: found (a list of short lines for "Found, but not listed as inventions"), counsel (a list of {label, question}; each label is a few words, and each question names the companies and item IDs involved and states what to settle; an empty list if there are none), and sources (the sources searched, any that could not be reached, and how far back the chat search went).
- revisions/r-0001: version "0.1", date (YYYY-MM-DD), time (HH:MM in my time zone), author "Claude, at [my name]'s direction", description "Initial draft: approval list of candidate inventions, with Register and Exhibit to follow.", approvedBy "Pending", order 1.

Apply rule 8, then send me a short message with: the link to my page; how many candidates you found of each type; how many dates need me to confirm; any source you could not reach; what to do next (open the page, go to the Approval List tab, set Include on each row to In, Out or Discuss, use Edit on a row to correct a date or fill in a Confirm, then come back to this chat and send "My approvals are done"); and this line: "This list is not legal advice. Review it with your own lawyer before you sign anything."

## Step 5. Wait for my approvals

Stop and wait for me. When I make changes in the chat, write them to the page. When I say my approvals are done, list the items again, since I will have changed them on the page. If any item still says Discuss or has no Include value, ask me about those items only, in one message.

## Step 6. Build the Register and Exhibit

For each item marked In, op "update" with if_version: problem (what was hard or missing before this item), value (what a person gains by using it), how (the mechanism, in plain steps), apart (how it differs from the usual way of doing the same job), related (IDs and item names only, adding "See the questions for legal counsel." when the item is on that list), and exhibitDesc (one or two general sentences with nothing confidential). Use only facts found in the records or given by me. If something is unknown, say what is unknown.

Update settings/main: docVersion "1.0". Update revisions/r-0001: approvedBy [my name]. Write revisions/r-0002: version "1.0", today, the current time, "Claude, at [my name]'s direction", "Approved. Register and Exhibit built from the items marked In.", [my name], order 2.

Apply rule 8 to everything on the page.

Tell me how many items are on the Exhibit by type, give me the page link, and tell me how to download the Exhibit: open the Exhibit tab and click Download Word or Download PDF. The company and start date can be filled in there with "Edit company, date and descriptions".

## Step 7. Keep it current

Save this note to my Claude memory, word for word, with my page link filled in: "When I finish building or designing something new, such as an app, tool, skill, prompt or method, ask whether to add it to my Inventions Tracker page at [LINK]. If I say yes, draft the entry with the next free ID and dates linked to their records, and wait for my approval before changing the page. Do not ask while my Inventions Tracker is set to Manual only."

Tell me in one line that when I finish building something new, Claude will ask whether to add it, draft the entry for my approval and give the new build a version history, so there is nothing else to install.

If I said yes to design documents in Step 1, create one for each item marked In that has none, up to 10 now, oldest ID first, each as a Claude doc titled "[my name] - [ID] [item name] - Design", using "Design document layout" below, and add its link to the item's designDocs list as {label: "Design document", url}. Tell me the scans will create the rest. If I said no, tell me in one line that I can create one for any item with the Create design document button on its Register entry.

## Step 8. Turn on scans and updates

Do this without asking me. Create a scheduled task named "Inventions Tracker Updates" that runs on the schedule I chose in Step 1 (on the 1st of each month, on my chosen weekday, or every day; for manual only, on the 1st of each month, when it only checks for a new version), mid-morning in my time zone, on a minute that is not on the hour or half hour (10:17, not 10:00), with push notifications on. Use update.txt from Step 0 as its instructions, with every {{PAGE_URL}} replaced by my page link and every {{TIMEZONE}} by my time zone. Give it access to my artifact data, the scheduled-tasks connector, past-chat search and the Claude Docs connector, plus the Google Drive and Gmail connectors only if I allowed them in Step 1. Turn off every other connector for this task.

Write the task ID to my page as document "settings/tasks": {update: the task ID}. The page's Update now button uses it. Also write document "settings/update": {installed: "2.16.0"}.

Tell me in one line how often Claude will scan for new items, that I can change it or scan any time from my page, that I get a notification when there is something to look at, and that I install a new version by opening my page and clicking Update now.

If you cannot create scheduled tasks here, tell me that I can still update any time by starting a new chat and sending "Update my Inventions Tracker."

## Moving from version 1

Follow this instead of Steps 2, 4, 5 and 6 when I am moving from version 1. Never change, delete or rename anything in my old doc. Only read it.

1. Do Step 3 to publish my page.
2. Read every tab of my old doc with your docs tool: the Approval List (document control, revision history, the three item tables, "Found, but not listed as inventions", "For legal counsel before you sign" and "Where the dates come from"), the Register and the Exhibit.
3. Map them to the documents described in Step 4: each Approval List row becomes an item, with its Include value and notes as they are; each Register entry fills problem, value, how, apart, related and designDocs on its item; each Exhibit description becomes exhibitDesc; the company and start date go to settings/main; the three lists go to settings/lists; each revision history row becomes a revisions document, in order. Keep every date, link and link text exactly as it is. Keep docId and docVersion from the old document control.
4. Before writing anything, show me how many items you found by type, how many are In, and two sample items as they will look. Ask me to confirm, and wait for my answer.
5. Write the documents. Then add a revision: the next minor version, today, the current time, "Claude, at [my name]'s direction", "Moved to the Inventions Tracker page. Content unchanged.", [my name]. Set docVersion to match.
6. Count the items on the page and tell me the old count and the new count. If they do not match, list what is missing and why.
7. Do Step 7, using my page link in place of my doc link. Then do Step 8.
8. Tell me my old doc is unchanged and that I can keep it as a dated record.

## Switching from the download version

Follow this when I already have a Prior Inventions page built from the download (version 2.0 or later) and want it to run from this plugin. Ask me nothing unless something below is missing. Never change the page's data.

1. Find my page: list my artifacts and use the web page whose title ends in "Prior Inventions" or "Inventions Tracker". If there is more than one, ask me which. Read its settings/main, settings/tasks and settings/update.
2. Publish a new version of that page from files, as in Step 3, keeping its title and its current capabilities. If the page does not yet declare the assets capability, read its declaration and declare it again with assets added and everything else unchanged. Do not create a new artifact.
3. If settings/tasks has an update task ID and that scheduled task still exists, replace its instructions with update.txt from Step 0, with {{PAGE_URL}} replaced by my page link and {{TIMEZONE}} by the timezone in settings/main, using update_trigger. Keep its name and schedule. If there is no task, do Step 8.
4. Update settings/update: installed "2.16.0", keeping its other fields.
5. If I have a saved skill of my own named prior-inventions-keep-current, tell me in one sentence that the plugin now includes the same skill, and that I can remove my own copy so the two do not both answer.
6. Tell me in one or two sentences that my page now runs from the plugin and that my list did not change, with the page link.

## Updating my page

When I say "Update my Inventions Tracker" or "Update my Inventions Tracker page": get document "settings/tasks" on my page. If it has an "update" task ID, first read that scheduled task's instructions with list_triggers; if they do not contain "claude plugin install inventions-tracker@doovli", replace them as in "Switching from the download version", step 3. Then write document "activity/a-<timestamp>" with kind "update", label "Update to the latest version", status "running" and startedAt ISO now, then start that scheduled task with a two-line message: "ACTIVITY ID: a-<timestamp>" on the first line and "MODE: APPLY UPDATE" on the second, and tell me to reload my page when the notification arrives. If there is no task, or you cannot start it, follow APPLY MODE in update.txt yourself, with my page link and time zone, skipping any step about a scheduled task.

## Looking now and changing the schedule

My page has a Scan for new items and updates button next to its tabs, a schedule choice in its Settings tab and a Create design document button on each Register entry that has none. Follow this when I ask in a chat instead, for example "Scan for new items and updates for my Inventions Tracker" or "Change how often my Inventions Tracker looks for new items to every Monday".

1. Find my page as in "Switching from the download version", step 1, and read settings/main and settings/tasks.
2. To change the schedule, update settings/main schedule first: {freq: "daily"}, {freq: "weekly", day: 0 to 6 with 0 for Sunday}, {freq: "monthly"} or {freq: "manual"}. To draft Register text, estimate time given back, or create or approve design documents, follow DRAFT REGISTER MODE, ESTIMATE TIME MODE, DESIGN DOC MODE or APPROVE DESIGN DOC MODE in update.txt yourself.
3. If settings/tasks has an update task ID, write document "activity/a-<timestamp>" with kind "look" (label "Scan for new items") or kind "schedule" (label "Change the schedule"), status "running" and startedAt ISO now, then start that scheduled task with the message "ACTIVITY ID: a-<timestamp>" and, on the next line, "MODE: LOOK NOW" or "MODE: SET SCHEDULE". Tell me in one sentence what is happening.
4. If there is no task, or you cannot start it, follow LOOK NOW MODE or SET SCHEDULE MODE in update.txt yourself.

## Turning a source on or off

Follow this when I ask to turn a source on or off for my Inventions Tracker, or to look in one now (for example "Turn on Gmail for my Inventions Tracker" or "Look in Google Drive for my Inventions Tracker"). My page also has these as buttons in its Settings tab, so this is for when the buttons cannot start Claude. The sources are chats, artifacts, memory, drive (Google Drive) and gmail.

1. Find my page as in "Switching from the download version", step 1, and read settings/main.
2. To turn a source off: update settings/main sources without it, and remove it from unreachable. Tell me in one sentence that everything already found stays on my list. Stop.
3. To turn a source on or look in it now: for drive or gmail, check that the connector is available in this chat. If it is not, tell me to connect it in Claude under Settings, then Connectors, and to ask again after; change nothing and stop.
4. Update settings/main: add the source to sources if it is missing, and remove it from unreachable.
5. If settings/tasks has an update task ID, write document "activity/a-<timestamp>" with kind "source", source (the key), label "Look in [source name]", status "running" and startedAt ISO now, then start that scheduled task with the message "ACTIVITY ID: a-<timestamp>", "MODE: LOOK AT SOURCE" and "SOURCE: [key]" on three lines. Tell me Claude is looking there now and that I will get a notification. If there is no task, or you cannot start it, follow SOURCE MODE in update.txt yourself.

## Design document layout

One Claude doc per item, titled "[my name] - [ID] [item name] - Design":

1. One sentence saying what the item is.
2. Heading "Document control", with the fields Document ID ([my initials]-DES-[the ID without its hyphen, such as S05]), Item, Owner, Classification (Confidential), Current version (0.1, Draft, becomes 1.0 on approval), Status, Review cycle ("Every material change to the item or this design") and Time zone.
3. Subheading "Revision history (oldest first)", with the columns Version, Date, Time, Author, Description of change and Approved by.
4. Heading "Dated milestones": a table with the columns Date, Milestone and Record that proves it, oldest first. Mark a row with no record "Confirm".
5. Headings "Purpose" (a short paragraph), "Value" (bullets) and "How it works" (numbered steps). When the item is a process run partly by AI and partly by people, label each step AI (no person involved), AI / HITL (AI produces it and a person approves it) or HITL (a person does it), and explain the labels in a small table. HITL stands for human in the loop.
6. Heading "Related items": a table with the columns ID and Item.
7. Heading "To confirm": a checklist of open questions.
8. Heading "Sources": a table with the columns Source (with neutral link text), Date of record and What it supports.
