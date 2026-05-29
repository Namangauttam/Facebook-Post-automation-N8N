# AI Facebook Post Automation using n8n

This project is an **AI-powered Facebook post automation workflow** built using **n8n**. It automatically generates motivational Facebook post captions, creates a matching image using an image generation API, and uploads the final post to a Facebook Page.

## Project Overview

The workflow is designed for a motivational/life-based Facebook page. It uses AI to generate positive, emotional, and engaging post content, then creates a peaceful motivational image and publishes both together on Facebook.

## Features

- Automatically runs on a scheduled interval
- Generates motivational Facebook captions using Google Gemini
- Creates AI-generated motivational images
- Uploads the generated image and caption to a Facebook Page
- Fully automated workflow using n8n
- Useful for social media content automation and AI workflow practice

## Workflow Steps

1. **Schedule Trigger**
   - Starts the automation based on a defined time interval.

2. **Google Gemini Chat Model**
   - Generates a short motivational Facebook post.
   - The post includes a hook, emotional message, emojis, and hashtags.

3. **Image Generation API Request**
   - Sends a prompt to an image generation API.
   - Creates a peaceful motivational image such as sunrise, calm nature, or soft background visuals.

4. **Facebook Graph API Request**
   - Uploads the generated image and AI-generated caption to a Facebook Page.

## Technologies Used

- n8n
- Google Gemini API
- Image Generation API
- Facebook Graph API
- HTTP Request Nodes
- Workflow Automation

## Use Case

This project can be used by:

- Social media page owners
- Content creators
- Digital marketers
- Students learning automation
- Developers exploring AI workflow automation

## Important Security Notice

Do **not** upload your real workflow file to GitHub if it contains:

- Facebook Page Access Token
- API keys
- Secret credentials
- Private instance IDs
- n8n credential references

Before uploading to GitHub, replace all secrets with placeholders.

Example:

```json
"access_token": "YOUR_FACEBOOK_PAGE_ACCESS_TOKEN"
```

```json
"Ocp-Apim-Subscription-Key": "YOUR_IMAGE_API_KEY"
```

It is recommended to store sensitive values inside **n8n credentials** or **environment variables** instead of directly writing them inside the workflow JSON.

## Environment Variables Example

You can create a `.env.example` file like this:

```env
FACEBOOK_PAGE_ACCESS_TOKEN=your_facebook_page_access_token_here
IMAGE_API_KEY=your_image_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
```

Never upload your real `.env` file to GitHub.

## Recommended `.gitignore`

```gitignore
.env
*.log
node_modules/
.n8n/
credentials.json
```

## How to Use

1. Clone this repository.

```bash
git clone https://github.com/your-username/your-repository-name.git
```

2. Open n8n.

3. Import the workflow JSON file.

4. Add your own credentials/API keys inside n8n.

5. Configure the Facebook Page ID and access token.

6. Test each node one by one.

7. Activate the workflow after successful testing.

## Folder Structure

```text
facebook-post-automation/
│
├── README.md
├── workflow-template.json
├── .env.example
└── .gitignore
```

## Learning Outcomes

Through this project, I learned:

- How to build automation workflows using n8n
- How to connect AI models with real-world workflows
- How to use APIs inside automation pipelines
- How to generate AI-based social media content
- How to integrate Facebook Graph API for publishing posts
- How to handle API keys and workflow security

## Future Improvements

- Add Google Sheets support to store generated posts
- Add approval step before publishing
- Add error handling and retry logic
- Add multiple content categories
- Store published post URLs in a database
- Add analytics tracking for engagement

## Disclaimer

This project is made for learning and automation practice. Make sure to follow Facebook Platform Policies and avoid spam-like posting behavior. Always keep API keys and access tokens private.

## Author

**Naman Gautam**

B.Tech CSE (Artificial Intelligence) Student  
Interested in AI, automation, backend development, and real-world software projects.
