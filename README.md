# n8n Automation Workflows

Two production automation workflows built during my internship at SRTechOps, Chennai (Dec 2025 - Mar 2026).

---

## Workflow 1 — YouTube Auto-Publish Pipeline

Automatically detects new video recordings uploaded to OneDrive within the last 24 hours,
generates captions using OpenAI, and publishes them directly to YouTube without any manual intervention.

**Tools used:** n8n, OneDrive, OpenAI API, YouTube API

**Impact:** Eliminated manual upload and captioning process entirely — saving hours of effort every week.

**Demo:** [Watch workflow execution](https://youtu.be/GAX2c5syfAE)

---

## Workflow 2 — Cold Outreach Automation

Automated the entire cold outreach process for course enrollment follow-ups.

**Flow:**
1. User fills an interest form
2. New row inserted in Google Sheets acts as the trigger in n8n
3. Automated call is made to the user immediately
4. Based on call response — Google Sheet is updated as **Interested** or **Not Interested**
5. If interested — conversation summary is logged automatically in the sheet

**Tools used:** n8n, Google Sheets, VAPI

**Impact:** Eliminated manual follow-up calls — every new lead gets contacted
automatically without human intervention.

---

## What is n8n?

n8n is an open-source workflow automation tool — similar to Zapier but self-hostable
and more flexible. These workflows were built and deployed in a live production
environment during internship at SRTechOps.

---

## Screenshots

### Workflow 1 — YouTube Auto-Publish
<img width="1919" height="913" alt="N8N workflow" src="https://github.com/user-attachments/assets/ffaa1aab-5fcf-4b01-a8d9-c27b595ac81a" />
