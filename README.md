# AI-Powered Email Productivity Agent

An intelligent email automation system built with [n8n](https://n8n.io/) workflows and OpenAI's GPT-5-nano that transforms your Gmail inbox into a smart, self-organizing workspace. This project automates calendar event creation, intelligent email labeling, and comprehensive email summarization to boost your productivity.

## 🚀 Features

### 1. **Inbox to Calendar Intelligence Automation**
Automatically detects and creates calendar events from emails containing meetings, training sessions, or interviews.

- **Smart Event Detection**: AI analyzes email subjects and content to identify potential calendar events
- **Automatic Event Extraction**: Extracts event details including date, time, location, attendees, and description
- **Confidence-Based Approval**: High-confidence events (≥80%) are created automatically; lower confidence events require your approval via email
- **Google Calendar Integration**: Seamlessly creates events in your Google Calendar with all relevant details

**Trigger Keywords**: Meeting, Training, Interview

### 2. **Inbox Intelligence Email Labelling**
Intelligently categorizes and labels your emails using AI to maintain an organized inbox.

- **AI-Powered Categorization**: Analyzes email content and subject to determine the most appropriate label
- **Smart Label Creation**: Creates new labels automatically when no suitable existing label is found
- **Hierarchical Organization**: Creates sublabels under existing parent labels or under "AI" label for better organization
- **Project-Focused Filtering**: Prioritizes project-related emails for labeling
- **Inbox Management**: Removes inbox label from low-priority emails (ads, promotions, social)

### 3. **Inbox Intelligence Summarizing Emails**
Generates comprehensive project status reports by summarizing multiple emails.

- **Batch Email Analysis**: Processes multiple emails under a specific label
- **Project Status Tracking**: Tracks task completion, progress, and setbacks
- **Intelligent Summarization**: Creates structured reports with:
  - Task status (completed, in-progress, not started, under review)
  - Major achievements and milestones
  - Issues and setbacks with dates
  - Key dates, times, and locations
  - Contact information for responsible parties
- **Automated Reporting**: Sends summary directly to your email

## 🛠️ Technology Stack

- **Automation Platform**: [n8n](https://n8n.io/)
- **AI Model**: OpenAI GPT-5-nano
- **Email Service**: Gmail API (OAuth2)
- **Calendar Service**: Google Calendar API
- **Language**: JavaScript (for custom code nodes)

## 📋 Prerequisites

Before setting up this project, ensure you have:

1. **n8n Instance**: Self-hosted or cloud n8n instance
2. **Gmail Account**: With OAuth2 credentials configured
3. **Google Calendar Account**: With OAuth2 credentials configured
4. **OpenAI API Key**: With access to GPT-5-nano model
5. **Gmail Labels**: Pre-configured labels for email organization (optional, AI can create them)

## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/mukhriz-bytes/AI-Powered-Email-Productivity-Agent.git
cd AI-Powered-Email-Productivity-Agent
```

### 2. Import Workflows to n8n

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Import each workflow file:
   - `n8n workflows/Workflow 1 Inbox to Calendar Intelligence Automation.json`
   - `n8n workflows/Workflow 2_ Inbox Intelligence Email Labelling.json`
   - `n8n workflows/Workflow 3_ Inbox Intelligence Summarizing Emails.json`

### 3. Configure Credentials

Set up the following credentials in n8n:

#### Gmail OAuth2
- **Name**: Gmail account
- **Client ID**: Your Google OAuth2 Client ID
- **Client Secret**: Your Google OAuth2 Client Secret

#### Google Calendar OAuth2
- **Name**: Cognizant Google Calendar account
- **Client ID**: Your Google OAuth2 Client ID
- **Client Secret**: Your Google OAuth2 Client Secret

#### OpenAI API
- **Name**: The demo for cognizant
- **API Key**: Your OpenAI API Key

### 4. Update Workflow Parameters

#### Workflow 1: Calendar Automation
- Update the recipient email in "Send message and wait for response" node
- Adjust confidence threshold (default: 80%) in "If confidence" node if needed
- Modify trigger keywords in "If subject contains" node (default: Meeting, Training, Interview)

#### Workflow 2: Email Labelling
- Adjust polling frequency in "Gmail Trigger" node (default: every 20 minutes)
- Update email category filter in "Get many messages" node if needed
- Modify the AI agent's system message for custom labeling rules

#### Workflow 3: Email Summarization
- Update the target email label in "Get many messages under a label" node
- Change the recipient email in the AI agent's system message
- Adjust polling frequency in "Gmail Trigger" node (default: every hour)
- Modify the number of emails to fetch (default: 30)

### 5. Activate Workflows

1. Review each workflow for any missing credentials
2. Test each workflow manually to ensure proper functionality
3. Activate all workflows to run automatically

## 📊 Workflow Diagrams

### Workflow 1: Calendar Automation Flow
```
Gmail Trigger → Filter by Keywords → AI Event Detection → Parse JSON
                                                    ↓
                            ┌───────────────────────┴───────────────────────┐
                            ↓                                               ↓
                    High Confidence (≥80%)                          Low Confidence (<80%)
                            ↓                                               ↓
                    Create Calendar Event                    Send Approval Email
                                                                    ↓
                                                            Wait for User Response
                                                                    ↓
                                                            If Approved → Create Event
```

### Workflow 2: Email Labelling Flow
```
Gmail Trigger → Fetch Emails → Filter by Subject → AI Agent Analysis
                                                        ↓
                                    ┌───────────────────────┴───────────────────────┐
                                    ↓                                               ↓
                            Accept Email (Project-related)              Discard Email
                                    ↓
                            Read Existing Labels
                                    ↓
                            Find/Create Appropriate Label
                                    ↓
                            Apply Label to Email
```

### Workflow 3: Email Summarization Flow
```
Gmail Trigger → Fetch Emails by Label → Aggregate IDs → AI Agent Analysis
                                                            ↓
                                                Read Individual Emails
                                                            ↓
                                            Generate Comprehensive Summary
                                                            ↓
                                                    Send Summary Email
```

## 🎯 Use Cases

1. **Executive Assistants**: Automatically manage meeting requests and calendar events
2. **Project Managers**: Track project updates across multiple email threads
3. **Team Leads**: Get daily/weekly summaries of project-related communications
4. **Busy Professionals**: Maintain an organized inbox without manual labeling
5. **Remote Workers**: Stay on top of meeting schedules and project progress

## 🔧 Customization

### Modifying AI Behavior

Each workflow uses OpenAI's GPT-5-nano with customizable system messages. You can adjust:

- **Event extraction criteria** in Workflow 1
- **Labeling rules and hierarchy** in Workflow 2
- **Summary format and focus areas** in Workflow 3

### Adjusting Automation Frequency

- **Workflow 1**: Real-time (triggers on every new email)
- **Workflow 2**: Every 20 minutes (configurable)
- **Workflow 3**: Every hour (configurable)

### Adding New Keywords

To add new calendar trigger keywords in Workflow 1:
1. Open the "If subject contains" node
2. Add new conditions with your desired keywords
3. Save the workflow

## 📝 Project Structure

```
AI-Powered-Email-Productivity-Agent/
├── README.md
├── .gitignore
└── n8n workflows/
    ├── Workflow 1 Inbox to Calendar Intelligence Automation.json
    ├── Workflow 2_ Inbox Intelligence Email Labelling.json
    └── Workflow 3_ Inbox Intelligence Summarizing Emails.json
```

## 🚨 Important Notes

- **API Costs**: This project uses OpenAI's API, which may incur costs based on usage
- **Rate Limits**: Be aware of Gmail API and Google Calendar API rate limits
- **Privacy**: Email content is processed by OpenAI; ensure compliance with your organization's data policies
- **Testing**: Always test workflows with sample data before activating for production use
- **Backup**: Regularly export your workflows from n8n for backup

## 🐛 Troubleshooting

### Common Issues

1. **Workflow not triggering**: Check Gmail trigger settings and OAuth2 credentials
2. **AI not extracting events**: Review the system message in the AI node and adjust the prompt
3. **Labels not being created**: Ensure Gmail API has permission to manage labels
4. **Calendar events not created**: Verify Google Calendar OAuth2 credentials and permissions

### Debug Mode

Enable debug mode in n8n to see detailed execution logs and identify issues.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Mukhriz**
- GitHub: [@mukhriz-bytes](https://github.com/mukhriz-bytes)
- Project Repository: [AI-Powered-Email-Productivity-Agent](https://github.com/mukhriz-bytes/AI-Powered-Email-Productivity-Agent)

## 🙏 Acknowledgments

- [n8n](https://n8n.io/) for the powerful automation platform
- [OpenAI](https://openai.com/) for the GPT-5-nano model
- Built as part of the Level Up Malaysia Development Program 2.0 Capstone Project

## 📞 Support

If you encounter any issues or have questions, please open an issue on the GitHub repository.

---

**⭐ Star this repository if you find it helpful!**