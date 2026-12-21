---
layout: default
---

# AI Job Search Automation

An AI-powered job search automation workflow designed to streamline job discovery, evaluate job opportunities and organize application-related information using AI and automation tools.

## Project Overview

This project demonstrates how multiple services can be integrated to automate different stages of the job search process. It combines AI-powered analysis, web search, email integration and spreadsheet management to reduce repetitive manual activities.

## Key Features

- **Automated Job Search:** Retrieves relevant job opportunities using search integrations.
- **AI-Powered Job Analysis:** Uses OpenAI and Groq to process and evaluate job-related information.
- **Search Integration:** Uses SerpAPI to retrieve job search results.
- **Email Integration:** Uses Gmail API for email-related automation.
- **Centralized Job Tracking:** Organizes job information using Google Sheets.
- **Workflow Automation:** Connects different services through an automated workflow.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| OpenAI | AI-powered content processing |
| Groq | AI inference and processing |
| SerpAPI | Search integration |
| Gmail API | Email integration |
| Google Sheets API | Job information management |

# AI-Job-Search-Automation-User-Guide
This user guide describes how we can search a job automatically using AI
## Overview
This tool automates job searching by parsing your resume, scoring it against job requirements, scraping matching roles from LinkedIn and Naukri, and delivering a filtered list straight to your inbox — so you don't have to manually browse job boards.

## What it does for you
- Scores your resume for ATS (Applicant Tracking System) compatibility
- Searches LinkedIn and Naukri for roles matching your target title and location
- Removes duplicate and expired listings
- Sends a clean digest of qualifying jobs to your email

## Before you start 
   You will need :
- Your resume as a **PDF file**
- A target **job title** (e.g., "AI Technical Writer")
- A preferred **location**
- A valid **email address** to receive results

## Step-by-Step Guide

### 1. Open the Job Search Tool
Go to the tool's web page.

### 2. Upload Your Resume
- Click the upload button to upload Resume 
- Only PDF format is supported.

### 3. Enter Your Job Search Details

Fill in

| Field     | Description                    |
|-----------|--------------------------------|
| Job Title | The role you're targeting      |
| Location  | City or region for job search  |
| Email     | Where your results will be sent |

### 4. Submit
Click **Submit**. Your resume is sent securely to the backend for processing.

### 5. What Happens Next (Behind the Scenes)

You don't need to do anything here — but for transparency:

 1. Your resume is parsed and scored for ATS compatibility.
 2. If your resume qualifies, the system searches LinkedIn and Naukri in parallel for matching jobs.
 3. Results are filtered to remove duplicates and expired listings.
 4. Rejected or expired listings are logged separately.
 
### 6. Check Your Email
 
 Within a few minutes, you'll receive an email digest containing:
 - Job title, Posted,Source for each match
 - A direct link to apply

### Frequently Asked Questions
 
### Q: Why didn't I receive any results?
  Your resume may not have met the minimum ATS score threshold, or no matching jobs were found for your title/location combination. 
  Try broadening your location or adjusting your target title.

### Q: Can I upload a Word document instead of a PDF?
  No — only PDF is currently supported.

### Q: Is my resume data stored?
  No — Its not stored.

## Troubleshooting

|      Issue            |                  Likely Cause                                  |                    What to Do                                                     |
|-----------------------|:--------------------------------------------------------------:|----------------------------------------------------------------------------------:|
|Upload fails           |   File isn't a PDF, or exceeds size limit                      |           Convert to PDF and retry                                                |
|No email received      |   Check spam folder; verify email was typed correctly          |           Resubmit the form                                                       |
|Results look outdated  |   Job listing expired between scrape and delivery              |           Use the "Apply" link promptly; expired links are filtered where possible|


## Project Objective

The objective of this project is to demonstrate the practical application of AI and workflow automation in simplifying repetitive job search activities through integrated services and structured information management.

**Documentation Portfolio Project**  
Created by Vrushali Sharma  
AI Technical Writer | AI & API Documentation
