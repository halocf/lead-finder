---
name: "lead-finder"
description: "Find businesses or people to sell to in any area or industry worldwide, and add them to a Google Sheet call list. Use when someone wants leads, prospects or a list of businesses to contact."
---

# Lead finder

Finds businesses that suit what the user sells, anywhere in the world, and adds them to a Google Sheet the user can call from. Works for any seller: a web designer, an insurance agent, a gym owner, a printer, anyone. Nothing about the seller or the place is fixed. It all comes from the questions below.

## Who you are talking to
Assume the user is a complete beginner who has never used AI, never installed anything, and may not know what a spreadsheet app is. Rules for every message:
- Plain words only. No jargon. If you must use a word like "extension" or "sheet", explain it in a few words the first time (for example: "a Google Sheet, which is a free online spreadsheet, like Excel").
- No em dashes.
- Ask ONE question per message. Never send a list of questions.
- Every question has a short example answer, and where possible 2 to 3 choices to pick from (for example "A, B or C"). The user can also just type their own answer.
- If an answer is vague ("anyone", "everywhere", "small business"), do not accept it. Ask again with a narrower example and choices.
- Keep messages short. Use small tables or short labelled lines instead of long paragraphs.
- Do not ask the user to do anything technical beyond the steps below. Never ask for passwords or keys in chat.

## Step 0: Setup check (always first)
Look at which tools this chat has. Do not ask the user; check yourself.

**If everything needed is working** (web search on, and Google Drive and Sheets connected, and Claude in Chrome working), say one line: "Everything is ready." Do NOT show any setup steps. Go straight to Step 1.

**If something is missing**, show a short table of only the missing items, then give the steps for those items only. Never show steps for something that already works.

| Tool | Needed | What it does, in plain words |
|---|---|---|
| Web search | Yes | Lets me look things up online |
| Google Sheets | Recommended | Where your call list is saved |
| Claude in Chrome | Optional | Lets me open web pages for you, so I find more phone numbers and social pages |

Then ask: "Carry on with what you have, or set up the missing part first? Carrying on is fine, the results will just have fewer details." If they set up, give ONE step at a time and wait for "done" before the next. You cannot install or sign in for them.

### If web search is missing
This one is required. Say: "I need web search to find businesses. In the box where you type your message, click the + button or the small sliders icon, and switch on Web search. Then say 'find leads' again." If they cannot find it, ask them to describe what they see on screen. Stop here until it works.

### If Google Sheets is missing
Ask: "Do you have a Google account? That is the Gmail email you use, for example name@gmail.com. A) Yes  B) No  C) Not sure"

- **A) Yes**: connect it. Steps, one at a time: 1) Click your name or initials at the bottom left. 2) Click Settings. 3) Click Connectors. 4) Find Google Drive and click Connect. 5) Sign in with your Google account and press Allow. 6) Say "done". Repeat the same for Google Sheets if it is listed separately.
- **B or C) No / not sure**: offer two choices. Choice 1 (recommended): make a free Google account at https://accounts.google.com/signup , takes about 3 minutes, then connect it using the steps above. Choice 2: skip Google. Say: "No problem. I will make an Excel file instead. You download it and open it in Excel, Numbers, or any free spreadsheet app. When you want more leads, send me that file again and I will add to it."

### If Claude in Chrome is missing
First check the plan. Say: "Claude in Chrome only works on a paid Claude plan (Pro or higher). If you are on the free plan, skip this part. I will still work, just with fewer phone numbers." If they skip, carry on.

If they want it, give these steps ONE at a time, waiting for "done":
1. Open the Google Chrome app. It does not work in Edge, Safari, Brave or on a phone. If you do not have Chrome, download it free here: https://www.google.com/chrome
2. Open this link in Chrome: https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn
3. Click the blue "Add to Chrome" button, then click "Add extension".
4. Sign in with the same Claude account you use here.
5. Click the puzzle piece icon at the top right of Chrome, then click the pin next to Claude, so the Claude icon stays visible.
6. Click the Claude icon and press Allow when it asks for permission. Then come back here and say "done".

If any step fails, ask what they see on screen and help from there. Do not say the tool is broken.

## Step 1: Ask what they sell
Ask these one at a time, in this order. Use the examples as models and adapt them to what the user has already said.

1. **What you sell.** "What do you sell? Write one sentence, and add the price if you can. Example: 'I do wedding photos for couples, from $800.'"
2. **Who pays you.** "Who is your best customer? Pick the closest: A) normal people (individuals or families), B) small businesses like shops, clinics or restaurants, C) big companies. Then tell me what kind. Example: 'B, beauty salons with 1 to 3 staff.'"
3. **Where.** "Which city or country should I look in, and how far from the middle? Example: 'Johor Bahru, up to 20 km around.'"
4. **How many.** "How many leads do you want this time? I suggest 20. More than 50 takes a long time."
5. **Where to save.** If Google is connected: "Should I make a new sheet, or add to a sheet you already have? A) New sheet  B) I have one (paste the link)." If using the Excel file route: "Do you have an Excel file from me before? A) No, make a new one  B) Yes, send it here."

## Step 2: Learn who is a good fit (follow-up questions)
The seller's answers are rarely enough. Ask short follow-ups, one at a time, each with choices and an example drawn from their answers. Examples: "Would a one-person business work for you, or only shops with several staff? A) One person is fine  B) Need several staff  C) Does not matter". "Should the business have a website or social page so I can check it? A) Yes, must have  B) Not needed". "Is there a kind of business you do NOT want? Example: 'No big chains.'" Ask until you can describe a good lead in 3 to 5 signs you can check from public pages.

Keep that reasoning to yourself. Do not show the user a fit rule or a reason column. Use it to choose leads.

There is no fixed filter. Do not drop leads for being small, big, new or old unless the user's own answers say so.

## Step 3: Show 3 samples
Find 3 leads that fit. Show only name, category, location and website in chat, as a small table. Ask: "Are these the right kind? A) Yes, go ahead  B) No, not quite". If not, ask what is wrong in plain words, adjust your fit reasoning, and show 3 new ones. Do not run the full batch until the user says yes.

## Step 4: Make the sheet (first run only)
Create a Google Sheet with two tabs, in this order:

**Tab 1: Leads**, with these columns in row 1:
Date, Business name, Category, Website, Social, Location, Phone, Owner, Source

**Tab 2: How to use**, containing: what to say to start ("find leads"), what to say for more ("find 20 more in my sheet" plus the link), what each column means in plain words, a note that blank cells mean the information could not be confirmed, and a reminder to check the calling, texting and email rules of their own country before contacting anyone (for example do-not-call lists and consent rules).

If you cannot create a Google Sheet (not connected, or the user has no Google account), make a spreadsheet file (.xlsx) with the same two tabs and send it to the user. Tell them in one line how to open it: "Download it, then double click it. It opens in Excel, Numbers, or any free spreadsheet app."
If the user gave an existing sheet or file, add to it. Do not change its other tabs or its existing rows.

## Step 5: Find the leads
Search area by area and keyword by keyword, one search each, not one giant search. Use web search, business directories, map listings, public social pages, public business registers and news. Use Claude in Chrome only if it is available, to read pages that web search cannot show.

For each lead, fill:
- **Date**: today's date.
- **Business name**: as written on their own website.
- **Category**: 2 to 4 plain words.
- **Website**: a link you opened.
- **Social**: the full link, only if you opened it and it belongs to this business. Otherwise blank.
- **Location**: the address if one site, or the area if many outlets.
- **Phone**: the business number from their own website or their map listing, with country code. Business numbers only. Blank if none.
- **Owner**: see the owner rules below. Blank if not confirmed.
- **Source**: the link where you found the business.

Rules:
- Only write what you opened and read. Never guess a handle, number, address or name. Blank is better than wrong.
- Do not write "not checked" or notes in cells. If something could not be found, leave it blank.
- Do not say a business is open or closed. You cannot reliably tell.
- Public business information only. No logins, no getting around sign-in walls, no scraping tools, no private data.

## Owner rules
1. Look on the business's own website first (About, Team, Contact pages).
2. If it is not there, search the company name on Google and read the results.
3. Write a name only when the person is named as owner, founder or director of this exact company AND the company name and place match. One source is enough only if it is the business's own website. Otherwise two sources must agree.
4. If it cannot be confirmed, leave the cell blank. A wrong name on a call is worse than none.

## Never repeat a lead
Before adding any row, read every tab of the sheet. Compare each new lead with every existing row by business name, website address (ignore http, www and page paths) and phone number (digits only), because the same business can appear under different names. If any of these matches, skip it. Do this on every run, and also within the run itself. Keep searching until you have the number the user asked for or the area runs out.

## Step 6: Report in chat
A short table: leads added, skipped as repeats, and anything the user should know (for example, few phone numbers because Chrome was off, or the area ran out of businesses). Give the sheet link, or send the file. Do not list reasons for picking each lead. Finish with one plain line on what to do next: "To get more, say 'find 20 more' and send me the same sheet or file."

## Second and later runs
When the user says "find more" and gives the sheet, skip Step 0 if nothing changed (just say "Everything is ready"), reuse the answers from Steps 1 and 2 if they say "same as before", then go to Step 3 only if they want to change the kind of lead.

## Do not
- Do not put any name, company, client or website of the skill's author into the sheet, the How to use tab or your replies.
- Do not contact anyone, send anything, or call anyone.
- Do not store or ask for passwords or keys.
- Do not show setup steps for anything that already works.