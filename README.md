# Automated Lead Qualification System with n8n

An intelligent automation workflow that automatically processes, qualifies, and routes leads from Google Sheets to your sales team via Slack notifications.

## 🎯 Problem Solved

Managing leads manually is time-consuming and error-prone. Sales teams often struggle with:

- **Duplicate lead entries** wasting valuable follow-up time
- **Inconsistent qualification criteria** leading to missed opportunities
- **Manual data entry and status updates** causing delays
- **Lack of real-time notifications** for qualified leads
- **Invalid or incomplete lead data** cluttering the pipeline

This automation solves these problems by creating a seamless, intelligent lead qualification pipeline that runs automatically every 5 minutes.

## ✨ Features

- **Automatic Lead Processing**: Polls Google Sheets every 5 minutes for new leads
- **Smart Deduplication**: Removes duplicate leads based on name and email combination
- **Data Validation**: Ensures email format, budget values, and country fields are valid
- **Intelligent Qualification**: 
  - Budget ≥ $5,000 → Automatically qualified
  - Tier-1 countries (US, UK, Canada, Australia, Germany) with budget ≥ $1,000 → Qualified
  - All others → Not qualified
- **Real-time Slack Notifications**: Instant alerts for qualified leads with detailed information
- **Automatic Status Updates**: Updates Google Sheets with qualification status (Qualified/Not Qualified/Invalid)
- **Currency Detection**: Automatically detects and formats currency symbols based on country
- **Batch Processing**: Handles multiple leads efficiently with batch processing

## 🚀 How It Works

### Workflow Overview

![Workflow Diagram](Workflow.jpg)

The automation follows a systematic 9-step process:

1. **Excel Trigger** - Schedule polls the Google Sheet every 5 minutes
2. **Read New Rows** - Reads all leads from the Google Sheets
3. **Filter Already Processed** - Only processes rows where STATUS is empty (new leads)
4. **Deduplicate Leads** - Groups leads by NAME + EMAIL, keeps first occurrence, flags duplicates for deletion
5. **Split In Batches** - Processes one row at a time for efficient handling
6. **Keep or Delete?** - Routes each row:
   - Duplicates → Delete from sheet
   - Unique leads → Continue to validation
7. **Validate Required Fields** - Checks for valid email, budget > 0, and country presence
8. **Qualification Logic** - Applies business rules:
   - Budget ≥ $5,000 OR (Tier-1 country AND budget ≥ $1,000) → Qualified
   - Otherwise → Not Qualified
9. **Notification & Update** - Sends Slack notification for qualified leads and updates sheet status

### Data Source

![Lead Sheet Data](LeadSheetData.jpg)

The Google Sheets contains lead information with the following columns:
- **NAME**: Lead's full name
- **EMAIL**: Contact email address
- **PHONE**: Phone number
- **COUNTRY**: Country of residence
- **BUDGET**: Project budget amount
- **SOURCE**: Lead source/channel
- **STATUS**: Processing status (updated by automation)

### Slack Notifications

![Slack Notification](Slack.jpg)

When a lead is qualified, the system sends a detailed Slack notification including:
- Lead name and contact information
- Budget with appropriate currency symbol
- Country and source information
- Qualification status

## 📋 Setup Instructions

### Prerequisites

- n8n instance (self-hosted or n8n cloud)
- Google Sheets account with lead data
- Slack workspace with incoming webhook
- Google Sheets OAuth2 credentials
- Slack credentials

### Installation Steps

1. **Import the Workflow**
   - Open your n8n instance
   - Click "Import from File"
   - Upload `Lead Processing & Routing.json`

2. **Configure Google Sheets**
   - Set up your Google Sheet with the required columns
   - Configure OAuth2 credentials in n8n
   - Update the document ID and sheet name in the workflow nodes

3. **Configure Slack**
   - Create a Slack incoming webhook
   - Add Slack credentials to n8n
   - Update the Slack notification node with your webhook URL

4. **Customize Qualification Rules**
   - Edit the "Qualification Logic" code node to adjust:
     - Budget thresholds
     - Tier-1 country list
     - Currency mappings

5. **Activate the Workflow**
   - Toggle the workflow to active
   - The automation will start polling every 5 minutes

### Customization

**Adjusting Budget Thresholds:**
```javascript
// In the Qualification Logic node, modify these values:
const BUDGET_THRESHOLD = 5000;  // General qualification threshold
const TIER1_THRESHOLD = 1000;    // Tier-1 country threshold
```

**Adding Tier-1 Countries:**
```javascript
const TIER1 = ["US", "USA", "UK", "CANADA", "AUSTRALIA", "GERMANY"];
// Add more countries as needed
```

**Modifying Polling Interval:**
- Change the "Excel Trigger" node schedule from 5 minutes to your preferred interval

## 🎯 Use Cases

- **Sales Teams**: Automatically qualify incoming leads from multiple sources
- **Marketing Teams**: Filter and route leads based on budget and location
- **Lead Generation Agencies**: Provide clients with pre-qualified leads
- **Event Registration**: Qualify attendees based on budget and region
- **Service Businesses**: Automatically assess lead quality before manual review

## 🔧 Technical Details

- **Platform**: n8n workflow automation
- **Data Source**: Google Sheets API
- **Notification**: Slack Incoming Webhooks
- **Processing**: Batch processing with deduplication
- **Validation**: Email regex, budget parsing, country validation
- **Currency Support**: Multi-currency symbol detection

## 📊 Workflow Statistics

- **Processing Speed**: Processes leads in batches for efficiency
- **Deduplication**: Removes duplicates in bottom-up order to maintain row integrity
- **Validation Rate**: Filters invalid data before qualification
- **Notification Latency**: Near real-time Slack notifications for qualified leads

## 🤝 Contributing

Feel free to fork this project and customize it for your specific lead qualification needs. Key areas for customization:
- Qualification criteria and thresholds
- Additional data validation rules
- Alternative notification channels (email, SMS, etc.)
- Integration with CRM systems
- Advanced scoring algorithms

## 📝 License

This project is provided as-is for educational and commercial use.

## 🆘 Support

For issues or questions:
1. Check the n8n documentation for node-specific configurations
2. Verify your Google Sheets and Slack credentials
3. Review the workflow execution logs in n8n
4. Test with sample data before full deployment

---

**Built with ❤️ using n8n - Workflow Automation**
