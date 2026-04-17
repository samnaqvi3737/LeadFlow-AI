# LeadFlow AI: Autonomous Outreach & Intelligence Engine

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Selenium](https://img.shields.io/badge/Scraping-Selenium-green)](https://www.selenium.dev/)
[![Mistral AI](https://img.shields.io/badge/LLM-Mistral-orange)](https://mistral.ai/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**LeadFlow AI** is a professional-grade lead generation and autonomous outreach suite. It transforms raw URLs into high-conversion, personalized CEO-level email campaigns by combining robust web scraping with a sophisticated multi-agent AI pipeline.

---

## 🛠️ The Multi-Agent Pipeline

The toolkit operates through five specialized stages to ensure data accuracy and outreach quality:

1.  **Intelligent Scraper:** Uses Selenium WebDriver to navigate target websites and extract raw contact data (emails, phone numbers, and LinkedIn profiles).
2.  **Mistral-Powered Parser:** Processes raw HTML through Mistral LLM to generate structured, validated JSON objects for every lead.
3.  **Research Agents:** Autonomously enriches lead profiles by gathering data on company size, industry trends, and specific pain points.
4.  **Pitch Advisors:** Analyzes gathered intelligence to formulate the optimal value proposition for the **Backlinker** product.
5.  **Executive Email Writers:** Synthesizes research and strategy to draft hyper-personalized emails from the desk of the Backlinker CEO.

---

## 💻 Tech Stack

*   **Automation:** Selenium WebDriver (GeckoDriver)
*   **Intelligence:** Mistral AI (LLM)
*   **Language:** Python 3.8+
*   **Data Handling:** Structured JSON & CSV processing

---

## 🚀 Getting Started

### Prerequisites

*   Python 3.8 or higher
*   Firefox Browser (for GeckoDriver)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/samnaqvi3737/LeadFlow-AI.git
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure WebDriver:**
    Download the [GeckoDriver](https://github.com/mozilla/geckodriver/releases) and move it to your system path.
    *   **Default Path:** `/usr/local/bin/geckodriver`

4.  **Prepare Input Data:**
    Create a file named `articles.csv` in the root directory. The file must include a `Website` column containing the target URLs.

---

## 📖 Usage

Execute the full pipeline with a single command:

```bash
python3 generate_leads_and_emails.py
```

All generated outreach will be saved in the `/email_leads_output` directory.

---

## 📊 Sample Outputs

### 1. Structured Lead Data (JSON)
The parser extracts unstructured web content into clean, actionable data:

```json
{
  "https://bulldogdigitalmedia.co.uk/": {
    "name": "Georgia O’Brien-Perry",
    "position": "Digital PR Manager",
    "linkedin": "https://www.linkedin.com/in/georgia-obrien-perry",
    "businessName": "Bulldog Digital Media"
  }
}
```

### 2. AI-Generated Executive Outreach
The final agent output is a contextualized, ready-to-send email:

> **Subject:** Grow Your Healthcare Business with Backlinker.ai
>
> Dear Jamie,
>
> My name is Bennett Heyn, and I'm the Co-Founder and CEO of Backlinker.ai. I came across your impressive work at **Carepatron** and wanted to reach out about how our SEO services could benefit your healthcare technology business...
>
> [Full Content Truncated]
>
> Best regards,
> **Bennett Heyn**
> Co-Founder & CEO, Backlinker.ai

---

## ⚖️ Ethics & Compliance

This tool is designed for professional B2B lead generation. Users are responsible for ensuring their scraping activities and outreach comply with local regulations, including **GDPR**, **CAN-SPAM Act**, and the target website's `robots.txt` policies.

---
**LeadFlow AI** | *Automating the bridge between data and relationships.*