# Pinterest Following Scraper

> Pinterest Following Scraper collects detailed profile data from the accounts a Pinterest user follows, turning scattered public information into structured, usable datasets. It helps marketers, researchers, and analysts understand networks, influence, and activity patterns with clarity and speed.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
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
  If you are looking for <strong>pinterest-following-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts rich profile-level information from Pinterest following lists. Instead of manually reviewing profiles one by one, it automates the process and delivers clean, structured data ready for analysis.
It’s built for analysts, growth teams, and developers who need reliable Pinterest following data at scale.

### Understanding Pinterest Following Networks

- Scans complete following lists for one or more Pinterest usernames
- Captures profile metadata, statistics, and recent activity
- Handles pagination and large following counts smoothly
- Outputs data in structured formats suitable for analytics workflows

## Features

| Feature | Description |
|----------|-------------|
| Following list traversal | Collects all accounts followed by a target Pinterest user. |
| Rich profile metadata | Extracts usernames, IDs, full names, and profile URLs. |
| Statistics capture | Gathers pin count, board count, and follower count. |
| Media extraction | Retrieves profile images and recent pin thumbnails. |
| Activity tracking | Records last pin save timestamps when available. |
| Scalable processing | Designed to handle large datasets efficiently. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| username | Pinterest handle of the followed account. |
| full_name | Display name associated with the profile. |
| id | Unique Pinterest user identifier. |
| profileUrl | Direct link to the user’s Pinterest profile. |
| pin_count | Total number of pins published by the user. |
| board_count | Number of boards created by the user. |
| follower_count | Total followers of the user. |
| image_large_url | Profile image in large resolution. |
| pin_thumbnail_urls | Thumbnails of the most recent pins. |
| last_pin_save_time | Timestamp of the latest saved pin. |
| is_private_profile | Indicates whether the profile is private. |
| is_verified_merchant | Shows merchant verification status. |

---

## Example Output

    [
      {
        "searchUsername": "candyw8119",
        "id": "922745548560406973",
        "username": "thaobui75",
        "full_name": "Thaobui",
        "pin_count": 47,
        "board_count": 7,
        "follower_count": 1,
        "is_private_profile": false,
        "image_large_url": "https://s.pinimg.com/images/user/default_140.png",
        "pin_thumbnail_urls": [
          "https://i.pinimg.com/75x75/e8/7e/09/e87e096f6058f305512565cd5e823d55.jpg"
        ],
        "last_pin_save_time": "Wed, 26 Feb 2025 21:30:01 +0000",
        "profileUrl": "https://www.pinterest.com/thaobui75"
      }
    ]

---

## Directory Structure Tree

    Pinterest Following Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── following_collector.py
    │   │   └── profile_parser.py
    │   ├── utils/
    │   │   ├── pagination.py
    │   │   └── rate_limiter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- **Marketing analysts** use it to map competitor followings, so they can identify partnership and targeting opportunities.
- **Influencer researchers** use it to study creator networks, so they can spot emerging influencers early.
- **Growth teams** use it to analyze audience overlap, so they can refine outreach strategies.
- **Data scientists** use it to build Pinterest behavior models, so they can uncover trends at scale.

---

## FAQs

**Can I scrape multiple Pinterest usernames at once?**
Yes, the input supports multiple usernames, allowing batch collection in a single run.

**Does it handle large following lists?**
It is designed to manage large datasets efficiently, automatically handling pagination and load control.

**What output formats are supported?**
The data is structured in JSON and can be easily converted to CSV, Excel, or other analytical formats.

**Is private profile data included?**
Only publicly available information is collected. Private profiles are flagged but not expanded beyond visible fields.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of several hundred profiles per minute, depending on network conditions.

**Reliability Metric:** Maintains a high success rate with consistent data retrieval across long runs.

**Efficiency Metric:** Optimized request handling keeps resource usage stable during large-scale jobs.

**Quality Metric:** Captures complete profile records with minimal missing fields in real-world usage.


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
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
