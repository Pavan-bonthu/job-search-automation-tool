# job-search-automation-tool

# 🤖 AI Job Application Assistant (n8n + LinkedIn + Gemini + Sheets + Telegram)

This is a step-by-step guide to build an automated workflow that:

✅ Finds LinkedIn jobs daily at 5 PM
✅ Matches jobs to your resume using AI
✅ Generates custom cover letters
✅ Stores everything in Google Sheets
✅ Sends Telegram alerts for high-score jobs

---

# ✅ Prerequisites

Before starting, make sure you have:

* n8n running on localhost (Docker setup)
* Google Drive + Google Sheets account
* Telegram account
* Gemini API key
* Resume PDF uploaded to Google Drive

---

# PART 1 — Workflow Foundation

## Step 1: Create Workflow

1. Login to n8n
2. Click **Create New Workflow**
3. Name: **AI Job Application Assistant**
4. Click Save

---

## Step 2: Add Schedule Trigger

Node: **Schedule Trigger**

Settings:

* Mode: Interval
* Interval: Days
* Days Between Triggers: 1
* Trigger Hour: 17 (5 PM)

---

# PART 2 — Resume Extraction

## Step 3: Upload Resume to Google Drive

1. Open Google Drive
2. Upload your Resume PDF
3. Right click → Get link
4. Copy File ID from:

```
https://drive.google.com/file/d/FILE_ID/view
```

---

## Step 4: Setup Google Drive Credential

1. Go to **Credentials**
2. Add Credential → Google Drive OAuth2
3. Click Connect
4. Authorize account

---

## Step 5: Download Resume File

Node: **Google Drive → Download**

* File ID: Use expression
* Paste Drive Link

Execute → Resume should download

---

## Step 6: Extract Text from PDF

Node: **Extract from File**

* Operation: PDF
* Binary Property: data

Execute → Resume text appears

---

# PART 3 — Job Search Filters (Google Sheets)

## Step 7: Create Google Sheet

Spreadsheet with 2 sheets:

### Sheet 1: Filter

| Keyword  | Location | Experience Level              | Remote         | Job Type  | Easy Apply |
| -------- | -------- | ----------------------------- | -------------- | --------- | ---------- |
| React JS | Gurugram | Entry level, Mid-Senior level | Remote, Hybrid | Full-time | TRUE       |

### Sheet 2: Result

| Title | Company | Location | link | description | score | Cover Letter |

---

## Step 8: Setup Google Sheets Credential

1. Credentials → Add Google Sheets OAuth2
2. Connect account

---

## Step 9: Read Filter Row

Node: **Google Sheets → Get Many**

* Document: Your spreadsheet
* Sheet: Filter

Execute → Shows criteria

---

# PART 4 — Build LinkedIn Search URL

## Step 10: Code Node (Create Search URL)

Node: **Code**
Mode: Run Once for All Items

Build URL using Keyword, Location, Remote, etc.

Execute → Output: LinkedIn URL

---

# PART 5 — Fetch LinkedIn Jobs

## Step 11: Fetch Jobs HTML

Node: **HTTP Request**

* Method: GET
* URL: `={{ $json.url }}`

Execute → Returns LinkedIn HTML

---

## Step 12: Extract Job Links

Node: **HTML Extract**

Selector:

```
ul.jobs-search__results-list li div a[class*="base-card"]
```

Return:

* Attribute: href
* Return Array: Enabled

---

## Step 13: Split Links Into Items

Node: **Split Out**

Field: links

Now each job is processed individually

---

# PART 6 — Rate Limiting Loop

## Step 14: Loop Over Items

Node: **Loop Over Items**

* Batch Size: 1

---

## Step 15: Wait Node

Node: **Wait**

* Wait: 8 seconds

(Prevents LinkedIn + Gemini rate limit)

---

## Step 16: Fetch Job Page

Node: HTTP Request

* URL: `={{ $json.links }}`
* Retry on Fail: Enabled

---

# PART 7 — Parse Job Info

## Step 17: Extract Job Attributes

Node: HTML Extract

| Key         | Selector                      |
| ----------- | ----------------------------- |
| title       | div h1                        |
| company     | div span a                    |
| location    | div span[class*='bullet']     |
| description | div.description__text--rich   |
| jobid       | a[data-item-type='semaphore'] |

---

## Step 18: Clean Job Data

Node: Edit Fields (Set)

* Remove extra spaces
* Extract numeric job ID
* Create apply link

---

# PART 8 — AI Resume Matching

## Step 19: Create Gemini API Key

Google AI Studio → Create API Key

---

## Step 20: Add Gemini Credential

Credentials → Google PaLM API

Paste API Key

---

## Step 21: Add Gemini Chat Model Node

Model: gemini-pro (or gemini-1.5-flash)

---

## Step 22: AI Agent Prompt

AI Agent Node Prompt:

* Input: Job description + Resume text
* Output JSON:

```
{"score": 80, "coverLetter": "..."}
```

---

# PART 9 — Parse AI Output

## Step 23: Parse Response JSON

Node: Edit Fields

Remove markdown:

````
$json.output.replaceAll(/```(?:json)?/g, "")
````

---

# PART 10 — Store in Google Sheets

## Step 24: Append or Update Row

Node: Google Sheets

* Operation: Append or Update
* Sheet: Result
* Matching Column: link

Store:

* title
* company
* location
* description
* score
* coverLetter

---

# PART 11 — Notify Only High Scores

## Step 25: IF Node

Condition:

* score >= 50

True → Telegram Alert
False → Skip

---

# PART 12 — Telegram Notifications

## Step 26: Create Bot

Telegram → BotFather

* /newbot
* Copy token

Get Chat ID using:

```
https://api.telegram.org/bot<TOKEN>/getUpdates
```

---

## Step 27: Add Telegram Credential

Credentials → Telegram API

Paste bot token

---

## Step 28: Send Message

Node: Telegram → Send Text

Template:

* Job title
* Company
* Score
* Apply link

---

# PART 13 — Complete Loop

Connect:

* Telegram Node → Loop Over Items
* False branch → Loop Over Items
* Loop Output → Wait → Continue

---

# PART 14 — Test & Activate

## Step 31: Execute Workflow

Check:

* Jobs extracted
* AI scores generated
* Sheet updated
* Telegram alerts received

---

## Step 32: Activate Workflow

Toggle Active → Runs daily at 5 PM

---

# Troubleshooting

✅ Rate Limit Error → Increase Wait to 15 sec

✅ OAuth Error → Add redirect URI:

```
http://localhost:5678/rest/oauth2-credential/callback
```

✅ No jobs → Verify LinkedIn URL in browser

---

# 🎉 Final Result

You now have a fully automated AI Job Assistant that:

* Searches LinkedIn daily
* Matches jobs to resume
* Writes cover letters
* Tracks everything in Sheets
* Alerts you instantly on Telegram

---

If you want next:

✅ Gmail auto-apply
✅ Weekly job summary
✅ Multi-keyword search

Just ask.
