# ResumeIQ AI – Project Overview

## 1. Introduction

ResumeIQ AI is an AI-powered resume analysis application designed to help users understand and improve their resumes. Users can upload their resumes in PDF format and receive a personalized analysis report directly through email.

The application combines AI-powered analysis with workflow automation to simplify the resume evaluation process.

## 2. Key Features

- **Resume Upload:** Upload resumes in PDF format.
- **AI-Powered Analysis:** Analyze resume content using an AI language model.
- **Skills Evaluation:** Identify relevant skills, strengths, and areas for improvement.
- **Personalized Feedback:** Generate recommendations based on the resume and target job role.
- **PDF Report Generation:** Convert the analysis into a structured PDF report.
- **Email Delivery:** Automatically send the completed report to the user's email address.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Figma Make | Frontend development |
| n8n | Backend workflow automation |
| Groq | AI-powered resume analysis |
| PDFShift | PDF report generation |
| Gmail | Automated email delivery |

## 4. System Workflow

1. The user visits the ResumeIQ AI website.
2. The user enters their details and uploads a resume.
3. The frontend sends the submitted information to an n8n webhook.
4. n8n extracts the text from the uploaded PDF.
5. The extracted resume content is processed using Groq.
6. The AI generates a structured resume analysis.
7. PDFShift converts the generated report into a PDF.
8. Gmail sends the PDF report to the user's email address.
9. The website displays a confirmation message after successful processing.

## 5. Architecture

**Frontend:** Figma Make

**Automation Layer:** n8n

**AI Processing:** Groq

**Document Generation:** PDFShift

**Communication:** Gmail

## 6. Project Objective

The main objective of ResumeIQ AI is to make resume evaluation more accessible and convenient by combining artificial intelligence, automation, and document generation into one application.

## 7. Future Enhancements

- Job description matching.
- More detailed skill-gap analysis.
- Resume improvement suggestions.
- Multiple resume format support.
- Interview preparation recommendations.

## 8. Live Application

[Explore ResumeIQ AI](https://tag-fresh-77560187.figma.site/)

---

*Developed as an AI and workflow automation project.*
