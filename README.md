# n8n Google Sheets Email Confirmation Automation

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white](https://img.shields.io/badge/n8n-Automation-EA4B71?style=for-the-badge\&logo=n8n\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white](https://img.shields.io/badge/Google_Sheets-34A853?style=for-the-badge\&logo=googlesheets\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge\&logo=gmail\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge\&logo=telegram\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-blue?style=for-the-badge](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)" />
\</p>

## Overview

An automated email confirmation system built with n8n, Google Sheets, Gmail, and Telegram.

The workflow retrieves customer records, checks their confirmation status, and processes them through conditional logic.

## Workflow Architecture

\<p align="center">   \<img src="docs/images/workflow-architecture.png" alt="Workflow Architecture" width="100%" /> \</p>

## Key Features

- Retrieve customer data from Google Sheets.
- Check email confirmation status.
- Send confirmation emails using Gmail.
- Send Telegram notifications through the alternate branch.
- Update spreadsheet records.
- Automate repetitive confirmation tasks.

## Workflow Logic

| Node           | Function                  |
| -------------- | ------------------------- |
| Manual Trigger | Start workflow            |
| Google Sheets  | Retrieve customer records |
| IF             | Check confirmation status |
| Update Row     | Update spreadsheet        |
| Gmail          | Send confirmation email   |
| Telegram       | Send notification         |

## Technology Stack

\<p align="center">
&#x20; \<img src="[https://skillicons.dev/icons?i=n8n,google,gmail,telegram](https://skillicons.dev/icons?i=n8n,google,gmail,telegram)" />
\</p>

- **Automation:** n8n
- **Data Storage:** Google Sheets
- **Email Service:** Gmail
- **Notifications:** Telegram
- **Configuration:** JSON

## Installation

1. Download `workflow.json`.
2. Open your n8n instance.
3. Select **Import from File**.
4. Import the workflow.
5. Configure Google Sheets, Gmail, and Telegram credentials.
6. Select your spreadsheet and execute the workflow.

## Project Structure

```text
n8n-Google-Sheets-Email-Confirmation-Automation/
│
├── workflow.json
├── README.md
│
└── docs/
    └── images/
        └── workflow-architecture.png
```

## Security

- Never expose API keys or access tokens.
- Use n8n credentials for authentication.
- Avoid storing real passwords in Google Sheets.
- Review workflow credentials before publishing.

## Future Improvements

- Automatic workflow triggers.
- Error handling and retry logic.
- Update confirmation status after successful email delivery.
- Dynamic personalized email templates.
- Execution monitoring.

## License

MIT License.

## Author

**Abderrahmane Staili**

AI Automation & AI Agent Developer

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Built%20with-n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white](https://img.shields.io/badge/Built%20with-n8n-EA4B71?style=flat-square\&logo=n8n\&logoColor=white)" />
\</p>
