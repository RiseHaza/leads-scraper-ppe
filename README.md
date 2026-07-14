[Leads Scraper Ppe](https://apify.com/peakydev/leads-scraper-ppe?fpr=data)

# 🔍 Leads Scraper (Emails guaranteed)

Extract up to 30K leads per run with high volume email scraping similar to Apollo from over 700M verified leads updated daily.

🔥 The Actor is designed to automatically track your progress across all runs and **start from your last scraped page**, ensuring clean, non-redundant data every time.

---

**⚡ What’s New?**

- Work emails (85% - 90% coverage for all country leads)
- **Emails now have a huge boost in validation. Higher accuracy**
- Personal emails (40% coverage)
- Phone number coverage (20% currently)

---

## HOW TO USE THE ACTOR

> **🎬 Watch Tutorial**: **[How to Use Leads Scraper Actor (1:50)](https://www.youtube.com/watch?v=fvBtBQHq6Uk)**

1️⃣  Visit the **link to check** how many leads your filters will return 👉 [https://peaky-leads-scraper-app.netlify.app/](https://peaky-leads-scraper-app.netlify.app/)

2️⃣  **Tweak your filters ✨** to find your target audience (data is similar to Apollo).

3️⃣  **Use the same filters ☑️** - Once you're okay with the results, generate a JSON file of that exact filter, paste it in the Actor JSON input and start run.

---

> **🤝 Support:** [peakydev00@gmail.com](mailto:peakydev00@gmail.com)

---

### 👇 Try Out Our Rental Option for $25/Month!

> **[Leads Scraper - ✅ Up to 30k with EMAILS ✅](https://apify.com/peakydev/leads-scraper)**

## 📈 Performance

- Up to `30k` leads per run including **email**.
- Robust **Filters** to narrow your search
- Up to 90% **Email enrichment**
- **LinkedUrl** for both the individual and their organization
- 🔥 Actor tracks your progress across all runs and **starts from last scraped page**, skipping leads already fetched.
- 🔍 Market Analysis Ready: Ideal for building databases that support lead generation, competitive analysis, and market research efforts.

### Sample Input

- If you need assistance using it via API please contact support

```
{
  "firstName": "John",
  "lastName": "Doe",
  "personTitle": [
    "CEO",
    "Founder"
  ],
  "seniority": [
    "Founder",
    "Chairman",
    "President",
    "CEO"
  ],
  "functional": [
    "Admin",
    "Analytics",
    "Applications"
  ],
  "companyEmployeeSize": [
    "0 - 1",
    "2 - 10",
    "11 - 50",
    "5001 - 10000",
    "10000+"
  ],
  "personCountry": [
    "United States"
  ],
  "personState": [
    "California"
  ],
  "contactEmailStatus": "verified",
  "companyCountry": [
    "United States"
  ],
  "companyState": [
    "California"
  ],
  "companyDomain": [
    "apify.com",
    "github.com"
  ],
  "industry": [
    "Public Safety",
    "Hospitality"
  ],
  "industryKeywords": [
    "AI"
  ],
  "revenue": [
    "< 1M",
    "1M-10M",
    "11M-100M",
    "101M-500M",
    "501M-1B",
    "1B+"
  ],
  "businessModel": [
    "Product",
    "Services",
    "Solutions"
  ],
  "totalResults": 30000,
  "includeEmails": true
}
```

## 📦 Sample Output

Each scraped lead is saved in a well structured format in the Apify dataset.

## 📌 Best Practices

- **Start with Fewer Filters**: Begin with 2–3 essential filters and add more gradually.
- **Broaden the Location:** Try searching by country instead of state if you’re not getting matches.
- **Remove strict filters**: Avoid strict filters like Company Domain or Departments if you're getting no results.
- **Check for Typos**: Ensure spelling is correct as small typos can yield zero results.
- **Save high performing Searches**: When a search gives good results, save it for future use or reference
- If the scraper fails before scraping all leads, check the Logs for detailed report or open an issue.

---

## 👀 Progress Tracking

By default, the actor automatically keeps track of your progress **for each Filter you provide**. So, if you give it exact same Filter again or resurrect run, it **doesn’t start all over from first page**, instead, it picks up right where you left off and continues scraping from the last page it reached.

This behavior remains consistent, even if you're running the actor multiple times.
The progress tracking is stored for 30 days, after which it resets automatically.

- Aborting a run could disrupt the accuracy of your progress tracking.

## Run Policy:

> - **Minimum Charge**: Each run requires a minimum of `100` leads. If fewer than 100 are found, you’ll still be charged for 100. To avoid this, make sure you use filters that are not too narrow.
> - **Paid Apify User**: As low as $1 for every 1k leads the Actor finds. Check Pricing to learn more.
> - **Free Apify User Limit**: Free users can extract only `100` leads. The rate is `$2/1k` leads. Upgrade to paid Apify plan to enjoy premium features.
> - **Timeout**: It takes `5` mins to pull 1k leads. Configure your run limit accordingly

## ⚠️ Disclaimer

- While the actor does its best to retrieve email addresses for each lead, some leads may not include an email due to data availability.
- Use responsibly and in compliance with all applicable laws, regulations, and governing policies. We assume no liability for misuse/abuse

## 🤝 Support

Need help? Contact us directly at [peakydev00@gmail.com](mailto:peakydev00@gmail.com) or open an issue on the "Issues" tab.

> We Available to create custom scrapers tailored to your needs. Contact us today

---

*Made with ❤️ by Peaky Dev (Anonymous minds in the shadows of code)*