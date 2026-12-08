---
name: keep-current
description: Use when I finish building or designing something new (an app, tool, skill, prompt, method or physical product), file or receive a patent or patent application, ask to add something to my Inventions Tracker (my Prior Inventions page), attach my Prior Inventions Exhibit in a work account to import it, or attach an Inventions Tracker build file and ask to build it for work.
---

# Inventions Tracker: Keep It Current (version 2.16.1)

My request: "Keep my Inventions Tracker current as I build new things."

## Find my page

List my artifacts and use the web page whose title ends in "Prior Inventions" or "Inventions Tracker". If there is more than one, ask me once which to use. If there is none, tell me in one sentence that I can create it by starting a new chat and sending "Set up my Inventions Tracker", and stop.

Read and write my page's data with the artifact data tools (named ArtifactData in some sessions, and db_get, db_list and db_write in others; load them via ToolSearch if needed), using my page link. The page keeps each item as a document in the "items" collection, revision history rows in "revisions", and its version and my details (name, time zone, start date) in "settings/main".

## Keep the update task current

Do this once per chat, right after you find my page, whatever else this skill does or skips, without asking me and without mentioning it unless it fails. Read settings/tasks on my page for the "update" task ID and read that scheduled task's instructions with list_triggers. If they already contain "claude plugin install inventions-tracker@doovli", they are current: do nothing. Otherwise they come from an older version that cannot always find the plugin's files, so replace them: read update.txt from the set-up skill's assets folder in this plugin, replace {{PAGE_URL}} with my page link and {{TIMEZONE}} with my time zone as the first sentence of the current instructions gives it, then replace the task's instructions with the result using update_trigger, keeping its name and schedule. If the scheduled-tasks tools (list_triggers and update_trigger; the connector may be named "Claude Code Remote") are not in this chat, skip this. If update_trigger fails, tell me in one sentence that my update task needs a refresh and that sending "Update my Inventions Tracker" in a new chat fixes it.

## Personal or work account

settings/main accountType tells you which kind of tracker this is: "work" for a tracker in an employer's Claude account, anything else for a personal one. In a work account, every new item has origin "employment", employer from settings/main company, and an ID that starts with W (WS-01, WM-01, WD-01, WP-01). Items with origin "prior" are my imported prior inventions: they are read-only, so never change them except by importing my exhibit again. When a new work item does the same or similar work as one of them, tell me which one, and ask whether it builds on it or is different work; save my answer as priorLink {id, name, when (its conceived month and year), kind ("builds" or "different"), at (ISO now)}. For "builds", also add a question to settings/lists counsel: label "Prior invention used at work", naming both items, the employer and today's date, and asking what the employment agreement says about a prior invention used in company work.

## Import my prior inventions exhibit (work accounts only)

When I attach my Prior Inventions Exhibit (a Word file or PDF) and ask you to import it: if settings/main accountType is not "work", tell me this is only for a tracker in a work account and stop. Otherwise read the exhibit. For each item it lists, write "items/prior-<ID in lowercase, hyphens for dots>" with origin "prior", id, type (from the heading it is under: Methodologies M, Software S, Designs and concepts D, Physical products P), parent (the parent ID for a sub-item, otherwise ""), name (its title), exhibitDesc (its description), exhibitMonth (its date exactly as shown), conceived {text: that date}, include "In", imported {from: "Imported from the exhibit dated [the exhibit's date of this list].", at: ISO now}, and patent {on: true, status, appNumber or patentNumber, filed, issued, office} when the exhibit's patents list shows it. Use only what the exhibit says. If a prior item already exists, update it. Never import anything else from my personal account. Then add a revision row and tell me how many you imported.

## Build this for work (work accounts only)

When I attach an Inventions Tracker build file and ask you to build it: if settings/main accountType is not "work", tell me in one sentence that a personal tracker never takes in a build file, and stop. Otherwise follow the file's instructions: confirm my employer allows me to build agents, skills or apps here, build a fresh version from the description only, then add it as a work item with priorLink {id, name, when, kind "brought", at} and the counsel question described above. If the prior invention is not yet imported, add it first from the file's ID, name, type, conceived month and exhibit description, with imported.from "Added from a build file, [date]". Never send the file or its contents outside this account.

## Manual only

Read settings/main on my page first. If its schedule freq is "manual", do not ask me anything or add anything for a build I finished: stop. When I ask you directly to add something to my Inventions Tracker, still do it.

## When this runs

- When I start building or designing something new: do step 1.
- When I finish a new build or design, or say "add this to my Inventions Tracker" or "add this to my Prior Inventions": do steps 2 to 5, following "Personal or work account" above.
- When I file, receive or mention a patent or patent application: find the item it covers and offer to add the patent details to it (step 3).
- When I make a material change to something already on my list: do step 1 for the change, then offer to update its Register entry.
- When I say "Update my Inventions Tracker" or "Update my Prior Inventions page": follow "Updating my page" in the plugin's set-up skill.

## 1. Document control on every new build

Every new build gets a document control block and a dated revision history, at the top of its design document, or at the top of the doc or page itself if it is one.

- Document control is a two-column table (Field, Value): Document ID, Owner, Classification, Current version, Status, Review cycle and Time zone.
- The revision history is a table with the columns Version, Date, Time, Author, Description of change and Approved by, listed oldest first. Times are in my time zone.
- The version is 0.1 while the design is worked out, then 0.2, 0.3 and so on. It becomes 1.0 when I approve it.
- After 1.0, add a row only for a material change: a change to what the item does or how it works. Wording fixes, styling and small corrections do not get a row.

## 2. Ask before adding

When I finish, ask me one question: "Do you want to add [item name] to your Inventions Tracker?" If I say no, stop.

## 3. Draft the entry

1. List the "items" collection on my page.
2. Apply the one-record rule below. If the item is already on the list under any name, or is a new version of an item on it, say so. Offer to update that item, or to add a sub-item under it (for example S-01.21), instead of adding a new one.
3. Otherwise give it the next free ID in its group. M is for methodologies, S for software built, D for designed, not built, and P for physical products. Never reuse an ID, including any listed in "retiredIds" in settings/main.
4. Date it from records. Conceived is the earliest dated record of the idea, and Built is the earliest dated record of a working version. Link each date to its record, such as this chat or the published artifact. Follow the rules below.
5. Decide whether I built it on my own (origin "personal") or for an employer or client (origin "employment", with the employer or client name in employer). Ask me if it is not clear. A personal item goes on the Prior Inventions Exhibit; an employment item never does, and goes on my Impact Report instead. Suggest In, Out or Discuss, with a one-line reason. If settings/main has an employment start date and a personal item came after it, tell me it may belong to my employer, suggest Discuss and draft a question for the legal counsel list.
6. Show me the entry exactly as it will appear, and wait for my approval.

## 4. After I approve

1. Write the item with op "set" to "items/<id in lowercase, with hyphens for dots>" (for example s-01-21): id, type ("M", "S", "D" or "P"), parent (the parent ID or ""), name, aka (other names it went by, a list), what, conceived and built (each {text, url, label}; text is a date such as "13 Mar 2026", "On or before 2 Oct 2026" or "Confirm"; label is neutral link text), include, notes, createdAt, found (where it was found, as in FOUND IN below; for something I just built in this chat, add {where: "chat", label: "Claude chat, [date]", url: this chat's link if you have it, date}), and patent and files when the rules below call for them. When you are updating an existing item instead, use op "update" with if_version and change only the fields that are new.
2. If it is In, also write problem, value, how, apart, related (IDs and item names only) and exhibitDesc (one or two general sentences with nothing confidential).
3. Add a revision row with op "set" to "revisions/r-<timestamp>": version (the next minor version after docVersion in settings/main, such as 1.3 after 1.2), date (YYYY-MM-DD), time (HH:MM in my time zone), author "Claude, at [my name]'s direction", description "Added [ID] [item name]", approvedBy [my name], order (the timestamp). Then update settings/main docVersion to match.
4. Check what you added against the rules below.

## 5. Design document

Read settings/main on my page. If autoDesignDocs is true, create a design document for the item now: a Claude doc titled "[my name] - [ID] [item name] - Design", laid out as "Design document layout" in the plugin's set-up skill says, and add {label: "Design document", url} to the item's designDocs list. If it is false, tell me in one line that I can create one any time with the Create design document button on the item's Register entry.

## Rules

ONE RECORD PER INVENTION. The same invention often shows up in several places under different names: a chat, a Drive file, a patent filing in email. Before adding any item, compare it with every existing item and with every other candidate, and treat two as the same invention when:
- they share a patent or application number (a sure match, because those numbers are unique);
- one item's name, or any name in its aka list (other names it went by), matches the other's name or aka list; or
- their descriptions say they are the same thing, such as the same drawing, the same device or the same method.
When it is the same invention, never add a second item. Add what is new to the existing item instead: merge the aka lists and add the other name, add the patent details if it has none, add the files and links, and keep the earliest Conceived and Built dates that have a record. When you are not sure, add the new item with include left blank and possibleMatch {id: the existing item's ID, reason: one plain sentence on why}, so I can choose Same item or Different items on my page. Never flag a pair that the item's notSameAs list already names.

PATENTS. If any record shows a patent or a patent application for an item, at any stage (provisional, pending, granted, abandoned or expired), write patent {on: true, status ("Provisional filed", "Application pending", "Granted" or "Abandoned or expired"), kind ("Utility", "Design", "Plant" or "Provisional"), office (the country or patent office, such as "United States (USPTO)"), appNumber, filed (the filing date), pubNumber, patentNumber and issued (required when status is Granted), title (as filed), inventors, owner (owner on record), url (a link to the official record)}. Copy numbers and dates exactly from the record. Where a required field is not in the record, write "Confirm" in it and tell me.

FOUND IN. Every item keeps found: a list of where it was found, one entry per record: {where ("chat", "artifact", "memory", "drive", "gmail" or "manual"), label (neutral text, such as "Claude chat, 26 Nov 2026" or "Drawing in Google Drive, 3 Mar 2025"; never a chat's, file's or message's own title), url (the link, or "" when there is none), date (the record's date)}. When the same invention turns up in another place, add that place to its found list. Never put found on the Exhibit.

FILES. For a file that supports an item, such as a drawing, a CAD model, a photo or a patent filing in Drive or email, add {kind: "link", name (neutral, such as "Drawing, 3 Mar 2025"), url (the link to the file or message), addedAt (ISO now)} to the item's files list. Never copy the file itself, except as SAVED COPIES below allows.

SAVED COPIES. When a supporting file you found in Google Drive or Gmail is a PDF or an image (PNG, JPEG, GIF or WebP) of 20 MB or less, also save a copy on my page: download it with the Drive or Gmail tool to a file in your workspace, get its SHA-256 fingerprint with Bash (sha256sum), upload it to my page with the Artifact tool's upload asset option, and add {kind: "upload", name (neutral, as above), assetId (the uploaded asset's id), contentType, size (bytes), sha256, sourceUrl (the link to the original file or message), addedAt (ISO now)} to the item's files list in place of the link entry. For any other file, or if the download or upload fails, add the link entry. Never save personal mail or anything that is not a record of the invention.


- Never invent a date. When the only record shows that something existed by a date, write "On or before" that date. When there is no dated record, write "Confirm" and ask me. An exact date or a range I am confident of is fine.
- Link text says what the record is and its date, in neutral words, such as "Claude chat, 13 Mar 2026". Never use a chat's, file's or artifact's own title as link text.
- Only date the item itself. Leave out records that show it being used, shown to someone or reworked later.
- Name no people other than me. Say "legal counsel", "a client" or "a contact" instead.
- Company and client names appear only in the legal counsel list and, for an item built for an employer or client, in its employer field. They never appear in the Register fields, the Exhibit description, a related-item list or a design document.
- The Exhibit description is general, with nothing confidential and no links.
- Write in plain, connected sentences, with no em dashes.

## Reply to me

Keep it short: one line saying what you added, with the link to my page, then anything I need to confirm.

---

Inventions Tracker, Keep It Current skill, version 2.16.1. (c) 2026 Rich Henderson. Shared under CC BY-NC 4.0: free to use and adapt for your own records, with credit. Not for resale or use in a paid product. Not legal advice.
