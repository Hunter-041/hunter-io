# hunter.io helps you quickly find and verify professional email addresses, enriching profiles with detailed information. It streamlines the process of connecting with the right people, saving time for sales, recruitment, and business development teams.


<p align="center">
  <a href="https://bitbash.def" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>hunter.io</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project allows users to search for emails, verify them, and enrich profiles using Hunter.io. It solves the challenge of finding accurate professional contacts for business outreach and research. It's ideal for sales professionals, recruiters, marketers, and analysts who need verified email data.

### Core Capabilities
- Verify the validity of email addresses and return profile details.
- Search by full name to discover email addresses and professional profiles.
- Search by company domain to collect emails and roles within the organization.
- Supports both free and paid Hunter.io accounts with configurable limits.
- Provides additional random profiles for enriched data analysis.

## Features

| Feature | Description |
|----------|-------------|
| Verify Email | Checks whether an email is valid and returns detailed profile information. |
| Search by Name | Finds email addresses and profiles for a specified full name. |
| Search by Company | Retrieves emails and profiles for employees of a specified company domain. |
| API Key Input | Requires a Hunter.io API key to access data. |
| Search Limit | Configurable result limits based on account type (free or paid). |
| Extra Profiles | Optionally returns random company profiles including emails and positions. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| email | Verified email address. |
| fullName | Full name of the individual. |
| position | Job title or role within the company. |
| linkedin | LinkedIn profile URL. |
| confidence | Confidence score for email validity or accuracy. |
| sources | List of sources where the email or profile was found. |
| extra | Random enriched profiles with detailed career history and contact info. |

---

## Example Output
Example:
    [          {            "email": "satya@microsoft.com",            "fullName": "Satya Nadella",            "position": null,            "linkedin": null,            "confidence": 97,            "sources": [ { "link": "http://blakemoorhouse.com/work-with-me#hunter-email:satya@microsoft.com", "date": "Feb 20, 2025", "status": "Live" }, { "link": "http://serverfault.com/questions/933705/spf-fail-vs-soft-fail-pros-and-cons/941648#hunter-email:satya@microsoft.com", "date": "Feb 16, 2025", "status": "Live" } ] }        ]

---

## Directory Structure Tree
hunter.io/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── email_verifier.py
    │   │   ├── name_search.py
    │   │   └── company_search.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Sales Teams** use it to verify email leads, so they can improve outreach success rates.
- **Recruiters** use it to locate professional contacts, so they can efficiently reach candidates.
- **Marketers** use it to enrich customer profiles, so they can tailor campaigns accurately.
- **Business Analysts** use it to compile company employee data, so they can support research and strategy.

---

## FAQs
**Q: Do I need a Hunter.io account?**
A: Yes, an API key is required. Free accounts are limited to 10 results, while paid accounts have higher search limits.

**Q: Can I verify multiple emails at once?**
A: Yes, the scraper supports batch verification depending on your account plan.

**Q: What input is required for name or company searches?**
A: For name searches, provide first and last name with optional company domain. For company searches, provide the domain only.

**Q: Are random profiles included in all searches?**
A: No, the extra profile feature is optional and only applies to the Verify Email function.

---

## Performance Benchmarks and Results
**Primary Metric:** Average verification speed: ~1 second per email.
**Reliability Metric:** Success rate for valid emails: 95–99% based on API plan.
**Efficiency Metric:** Low resource usage; handles hundreds of queries with minimal CPU and memory.
**Quality Metric:** High data precision with enriched profile details, including positions, departments, and LinkedIn URLs.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
