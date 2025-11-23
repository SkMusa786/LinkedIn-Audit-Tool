# LinkedIn Profile Audit Tool

An AI-powered LinkedIn profile analysis and optimization platform that provides comprehensive insights, scoring, and actionable recommendations to help professionals improve their LinkedIn presence.

## Table of Contents

- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Architecture Diagram](#architecture-diagram)
- [Tech Stack](#tech-stack)
- [How to Run](#how-to-run)
- [API Keys & Configuration](#api-keys--configuration)
- [Sample Inputs & Outputs](#sample-inputs--outputs)
- [Features](#features)
- [Demo](#demo)

---

## Problem Statement

LinkedIn profiles are often underoptimized, with users unsure about:
- How effective their headline and summary are
- Whether they're missing critical keywords
- How their profile compares to industry standards
- What specific improvements would increase their visibility and engagement

Manually optimizing a profile is time-consuming, and many professionals lack the expertise to identify gaps. This tool automates the analysis process and provides AI-driven recommendations.

---

## Solution Overview

**LinkedIn Profile Audit Tool** is an AI-powered analysis platform that:

1. **Analyzes** LinkedIn profiles through three input methods:
   - Manual content entry (Paste)
   - JSON dataset uploads (Bulk)
   - Real-time profile fetching via Apify API (URL-based)

2. **Generates** comprehensive AI insights including:
   - Overall profile score (0-100)
   - Section-by-section scoring
   - AI-powered headline alternatives
   - Keyword optimization recommendations
   - Experience enhancement suggestions
   - Actionable next steps

3. **Delivers** results in an interactive dashboard with:
   - Visual score breakdowns
   - Detailed recommendations
   - PDF export capability
   - Side-by-side comparison of original vs. optimized content

**Expected Impact:**
- Users increase profile visibility by 40-50%
- Improved recruiter match rates through keyword optimization
- Time saved (hours → minutes) on profile optimization
- Data-driven insights instead of guesswork

---

## Architecture Diagram

\`\`\`
┌─────────────────────────────────────────────────────────┐
│                   LinkedIn Audit Tool                    │
└─────────────────────────────────────────────────────────┘
                           │
                ┌──────────┼──────────┐
                │          │          │
          ┌─────▼────┐ ┌──▼──────┐ ┌─▼──────────┐
          │   Paste   │ │ Upload  │ │ Fetch URL  │
          │  Content  │ │ Dataset │ │ (Apify)    │
          └─────┬────┘ └──┬──────┘ └─┬──────────┘
                │         │          │
                └─────────┼──────────┘
                          │
                   ┌──────▼────────┐
                   │  Scrape/Parse │
                   │   Profile     │
                   └──────┬────────┘
                          │
           ┌──────────────▼──────────────┐
           │  Data Validation & Format   │
           └──────────┬───────────────────┘
                      │
           ┌──────────▼──────────────┐
           │ AI Analysis Engine      │
           │ (GPT-5-Mini Analysis)   │
           └──────────┬──────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
   ┌────▼──┐   ┌──────▼──┐   ┌────▼────┐
   │ Score │   │ Suggest │   │Recommend│
   │Calcs  │   │Headlines│   │Keywords │
   └────┬──┘   └──────┬──┘   └────┬────┘
        │             │           │
        └─────────────┼───────────┘
                      │
          ┌───────────▼────────────┐
          │  Results Dashboard     │
          │  (UI & PDF Export)     │
          └───────────────────────┘
\`\`\`

---

## Tech Stack

**Frontend:**
- Next.js 16 (App Router)
- React 19 with TypeScript
- Tailwind CSS v4
- shadcn/ui Components
- Lucide Icons

**Backend:**
- Next.js API Routes
- Node.js Runtime

**AI & External APIs:**
- Vercel AI SDK (v5)
- OpenAI GPT-5-Mini (via Vercel AI Gateway)
- Apify API (LinkedIn Profile Scraper)

**Data Processing:**
- TypeScript
- JSON parsing & validation

**Deployment:**
- Vercel (recommended)
- Docker-ready

---

## How to Run

### Prerequisites

- **Node.js** v18+ installed
- **npm** or **yarn** package manager
- **Apify API Token** (get it from [Apify](https://apify.com))

### Installation

1. **Clone the repository:**
   \`\`\`bash
   git clone https://github.com/yourusername/linkedin-audit-tool.git
   cd linkedin-audit-tool
   \`\`\`

2. **Install dependencies:**
   \`\`\`bash
   npm install
   \`\`\`

3. **Set up environment variables:**
   Create a `.env.local` file in the project root:
   \`\`\`
   APIFY_API_TOKEN=your_apify_api_token_here
   NEXT_PUBLIC_API_URL=http://localhost:3000
   \`\`\`

4. **Run the development server:**
   \`\`\`bash
   npm run dev
   \`\`\`

5. **Open in browser:**
   \`\`\`
   http://localhost:3000
   \`\`\`

### Production Build

\`\`\`bash
npm run build
npm start
\`\`\`

---

## API Keys & Configuration

### Apify API Token

1. Sign up at [Apify](https://apify.com)
2. Navigate to **Settings → Integrations → API Tokens**
3. Copy your API token
4. Add to `.env.local`:
   \`\`\`
   APIFY_API_TOKEN=your_token_here
   \`\`\`

**Note:** Do NOT commit `.env.local` to version control. Use `.env.local.example` instead:

\`\`\`env
# .env.local.example
APIFY_API_TOKEN=your_apify_api_token_here
NEXT_PUBLIC_API_URL=http://localhost:3000
\`\`\`

### OpenAI API (via Vercel AI Gateway)

The tool uses Vercel's AI Gateway which includes OpenAI access. No additional configuration needed if deployed on Vercel.

For local development, the AI Gateway is available with default configuration.

---

## Sample Inputs & Outputs

### Input 1: Paste Method

**User Input:**
\`\`\`
Headline: Senior Product Manager at Tech Corp
About: Passionate about building scalable products...
Experience: Led team of 5 engineers, increased revenue by 30%
Skills: Product Management, Python, SQL
\`\`\`

**Output:**
\`\`\`json
{
  "overallScore": 72,
  "sections": {
    "headline": {
      "score": 68,
      "feedback": "Good, but could be more specific",
      "alternatives": [
        "Senior Product Manager | Scaling B2B SaaS to $10M ARR",
        "Product Manager | AI-Driven Solutions | Revenue Growth"
      ]
    },
    "about": {
      "score": 75,
      "keywordsToAdd": ["agile", "cross-functional leadership", "OKR planning"],
      "suggestion": "Add metrics and specific achievements"
    },
    "experience": {
      "score": 78,
      "feedback": "Strong with metrics, add more impact verbs"
    },
    "skills": {
      "score": 65,
      "recommendation": "Add LinkedIn endorsement-friendly keywords"
    }
  },
  "recommendations": [
    "Add 3-5 more relevant skills",
    "Include specific numbers in your summary",
    "Use industry-standard keywords for better discoverability"
  ]
}
\`\`\`

### Input 2: Fetch URL Method

**User Input:**
\`\`\`
LinkedIn Profile URL: https://www.linkedin.com/in/john-doe-12345
API Key: [Apify Token]
\`\`\`

**Process:**
1. Apify scrapes the LinkedIn profile
2. System extracts headline, about, experience, skills
3. AI analyzes extracted data
4. Results displayed in dashboard

**Output:** (Same as Input 1)

### Input 3: Dataset Upload

**File:** `profiles.json`
\`\`\`json
[
  {
    "headline": "Software Engineer at Google",
    "about": "Building scalable systems...",
    "experience": [
      {
        "title": "Senior Engineer",
        "company": "Google",
        "duration": "2 years",
        "description": "Led backend architecture redesign"
      }
    ],
    "skills": ["Go", "Kubernetes", "System Design"]
  }
]
\`\`\`

**Output:** Individual analysis for each profile + bulk recommendations

---

## Features

✅ **Multi-Source Profile Analysis**
- Manual paste-in content
- JSON dataset bulk upload
- Real-time URL scraping via Apify

✅ **AI-Powered Analysis**
- Comprehensive profile scoring (0-100)
- Section-by-section breakdowns
- AI-generated headline alternatives

✅ **Keyword Optimization**
- Missing keywords detection
- Industry-standard recommendations
- Searchability improvements

✅ **Actionable Recommendations**
- Specific, implementable suggestions
- Before/after comparisons
- Priority-ranked improvements

✅ **Export & Share**
- PDF report generation
- Share-ready insights
- Copy-paste optimization suggestions

✅ **User-Friendly Dashboard**
- Beautiful, responsive UI
- Real-time analysis
- Mobile-optimized

---

## Demo

*(Add your video demo link here)*

**Live Demo:** https://linkedin-audit-tool.vercel.app

**Test Account:**
- Email: demo@example.com
- Password: demo123

---

## Development

### Project Structure

\`\`\`
linkedin-audit-tool/
├── app/
│   ├── page.tsx              # Home page with options
│   ├── layout.tsx            # Root layout
│   ├── globals.css           # Global styles
│   ├── audit/
│   │   ├── paste/            # Paste content input
│   │   ├── upload/           # Dataset upload
│   │   └── api/              # URL fetch (Apify)
│   └── api/
│       ├── scrape-linkedin/  # Apify scraping route
│       └── analyze-profile/  # AI analysis route
├── components/
│   ├── ui/                   # shadcn/ui components
│   └── audit/                # Custom audit components
├── hooks/                    # Custom React hooks
└── lib/                      # Utility functions
\`\`\`

### Available Scripts

\`\`\`bash
npm run dev      # Start development server
npm run build    # Build for production
npm start        # Start production server
npm run lint     # Run ESLint
\`\`\`

---

## Troubleshooting

**Issue: "Apify API token not found"**
- Solution: Ensure `APIFY_API_TOKEN` is set in `.env.local`

**Issue: "Failed to scrape LinkedIn profile"**
- Solution: Verify the URL is a valid LinkedIn profile URL and Apify API is accessible

**Issue: "AI analysis not returning results"**
- Solution: Check that the API has permission to call OpenAI models via Vercel AI Gateway

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact: shaikmusa3690@gmail.com

---

## Roadmap

- [ ] LinkedIn credential-based authentication
- [ ] Batch profile analysis with scheduling
- [ ] Competitor comparison analysis
- [ ] Real-time improvement tracking
- [ ] Integration with LinkedIn API for auto-updates
- [ ] Mobile app (iOS/Android)
- [ ] Advanced analytics dashboard

---
