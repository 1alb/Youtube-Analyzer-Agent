# YouTube Analyzer Agent

An AI-powered YouTube research and analysis automation workflow built using **n8n**, **Google Gemini AI**, and **YouTube Data API**.

This agent analyzes YouTube search results, identifies trends, finds content gaps, generates video ideas, creates SEO suggestions, and produces a complete YouTube research report automatically.

---

## 🚀 Project Overview

The YouTube Analyzer Agent helps creators and marketers:

* Search YouTube videos based on a topic
* Collect video information
* Analyze trending content
* Find content opportunities
* Generate viral video ideas
* Create SEO keywords
* Suggest thumbnail ideas
* Generate a complete research report in Google Docs

---

# 🛠️ Tools & Technologies Required

## 1. n8n Automation Platform

Used to create and connect the complete AI workflow.

Download / Install:

* n8n Cloud
* OR self-hosted n8n

Purpose:

* Workflow automation
* Connecting APIs
* Running AI agents
* Creating reports

---

## 2. YouTube Data API

Required to fetch YouTube video information.

Used for:

* Searching videos
* Getting video details
* Collecting metadata

API Endpoint:

```
https://www.googleapis.com/youtube/v3/search
```

and

```
https://www.googleapis.com/youtube/v3/videos
```

Required data:

* Video title
* Description
* Thumbnail
* Video ID
* Statistics

Setup:

1. Go to Google Cloud Console
2. Create a project
3. Enable YouTube Data API v3
4. Create API key
5. Add API key inside n8n HTTP Request node

---

## 3. Google Gemini AI

Used as the AI brain of the system.

Models used:

* Gemini 2.5 Flash
* Gemini 2.5 Pro

Used for:

* Trend analysis
* Content gap detection
* Video idea generation
* SEO analysis
* Thumbnail strategy
* Report generation

Required:

* Google AI Studio API Key

Add credentials in n8n:

```
Google Gemini (PaLM) API
```

---

## 4. Google Docs API

Used to automatically create the final YouTube research report.

Functions:

* Create document
* Update document
* Insert AI-generated report

Required:

Google OAuth credentials

---

# ⚙️ Workflow Creation Steps

## Step 1 — Create Chat Input Trigger

Node:

```
When chat message received
```

Purpose:

Accepts user query.

Example:

```
AI agents
```

Input is sent to YouTube search.

---

# Step 2 — Search YouTube Videos

Node:

```
HTTP Request
```

API:

```
YouTube Search API
```

Configuration:

Method:

```
GET
```

URL:

```
https://www.googleapis.com/youtube/v3/search
```

Parameters:

```
part = snippet

q = user query

type = video

maxResults = 5

key = YouTube API Key
```

Output:

Returns top YouTube videos.

---

# Step 3 — Split Video Results

Node:

```
Split Out
```

Purpose:

Separates each video result.

Example:

Before:

```
5 videos together
```

After:

```
Video 1

Video 2

Video 3

Video 4

Video 5
```

---

# Step 4 — Get Video Statistics

Node:

```
HTTP Request1
```

Uses:

YouTube Videos API

Collects:

* Views
* Likes
* Comments
* Video details

---

# Step 5 — Format Video Data

Node:

```
Edit Fields
```

Extracts:

* Title
* Description
* Video ID
* Thumbnail

---

# Step 6 — Aggregate Data

Node:

```
Aggregate
```

Combines all videos into one dataset.

---

# Step 7 — JavaScript Processing

Node:

```
Code in JavaScript
```

Purpose:

Formats video data into JSON.

Output example:

```json
{
 "videos":[
  {
   "title":"AI Agents Tutorial",
   "videoId":"xxxx",
   "description":"..."
  }
 ]
}
```

---

# Step 8 — Trend Analysis Agent

AI Agent:

```
Trend Analysis Agent
```

Task:

Find:

* Popular topics
* Repeated titles
* Market trends

Output:

```json
{
 "trends":[]
}
```

---

# Step 9 — Content Gap Analysis

AI Agent:

```
Content Gap Agent
```

Finds:

* Missing tutorials
* Unanswered questions
* Beginner gaps
* Advanced gaps
* Underserved audiences

Example:

```json
{
"title":"AI Agents for Beginners",
"gap_type":"Underserved Audience",
"importance_score":9
}
```

---

# Step 10 — Generate Video Ideas

AI Agent:

```
Video Idea Generator
```

Creates:

20 video ideas

Each idea contains:

* Title
* Hook
* Audience
* Virality score

Example:

```json
{
"title":"Build AI Agent Fast",
"hook":"AI can replace your workflow",
"audience":"Developers",
"virality_score":9
}
```

---

# Step 11 — SEO Research Agent

AI Agent:

```
SEO Agent
```

Generates:

* SEO keywords
* Search intent
* Long-tail keywords
* Related questions

---

# Step 12 — Thumbnail Generator Agent

AI Agent:

```
Thumbnail Generator Agent
```

Creates thumbnail strategy:

Example:

```json
{
"title":"AI Agent Tutorial",
"thumbnail":"AI IS CHANGING EVERYTHING",
"hook":"Most people don't know this"
}
```

---

# Step 13 — Final Report Generator

AI Agent:

```
Final Report Generator
```

Creates:

## YouTube Research Report

Includes:

* Executive Summary
* Top Channels
* Trends
* Content Gaps
* SEO Keywords
* Video Ideas
* Recommendations

---

# Step 14 — Save Report to Google Docs

Nodes:

```
Create a document

Update a document
```

The final report is automatically saved.

---

# Complete Workflow Architecture

```
User Query

↓

Chat Trigger

↓

YouTube Search API

↓

Video Data Collection

↓

Trend Analysis Agent

↓

Content Gap Agent

↓

Video Idea Generator

↓

SEO Agent

↓

Thumbnail Agent

↓

Final Report Generator

↓

Google Docs Report
```

---

# Features

✅ Automated YouTube research
✅ AI trend detection
✅ Content gap discovery
✅ Viral idea generation
✅ SEO optimization
✅ Thumbnail strategy
✅ Automatic report creation

---

# Future Improvements

Possible upgrades:

* Add competitor channel analysis
* Add YouTube comments sentiment analysis
* Add automatic script generation
* Add thumbnail image generation
* Add Google Sheets dashboard
* Add email delivery of reports

---

# Author

Created using:

* n8n
* YouTube Data API
* Google Gemini AI
* Google Docs API

---

#
