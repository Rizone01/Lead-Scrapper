# Lead Scrapper

A comprehensive n8n workflow automation that scrapes business leads from Google Maps, enriches them with contact information, generates AI-powered personalized emails, and stores results in Google Sheets.

## Overview

The Lead Scrapper is an advanced n8n workflow designed to automate the complete lead generation and enrichment pipeline. It orchestrates multiple platforms and APIs to find targeted businesses, extract decision-maker information, generate personalized cold email icebreakers using AI, and manage all data within Google Sheets.

## Key Features

- **Automated Trigger System**: Real-time monitoring of Google Sheets for new lead requests
- **Google Maps Data Scraping**: Extract business information including contact details, websites, and reviews
- **Contact Enrichment**: Automatically find CEO and decision-maker email addresses
- **AI-Powered Email Generation**: Generate personalized cold email icebreakers using GPT-4.1 Mini
- **Website Content Analysis**: Extract and analyze website content for personalization
- **Data Validation & Filtering**: Intelligent filtering for websites and valid email addresses
- **Batch Processing**: Handle multiple leads efficiently with batch processing
- **Comprehensive Data Management**: Store and update lead information in real-time

## Platform Integrations

### 1. **Google Sheets** (Dual Integration)
   - **Source Spreadsheet**: "Google Map Scrapper" - Source data for lead searches
   - **Destination Spreadsheet**: "Leads from google map" - Output and results storage
   - **OAuth2 Authentication**: Secure credential-based access
   - **Real-Time Polling**: Monitors changes every 1 minute
   - **Dynamic Updates**: Updates row status from "Run" to "Done"

### 2. **Apify Platform**
   - **Google Maps Actor**: Scrapes detailed business information from Google Maps
   - **Functionality**:
     - Searches for businesses by location and category
     - Extracts business details (name, address, phone, website, reviews)
     - Configurable search parameters and result limits
     - Language and location-specific searches
   - **Authentication**: OAuth2 API integration
   - **Max Results**: Customizable per-search limit

### 3. **Anymail Finder API**
   - **Purpose**: Find decision-maker email addresses
   - **Search Capabilities**:
     - CEO and decision-maker email discovery
     - Domain-based employee lookups
     - Decision-maker category filtering
   - **API Endpoint**: `https://api.anymailfinder.com/v5.1/find-email/decision-maker`
   - **Authentication**: API key-based authentication

### 4. **OpenAI GPT-4** (LangChain Integration)
   - **Model**: GPT-4.1 Mini
   - **Purpose**: Generate personalized cold email icebreakers
   - **Input Data**:
     - Decision-maker profile (name, title)
     - Company information
     - Website content analysis
   - **Features**:
     - Sparse, professional tone
     - Hand-picked, specific details
     - Creeping-aware messaging
     - Personalized outreach templates
   - **Authentication**: OpenAI API key

### 5. **HTTP Request Module** (Website Scraping)
   - **Purpose**: Fetch website HTML content
   - **Target**: Business websites for content analysis
   - **Integration**: Works with HTML extraction node

### 6. **HTML Extraction Node**
   - **Purpose**: Extract text content from website HTML
   - **Selector**: Body content extraction
   - **Use Case**: Content analysis for email personalization

## Workflow Architecture

```
Google Sheets Trigger (Every 1 minute)
          ↓
    Filter: Status = "Run"
          ↓
  Apify Google Maps Actor
          ↓
    Filter: Website Exists
          ↓
    Loop Over Items (Batch: 20)
          ↓
    Edit Fields (Extract Domain)
          ↓
  ┌─────────────────────────────┐
  │   Parallel Processing       │
  ├─────────────────────────────┤
  │ • Anymail Finder (Email)    │
  │ • Website Scraping          │
  │ • HTML Extraction           │
  └─────────────────────────────┘
          ↓
  Filter: Valid Email & Name
          ↓
  GPT-4.1 Mini (Generate Icebreaker)
          ↓
  Google Sheets Output
  (Leads from google map)
          ↓
  Update Original Row (Status: Done)
```

## Workflow Nodes & Flow

### 1. **Google Sheets Trigger**
   - Monitors source spreadsheet for updates
   - Polling interval: 1 minute
   - Event: Row updates
   - Passes location and company type to search

### 2. **Status Filter**
   - Filters for entries with Status = "Run"
   - Prevents processing completed entries
   - Ensures fresh lead requests only

### 3. **Apify Google Maps Actor**
   - Executes business scraping based on:
     - Location: From "Location" column
     - Business type: From "Company Type" column
     - Results limit: From "Number" column
   - Returns detailed business data including website URLs

### 4. **Website Existence Filter**
   - Ensures business has a website
   - Prevents incomplete leads
   - Filters null/empty website values

### 5. **Batch Processor**
   - Groups results into batches of 20
   - Optimizes API calls for enrichment services
   - Manages rate limiting

### 6. **Domain Extractor**
   - Parses domain from full website URL
   - Removes protocols (http://, https://)
   - Removes www prefix
   - Used for email finder service

### 7. **Anymail Finder API Call**
   - Searches for CEO/decision-maker emails
   - Uses extracted domain
   - Filters by decision-maker category (CEO)
   - Returns contact name and email

### 8. **Website Content Scraper**
   - Fetches HTML from business website
   - Prepares for content analysis
   - Used for personalization context

### 9. **HTML Parser**
   - Extracts readable text from website HTML
   - Uses CSS selector targeting
   - Provides content for AI analysis

### 10. **Email Validation Filter**
   - Verifies valid email addresses
   - Confirms contact name exists
   - Ensures data quality before output

### 11. **GPT-4.1 Mini (Message Generation)**
   - **System Prompt**: Specialized for cold email icebreakers
   - **Input Context**:
     - Decision-maker name and title
     - Company name
     - Website content summary
   - **Output**: Personalized email icebreaker
   - **Style**: Professional, specific, low-pressure

### 12. **Google Sheets Append/Update**
   - Destination: "Leads from google map" spreadsheet
   - Records saved:
     - Ice Breaker (AI-generated)
     - Full Name
     - Email address
     - Company Name
     - Company Type
   - Matching column: Full Name (prevents duplicates)

### 13. **Status Update**
   - Updates original row in source sheet
   - Status changes from "Run" to "Done"
   - Maintains audit trail

## Data Flow Specifications

### Input Data (Google Sheets)
- **Location**: Search geographic area
- **Company Type**: Business category/industry
- **Number**: Maximum results per search
- **Status**: Trigger field (must be "Run")

### Output Data (Google Sheets)
- **Full Name**: Decision-maker name from Anymail Finder
- **Email**: Extracted decision-maker email
- **Company Name**: Business name from Google Maps
- **Type**: Business category
- **Ice Breaker**: AI-generated personalized email

### Intermediate Data Handling
- Domain extraction for API optimization
- Website content caching for AI context
- Batch processing for efficiency
- Duplicate prevention through matching

## Platform Credentials Required

1. **Google Sheets OAuth2**
   - Account name: "Google Sheets Trigger account"
   - Account name: "Google Sheets account"
   - Scopes: Sheets read/write, real-time trigger access

2. **Apify Platform**
   - Account: "Apify account"
   - OAuth2 authentication
   - Actor ID: `nwua9Gu5YrADL7ZDj` (Google Maps Actor)

3. **OpenAI API**
   - Account: "OpenAi account"
   - Model: GPT-4.1-MINI
   - API key with chat completion access

4. **Anymail Finder**
   - API Key: Authorization header in HTTP request
   - Access: Decision-maker email search endpoint

## Advanced Features

### AI-Powered Personalization
The workflow uses GPT-4.1 Mini to create hyper-personalized email icebreakers:
- **Sparse, Professional Tone**: Avoids generic compliments
- **Specific Details**: Hand-picked from website analysis
- **Implied Beliefs**: Connects to company's focus areas
- **Low-Pressure Language**: Subtle call-to-action

### Intelligent Filtering
Multiple validation checkpoints ensure lead quality:
- Website existence validation
- Email address verification
- Contact name confirmation
- Domain extraction quality assurance

### Batch Processing Optimization
Efficiently handles large lead volumes:
- Groups results in batches of 20
- Reduces API call overhead
- Manages rate limiting across services
- Optimizes workflow execution time

### Real-Time Status Management
Maintains audit trail and prevents reprocessing:
- Status change from "Run" to "Done"
- Prevents duplicate processing
- Enables workflow restart capability
- Transparent process tracking

## Prerequisites & Setup

### Required Accounts
1. **n8n Workflow Automation Platform**
   - Self-hosted or cloud version
   - Administrative access for credential management

2. **Google Account**
   - Two Google Sheets for source and destination data
   - Spreadsheet IDs: 
     - Source: `1Cf_1bZA63e2gyCmMRLvZTXNLN6ma0apNJIOwniRhGI4`
     - Destination: `1C_84yWlpyuTmLnhZX-kK3PzMkWhv-e0wYT_QMy2Juow`

3. **Apify Account**
   - Platform access to run Google Maps Actor
   - Actor ID configured and available

4. **Anymail Finder Account**
   - Active API subscription
   - API key for authorization

5. **OpenAI Account**
   - API access with GPT-4 model availability
   - Sufficient credits for email generation

### Configuration Steps

1. **Import Workflow**
   - Open n8n instance
   - Import `Leads Scrapper.json` file
   - Verify all nodes are recognized

2. **Configure Credentials**
   - Google Sheets OAuth2 (both instances)
   - Apify Platform credentials
   - OpenAI API key
   - Anymail Finder API key

3. **Verify Spreadsheet Connections**
   - Confirm source spreadsheet accessible
   - Verify destination spreadsheet exists
   - Test read/write permissions

4. **Create Source Data Format**
   - Column 1: Location (city/area)
   - Column 2: Company Type (business category)
   - Column 3: Number (max results)
   - Column 4: Status (enter "Run" to trigger)

5. **Activate Workflow**
   - Enable workflow in n8n
   - Monitor execution logs
   - Test with sample data

## Usage Instructions

### How to Use
1. **Add a New Lead Search Request**
   - Open source Google Sheet ("Google Map Scrapper")
   - Add a new row with:
     - Location: e.g., "Flushing, NY"
     - Company Type: e.g., "Medical Spa"
     - Number: e.g., "20"
     - Status: Set to "Run"

2. **Monitor Processing**
   - Workflow triggers within 1 minute
   - Check destination sheet for results
   - Results appear as they complete (batches of 20)

3. **Review Generated Content**
   - Check "Ice Breaker" column for AI-generated emails
   - Verify contact information accuracy
   - Use for outreach campaigns

4. **Reprocess or Modify**
   - Change status back to "Run" to reprocess
   - Update location/company type for different searches
   - Modify number parameter for result volume

## Performance Metrics

- **Polling Interval**: 1 minute (configurable)
- **Batch Size**: 20 leads per processing cycle
- **API Response Time**: ~30-60 seconds per batch
- **Typical Workflow Duration**: 2-5 minutes per batch
- **Email Generation Time**: ~5-10 seconds per lead (GPT-4.1)

## Troubleshooting Guide

| Issue | Cause | Solution |
|-------|-------|----------|
| Workflow not triggering | Sheet not connected properly | Reauthorize Google Sheets credentials |
| No results found | Invalid location/company type | Verify Apify actor parameters |
| Missing email addresses | Anymail Finder API issue | Check API key and quota |
| Poor email quality | Website content insufficient | Verify business website accessibility |
| Rate limit errors | Too many simultaneous requests | Reduce batch size or add delays |
| Authentication failed | Expired OAuth2 tokens | Refresh credentials in n8n |

## API Limits & Considerations

- **Google Maps Actor**: Based on Apify plan (typically 100-1000 results/month)
- **Anymail Finder**: Calls per subscription tier (verify monthly limit)
- **OpenAI GPT-4.1**: Token usage charges apply ($0.005 per 1K tokens)
- **Google Sheets**: 500 requests/100 seconds/user (n8n batch limits mitigate this)

## Maintenance & Monitoring

### Regular Checks
- Monitor API costs and usage
- Review email generation quality
- Verify contact information accuracy
- Check for authentication errors in logs

### Optimization Tips
- Adjust batch size based on API limits
- Fine-tune polling interval (1-5 minutes recommended)
- Optimize domain extraction regex if needed
- Review and refine AI system prompt for better emails

### Data Management
- Archive completed leads periodically
- Maintain audit trail in status column
- Monitor data quality metrics
- Back up Google Sheets regularly

## Security Considerations

1. **API Keys**
   - Store securely in n8n credentials
   - Never expose in configuration files
   - Rotate regularly according to platform recommendations

2. **Google Sheets Access**
   - Use OAuth2 for secure authentication
   - Limit sheet access to service accounts
   - Monitor audit logs for unauthorized access

3. **Data Privacy**
   - Ensure compliance with data protection regulations
   - Inform contacts about data collection
   - Maintain GDPR/CCPA compliance where applicable

4. **Credential Management**
   - Use n8n's credential encryption
   - Implement rotation policies
   - Document all API access points

## Additional Resources

- [n8n Documentation](https://docs.n8n.io/)
- [Google Sheets API Documentation](https://developers.google.com/sheets/api)
- [Apify Platform Documentation](https://apify.com/docs)
- [Anymail Finder API Docs](https://anymailfinder.com/api)
- [OpenAI API Documentation](https://platform.openai.com/docs)

## Support & Troubleshooting

For issues related to:
- **Workflow Logic**: Check n8n community forums and documentation
- **Google Sheets**: Visit Google Workspace support
- **Apify**: Contact Apify support or check their documentation
- **Email Finding**: Reach out to Anymail Finder support team
- **AI Generation**: Review OpenAI API documentation and community

## Workflow Statistics

- **Total Nodes**: 15
- **Platform Integrations**: 5 major platforms
- **Data Sources**: 2 Google Sheets
- **API Endpoints**: 4 external services
- **Processing Capacity**: 20+ leads per minute (with batching)
- **Decision-Maker Success Rate**: Varies by industry (typically 60-80%)

## Version & Changelog

- **Version**: 1.0
- **Created**: January 31, 2026
- **Last Updated**: January 31, 2026
- **Workflow Format**: n8n JSON export

---

**Note**: This workflow requires active subscriptions and API keys with all integrated platforms. Ensure proper configuration and monitoring for optimal performance and cost management.
