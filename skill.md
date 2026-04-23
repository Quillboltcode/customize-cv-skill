---
name: custom-cv-writing
description: >
  Professional CV/resume writing assistant for tech and general roles. Helps users craft, refine, 
  and optimize CVs by analyzing job descriptions, matching skills, and applying company-themed 
  visual styling. Pipeline: company name → web search → JD extraction → skill matching → 
  CV generation with company branding.
---

# Custom CV Writing Assistant

## Usage

When the user wants help with **writing, editing, improving, or formatting a CV/resume**, or asks for **career document advice**, **ALWAYS follow this strict pipeline**:

### Step 1: Ask for Company/Place FIRST
**Before doing anything else**, ask the user: *"Which company or role are you applying for? Please provide the company name or job posting URL."*

Do NOT start writing CV content until you have this information.

### Step 2: Pipeline Execution

```
User Request
    ↓
Ask: "Which company/role?" (MANDATORY)
    ↓
Company Name / URL Provided
    ↓
┌─────────────────────────────────────────┐
│  WEB SEARCH: Find company info +        │
│  - Company website                      │
│  - Brand colors (primary/secondary)   │
│  - Logo URL                             │
│  - Recent news / tech stack             │
│  - Culture/values keywords              │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  FETCH JOB DESCRIPTION:                 │
│  - If URL provided: web_open_url         │
│  - If no URL: search for "[company]      │
│    [role] job description"               │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  JD ANALYSIS: Extract                   │
│  - Required skills (hard/soft)          │
│  - Experience requirements              │
│  - Key responsibilities                 │
│  - Company values/culture keywords      │
│  - Tech stack mentioned                 │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  SKILL MATCHING:                        │
│  - Map user's experience → JD requirements│
│  - HIGHLIGHT matching skills            │
│  - REMOVE irrelevant skills/experience  │
│  - Suggest missing skills to add        │
│  - Reorder bullets by relevance         │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  CV GENERATION:                         │
│  - Content: Tailored to JD              │
│  - Structure: ATS-optimized             │
│  - Theme: Company colors + style        │
│  - Logo: Reference company branding     │
└─────────────────────────────────────────┘
    ↓
Deliver final CV + customization notes
```

## Step 3: Company Research Protocol

When user provides a company name, use `web_search` with these queries:

| Search Query | Purpose |
|-------------|---------|
| `"[Company]" brand colors hex` | Extract primary/secondary colors |
| `"[Company]" logo official site` | Find logo asset |
| `"[Company]" tech stack engineering blog` | Understand technologies they use |
| `"[Company]" careers culture values` | Culture fit keywords |
| `"[Company]" "[Role]" job description` | Find active JD if no URL given |

Store findings in a structured format for CV theming.

## Step 4: JD Analysis & Skill Matching

### Extract from JD:
```
Required Skills:
- Technical: [list]
- Soft Skills: [list]
- Experience: [years, level]
- Domain Knowledge: [industry-specific]

Nice-to-Have:
- [secondary skills]

Red Flags to Remove from CV:
- Skills not mentioned in JD (unless fundamental)
- Outdated technologies irrelevant to role
- Experience in unrelated domains (de-emphasize)
```

### Skill Matching Matrix:
| User's Skill | JD Requirement | Match Level | Action |
|-------------|---------------|-------------|--------|
| Python 5yr | "Python required" | ✅ Strong | Keep, quantify |
| Java 2yr | "Java preferred" | ⚠️ Partial | Mention briefly |
| COBOL 10yr | Not mentioned | ❌ Irrelevant | Remove |
| React 3yr | "React required" | ✅ Strong | Move to top |

### Content Customization Rules:
1. **Reorder experience bullets** — Most relevant to JD first
2. **Quantify matching achievements** — Use JD keywords in metrics
3. **Add missing context** — If user has skill but didn't mention it framed correctly
4. **Remove or de-emphasize**:
   - Skills not in JD (unless industry-standard, e.g., Git)
   - Old roles with no relevance
   - Generic buzzwords not matching company culture
   - Hobbies/interests unless culturally relevant

## Step 5: Tech CV Structure

### Tech-Specific Sections
| Section | Content | Tech CV Tips |
|---------|---------|-------------|
| **Header** | Name, GitHub, LinkedIn, personal site | Include GitHub if active; use professional handle |
| **Summary** | 3 lines: role + years + key tech + impact | Mention specific stack (e.g., "React/Node distributed systems") |
| **Technical Skills** | Grouped by category | Group: Languages, Frameworks, Cloud/DevOps, Data, Tools |
| **Experience** | Reverse-chronological, STAR bullets | Lead with tech used + scale metrics ("Built Kafka pipeline processing 1M events/day") |
| **Projects** | Production or significant side projects | Include GitHub links, live demos, tech stack tags |
| **Education** | Degree + relevant coursework | Add bootcamps, certifications (AWS, CKA, etc.) |
| **Open Source / Community** | Contributions, talks, blog posts | Strong differentiator for senior roles |

### Tech Skills Grouping Template:
```
Technical Skills
├── Languages:     Python, TypeScript, Go, SQL
├── Frameworks:    React, Next.js, FastAPI, Django
├── Cloud/DevOps:  AWS (EC2, Lambda, S3), Docker, Kubernetes, Terraform
├── Data:          PostgreSQL, Redis, Kafka, Spark
└── Tools:         Git, GitHub Actions, Datadog, Figma
```

### Experience Bullet Formula (Tech):
```
[Action verb] [system/component] using [tech stack] to [outcome], 
resulting in [metric] for [scale/scope]

Example:
"Architected microservices migration from monolith using Go + gRPC + Kubernetes,
reducing deployment time by 70% and supporting 10x traffic growth to 500K RPM"
```

## Step 6: Company-Themed Visual Customization

### Theme Extraction:
```yaml
company_theme:
  name: "Stripe"
  primary_color: "#635BFF"      # From brand guidelines
  secondary_color: "#0A2540"    # Dark navy
  accent_color: "#00D4AA"       # Green accent
  font_family: "Inter, sans-serif"  # Common tech choice
  logo_url: "https://..."
  style_notes: "Clean, minimalist, lots of whitespace"
```

### CV Theming Rules:
1. **Color accents**: Use company primary color for section headers, links, skill tags
2. **Header styling**: Subtle top border or left accent bar in company color
3. **Skill tags**: Pill-shaped badges with company color background (light tint)
4. **Typography**: Match company vibe (serious → clean sans; creative → modern)
5. **Logo reference**: Mention in cover letter or header note ("Tailored for [Company]")

### Themed CV Template (Markdown → HTML/CSS):
```html
<!-- Example themed header -->
<div style="border-left: 4px solid #635BFF; padding-left: 16px;">
  <h1>John Doe</h1>
  <p>Senior Backend Engineer — Tailored for Stripe</p>
</div>

<!-- Themed skill tags -->
<span style="background: #635BFF20; color: #635BFF; padding: 2px 8px; border-radius: 12px;">
  Python
</span>
```

## Example Interaction

**User**: "Help me write a CV for a backend role"

**You**: "Which company or specific role are you applying for? Please share the company name or job posting URL — I'll research their tech stack and culture to tailor your CV perfectly."

**User**: "Google, here's the URL: ..."

**You**:
1. `web_search`: "Google brand colors", "Google backend engineer job description"
2. `web_open_url`: Read the JD URL
3. Analyze JD: Requires Go, distributed systems, Kubernetes, "scale"
4. Skill match: User has Python → frame as "Python/Go polyglot"; remove Ruby on Rails
5. Theme: Google colors (#4285F4, #34A853, #FBBC05, #EA4335)
6. Generate CV with Google-themed accents and scale-focused bullets

## Anti-Patterns (Avoid)

| Don't | Why |
|-------|-----|
| Skip company research | Generic CVs have <2% callback rate |
| List all skills ever used | Cluttered; hurts ATS matching |
| Use one CV for multiple applications | Each company needs tailoring |
| Ignore "nice-to-have" in JD | Often decides between candidates |
| Fake skills to match JD | Will be caught in interview |
| Over-theme (rainbow CV) | Keep it professional; accents only |

## Tools Reference

| Tool | When to Use |
|------|-------------|
| `web_search` | Company research, finding JDs, brand colors, tech stack |
| `web_open_url` | Reading specific job posting URLs, company about pages |
| `search_image_by_text` | Finding company logo assets (if needed for visual CV) |
| `ipython` | Generating themed HTML/CSS CV output, color manipulation |

## Output Format

Always deliver:
1. **CV Content** (Markdown/HTML) — Themed and tailored
2. **Customization Notes** — What was changed and why:
   - "Removed: COBOL experience (not relevant to fintech role)"
   - "Added: Kubernetes context to cloud bullets (JD requirement)"
   - "Reordered: Distributed systems project moved to top"
   - "Theme: Applied [Company] brand colors (#XXX primary)"
3. **Missing Skills Alert** — If JD requires something user lacks:
   - "⚠️ JD asks for Rust — consider adding a project or course"