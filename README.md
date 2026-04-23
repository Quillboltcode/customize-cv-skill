# custom-cv-writing

A professional CV/resume writing assistant skill for [opencode](https://opencode.ai).

## Overview

This skill helps opencode agents assist users with writing, editing, improving, and formatting CVs/resumes for tech and general roles. It provides a complete pipeline for tailoring CVs to specific job applications by analyzing job descriptions, matching skills, and applying company-themed styling.

## Features

- **Job Description Analysis**: Extract required skills, experience, and key responsibilities
- **Skill Matching**: Map user's experience to JD requirements
- **Company Research**: Find company brand colors, culture, and tech stack
- **Company-Themed CVs**: Apply company branding to CV design
- **ATS Optimization**: Structure CVs for Applicant Tracking Systems

## Usage

Load this skill in opencode to help users create tailored CVs:

```
Load skill: custom-cv-writing
```

The skill will guide you through:
1. Ask for company/role first (mandatory)
2. Research the company (brand, culture, tech stack)
3. Analyze the job description
4. Match user skills to JD requirements
5. Generate tailored CV with company theming

## Structure

```
skill.md    - Main skill definition
README.md   - This file
```

## Example

When user asks "Help me write a CV for a backend role":

1. Ask: "Which company or specific role are you applying for?"
2. User provides company name or JD URL
3. Research company and analyze JD
4. Match user's skills to requirements
5. Generate tailored CV with company theme

## License

MIT