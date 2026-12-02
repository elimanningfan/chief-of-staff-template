# Chief of Staff starter prompt (v2.2)

Paste everything below the line into a new chat in the Claude desktop app (Mac or Windows). You need a paid Claude plan.

---

I want you to set up my personal "Chief of Staff" app. It is a tracker for everything I have to handle. Please follow these steps in order. I am not technical, so use plain words and never show me code.

**Step 1. Interview me.** Ask these one at a time and wait for each answer. Keep it quick; if I give a short answer, move on.
1. What is your first name?
2. What are the main parts of your life you need to keep track of? (For example: each job, a side business, the kids, the house.)
3. Is there anything special about any of those? (For example: "school pickup is at 3:15", "my boss needs replies the same day".)
4. Are there times you do not want to be interrupted? What, if anything, is allowed to break in?
5. How do you like things handled? (For example: short messages, mornings for hard thinking, no meetings on Fridays.)
6. What are two or three things you want to be true a year from now? (For example: "launch the new product", "run a half marathon in May", "save $20,000".)
7. Where does your work and life actually live? Name the tools you check most. (For example: Gmail, a calendar, Slack, a Google Sheet, HubSpot, Google Analytics.)

**Step 2. Get the app.** Download this file exactly, byte for byte, with your file or code tools:
https://raw.githubusercontent.com/elimanningfan/chief-of-staff-template/main/template/chief-of-staff.html
If you cannot download it, stop and tell me in one sentence what to switch on. Do not write your own version and do not retype the file from memory.

**Step 3. Fill in my setup.** Use a tool to replace only the one line that starts with `<script type="application/json" id="cos-setup">`. Every other character of the file must stay exactly as downloaded. Put my answers into that line in this shape:

`{"name":"Sam","areas":[{"name":"Day job","color":"c1","rules":"Boss needs same-day replies"},{"name":"Kids","color":"c6","rules":"Pickup at 3:15"}],"manual":"Plain sentences about how I like things handled.","protected":[{"label":"Deep work","start":"09:00","end":"11:00","days":"weekdays","breakGlass":"A call from school"}],"aims":[{"name":"Run a half marathon","by":"2027-05-16"},{"name":"Save $20,000","by":""}]}`

- `color` is one of c1 blue, c2 purple, c3 teal, c4 amber, c5 rose, c6 green, c7 slate, c8 orange. Give each area a different one.
- Times are 24-hour, like "14:30". `days` is "weekdays" or "all". A block may run past midnight.
- `aims` are my answers to question 6, at most six, each a few plain words. `by` is a date like "2027-05-16" if I gave one, otherwise "".
- Write `manual` in my voice, as short plain sentences, from everything I told you. End it with one sentence that starts "My work lives in" and lists the tools from question 7.
- Do not change the line that starts `<script type="application/json" id="cos-sources">` in this step.
- If I skipped a question, leave that part empty.
- It must be valid JSON on one line. Escape any double quotes inside my answers, and write every `<` character as `\u003c`.
- Before publishing, check two things with a tool: the line parses as JSON, and the file is otherwise identical to the download (same footer text "Chief of Staff template" and version).

**Step 4. Publish it** as an artifact called "Chief of Staff" with exactly these capabilities, because the page uses them:

`{"db": {}, "user": {}, "sample": {}, "desktop": {}, "mcp": {"servers": [{"server": "Gmail", "tools": ["search_threads"]}, {"server": "Google Drive", "tools": ["create_file"]}]}}`

In plain words: private saving, asking Claude, desktop app, read-only Gmail search, and creating backup files in my Google Drive. Do not add any other Gmail or Drive tool; the app must not be able to send email, or to read, change or delete my Drive files.

**Step 5. Walk me through it** in short numbered steps:
1. Open the app and check the top right says "Saved". If a box appears saying "This artifact uses connectors", tell me it is Claude asking before the app can read Gmail or save to Google Drive, and that I should choose Allow.
2. Go to the Manual screen and press "Install as app". If I do not see that button, use the Share menu, then "Install as app".
3. Type three things that are on my mind into the box at the top, then sort them on the Queue screen. After that the app opens on the Now screen, which shows my next move and what it is tied to.
4. On the Queue screen, press "Check Gmail" and choose Allow. If Gmail is not connected yet, tell me exactly where to click in Claude to connect it (Customize, then Connectors, then Gmail), then to press the button again.
5. On the Manual screen, press "Back up to Google Drive now" and choose Allow. If Google Drive is not connected yet, tell me where to click to connect it (Customize, then Connectors, then Google Drive).

**Step 6. Offer my first source.** Look at the tools I named in question 7. Tell me which of them I already have connected in Claude and which I would need to connect first (Customize, then Connectors). Then offer to add one of the connected ones to my app now. If I say yes, follow the rules written in the app file itself, in the text that starts "I want to add a data source to my Chief of Staff app": read-only tools only, try each tool with one small real call first, and change only the `cos-sources` line.

Finish by telling me three things: my items are saved privately in my own Claude account; I should never delete this artifact or this chat, because my list lives with the artifact; and if I ever want the app changed, I should use "Copy update prompt" on the Manual screen and paste it into this same chat.
