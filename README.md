# ResumeIQ AI 🚀
### AI-Powered Resume Analysis & Career Intelligence Platform

ResumeIQ AI is an AI-powered web application that analyzes resumes and generates personalized feedback reports to help users understand their skills, identify improvement areas, and better prepare for career opportunities.

The platform combines AI-powered text analysis, workflow automation, and automated PDF generation to deliver resume insights directly to the user's email.

🌐 **Live Demo:** https://tag-fresh-77560187.figma.site/

---

## ✨ Features

- **Resume Upload:** Upload resumes in PDF format.
- **AI-Powered Analysis:** Extract and analyze resume content using an AI language model.
- **Skills Evaluation:** Identify technical skills, strengths, and potential skill gaps.
- **Personalized Recommendations:** Generate suggestions to improve resume quality.
- **Job Role Analysis:** Support analysis based on a target job role and job description.
- **PDF Report Generation:** Generate a structured resume analysis report.
- **Automated Email Delivery:** Deliver the generated report directly to the user's email.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Figma Make | Frontend development |
| React | Frontend framework |
| TypeScript | Application development |
| Vite | Development and build tooling |
| n8n | Workflow automation and backend orchestration |
| Groq | AI-powered resume analysis |
| PDFShift | PDF report generation |
| Gmail | Automated email delivery |

---

## ⚙️ How It Works

1. **User Input:** The user visits the website, enters their details, and uploads a resume.
2. **Webhook Trigger:** The frontend sends the submitted information to an n8n webhook.
3. **Text Extraction:** n8n extracts the text from the uploaded PDF.
4. **AI Processing:** Groq processes the extracted resume content and generates an analysis.
5. **Report Generation:** PDFShift converts the generated analysis into a PDF document.
6. **Email Delivery:** Gmail automatically sends the report to the user's email address.
7. **Confirmation:** The website displays a confirmation message after successful processing.

---

## 🏗️ System Architecture

```text
             USER
              |
              v
       RESUMEIQ AI WEBSITE
          (Figma Make)
              |
              v
        n8n WEBHOOK
              |
              v
       PDF TEXT EXTRACTION
              |
              v
        GROQ AI ANALYSIS
              |
              v
       HTML REPORT OUTPUT
              |
              v
       PDFSHIFT CONVERSION
              |
              v
         GMAIL DELIVERY
              |
              v
       USER RECEIVES PDF
```

---

## 📸 Screenshots

Add your project screenshots in a folder named `screenshots` and use the following image references:

### Homepage
![ResumeIQ AI Homepage](screenshots/homepage.png)

### Resume Upload
![Resume Upload](screenshots/upload-page.png)

### Submission Confirmation
![Success Screen](screenshots/success-page.png)

---

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- An n8n instance
- Groq API access
- PDFShift API access
- Gmail account configured in n8n

### Frontend Setup

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ResumeIQ-AI.git
```

Navigate into the project:

```bash
cd ResumeIQ-AI
```

Install dependencies:

```bash
npm install
```

Configure the environment variable in a local `.env` file:

```env
VITE_N8N_WEBHOOK_URL=YOUR_N8N_WEBHOOK_URL
```

Start the development server:

```bash
npm run dev
```

**Note:** Keep API keys and credentials inside secure backend configurations. Never commit secrets or private credentials to GitHub.

---

## 🔮 Future Enhancements

- Advanced job description matching.
- Detailed skill-gap analysis.
- Resume improvement suggestions.
- Interview preparation recommendations.
- Support for additional resume formats.
- Enhanced career guidance.

---

## 🎯 Project Objective

The objective of ResumeIQ AI is to simplify resume evaluation through artificial intelligence and automation, making personalized resume feedback more accessible and convenient.

---

## 👩‍💻 Developed With

Built as a hands-on project exploring AI integration, frontend development, API communication, and workflow automation.

**If you find this project interesting, consider giving the repository a ⭐!**

