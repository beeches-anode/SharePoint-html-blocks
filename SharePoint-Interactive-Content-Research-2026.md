# SharePoint Interactive Content Research Paper

## Embedding HTML and Interactive Elements in SharePoint Pages (January 2026)

---

## Executive Summary

This research paper examines the current landscape (as of January 2026) for creating interactive content on SharePoint pages within enterprise environments. The goal is to understand constraints, permissions required, and viable approaches for embedding HTML, JavaScript, and interactive elements like quizzes and data visualizations.

**Key Findings:**
- Modern SharePoint pages have **strict security controls** that intentionally block arbitrary JavaScript
- Microsoft is **enforcing Content Security Policy (CSP)** starting March 1, 2026
- Several viable pathways exist, each with different IT permission requirements
- The **SharePoint Framework (SPFx)** is Microsoft's recommended approach for custom interactivity
- **No-code alternatives** (Microsoft Forms, Power Apps, Sway) can deliver significant interactivity without IT involvement

---

## Table of Contents

1. [Understanding the Constraints](#1-understanding-the-constraints)
2. [Available Options Overview](#2-available-options-overview)
3. [No-Code Solutions (Minimal IT Involvement)](#3-no-code-solutions-minimal-it-involvement)
4. [Low-Code Solutions (Some IT Coordination)](#4-low-code-solutions-some-it-coordination)
5. [Developer Solutions (IT Approval Required)](#5-developer-solutions-it-approval-required)
6. [Third-Party Tools](#6-third-party-tools)
7. [IT Permissions Reference Guide](#7-it-permissions-reference-guide)
8. [Content Security Policy (CSP) - Critical 2026 Changes](#8-content-security-policy-csp---critical-2026-changes)
9. [Comparison Matrix](#9-comparison-matrix)
10. [Recommended Approaches by Use Case](#10-recommended-approaches-by-use-case)
11. [Implementation Roadmap](#11-implementation-roadmap)
12. [Sources and References](#12-sources-and-references)

---

## 1. Understanding the Constraints

### Why JavaScript is Restricted in Modern SharePoint

Modern SharePoint pages were designed with security as a primary concern. Unlike classic SharePoint pages, **modern pages do not support arbitrary JavaScript injection** for several important reasons:

1. **Cross-Site Scripting (XSS) Prevention**: Arbitrary scripts could steal user credentials or session tokens
2. **Data Exfiltration Risk**: Malicious code could access SharePoint data and send it externally
3. **Governance & Compliance**: Organizations need audit trails and control over what code runs
4. **Stability**: Poorly written scripts can break pages for all users

### What's Explicitly Blocked

| Feature | Status in Modern SharePoint |
|---------|----------------------------|
| `<script>` tags in Embed web part | **Blocked** |
| Inline JavaScript | **Blocked** |
| Script Editor web part | **Not available** (classic only) |
| Content Editor web part | **Not available** (classic only) |
| Custom JavaScript without SPFx | **Blocked by default** |

### Microsoft's Official Position

> "Microsoft does not intend to bring back a way to create or add ungoverned code on modern SharePoint pages. Therefore there won't be any modern version of the script editor web part shipped from Microsoft. The purpose behind the SharePoint Framework is to enable governance over all scripting solutions leveraged on SharePoint pages."
>
> — [Microsoft Support](https://support.microsoft.com/en-us/office/where-are-the-content-editor-and-script-editor-web-parts-in-sharepoint-ed6cc9ce-8b2a-480c-a655-1b9d7615cdbd)

---

## 2. Available Options Overview

Here's a quick overview of all available approaches, ranked by IT involvement required:

```
┌─────────────────────────────────────────────────────────────────┐
│                    MINIMAL IT INVOLVEMENT                        │
├─────────────────────────────────────────────────────────────────┤
│  • Microsoft Forms (quizzes, surveys)                           │
│  • Microsoft Sway (interactive presentations)                   │
│  • Embed Web Part (iframes from approved domains)               │
│  • Markdown Web Part (formatted text only)                      │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  SOME IT COORDINATION                            │
├─────────────────────────────────────────────────────────────────┤
│  • Power Apps (custom interactive forms)                        │
│  • Viva Learning (training content hub)                         │
│  • HTML Field Security whitelist (iframe domains)               │
│  • H5P via Embed (external hosting required)                    │
└─────────────────────────────────────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   IT APPROVAL REQUIRED                           │
├─────────────────────────────────────────────────────────────────┤
│  • SPFx Custom Web Parts (full JavaScript capability)           │
│  • PnP Modern Script Editor Web Part                            │
│  • ShortPoint Code Editor Web Part                              │
│  • Tenant App Catalog deployment                                │
│  • Custom Script enablement                                     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. No-Code Solutions (Minimal IT Involvement)

### 3.1 Microsoft Forms - Quizzes and Surveys

**Best For:** Quizzes, surveys, assessments, polls

Microsoft Forms is the simplest path to interactive quizzes on SharePoint. It's included in most Microsoft 365 licenses and requires no IT approval.

**Capabilities:**
- Multiple choice, rating, ranking questions
- Branching logic based on answers
- Automatic grading for quizzes
- Response analytics and Excel export
- Embed directly via Microsoft Forms web part

**How to Embed:**
1. Create your quiz at [forms.microsoft.com](https://forms.microsoft.com)
2. Click **Share** → **Link** → **Copy**
3. On your SharePoint page, add the **Microsoft Forms** web part
4. Paste the URL and configure display options

**Limitations:**
- Limited visual customization
- No advanced interactivity (sliders, charts)
- Cannot run custom logic
- Not suitable for complex data visualization

**IT Permissions Required:** None

**References:**
- [Microsoft Support - Add Quiz to SharePoint](https://support.microsoft.com/en-us/office/add-content-to-your-page-using-the-embed-web-part-721f3b2f-437f-45ef-ac4e-df29dba74de8)
- [SharePoint Sapiens Guide](https://www.sharepointsapiens.com/help/documentation/add-forms-quiz-sharepoint/)

---

### 3.2 Microsoft Sway - Interactive Presentations

**Best For:** Interactive tutorials, newsletters, story-based learning content

Sway creates scrollable, interactive web experiences that adapt to any screen size.

**Capabilities:**
- Drag-and-drop content creation
- Embed videos, images, tweets, maps
- Pull assets from OneDrive and SharePoint
- Embed Office docs, Power BI visuals, Forms
- Real-time co-authoring
- Auto-responsive design

**How to Embed:**
1. Create your Sway at [sway.cloud.microsoft](https://sway.cloud.microsoft/)
2. Click **Share** → Get embed code
3. Use the **Embed** web part on SharePoint
4. Paste the iframe code

**Limitations:**
- No corporate branding enforcement
- Limited export options
- Microsoft ended new audio/video uploads (must embed from OneDrive/Stream)
- Cannot run custom JavaScript

**IT Permissions Required:** None (Sway is part of Microsoft 365)

**References:**
- [Microsoft Sway](https://sway.cloud.microsoft/)
- [Kaufman IT Guide](https://kaufmanit.com/sway-another-hidden-gem-in-365/)

---

### 3.3 Embed Web Part - iFrames from Approved Sources

**Best For:** Embedding external interactive content (YouTube, external apps)

The Embed web part allows embedding content via iframes from approved domains.

**Capabilities:**
- Embed YouTube, Vimeo videos
- Embed external web applications
- Display content from approved third-party sites
- Supports `<iframe>` code

**Critical Limitations:**
- **No `<script>` tags** - only `<iframe>`
- Only works with **HTTPS** sources
- Source website must allow embedding (X-Frame-Options)
- Domain must be on the **allowed list** (see Section 7)

**Default Approved Domains Include:**
- YouTube, Vimeo
- Microsoft services (Forms, Power BI, Stream)
- Various social media embeds

**IT Permissions Required:** None for default domains; Site Collection Admin for adding custom domains

**References:**
- [Microsoft Support - Embed Web Part](https://support.microsoft.com/en-us/office/add-content-to-your-page-using-the-embed-web-part-721f3b2f-437f-45ef-ac4e-df29dba74de8)
- [Allow or Restrict Embedding](https://support.microsoft.com/en-us/office/allow-or-restrict-the-ability-to-embed-content-on-sharepoint-pages-e7baf83f-09d0-4bd1-9058-4aa483ee137b)

---

## 4. Low-Code Solutions (Some IT Coordination)

### 4.1 Power Apps - Custom Interactive Applications

**Best For:** Complex interactive forms, data entry, calculations, custom business logic

Power Apps allows creating full-featured applications that embed seamlessly into SharePoint.

**Capabilities:**
- Custom forms with any input types
- Calculations and conditional logic
- Connect to SharePoint lists, Excel, SQL
- Interactive dashboards
- Custom buttons and navigation
- Mobile-responsive design

**Quiz Example Architecture:**
```
┌─────────────────────────────────────────────────────────────┐
│                      Power App Canvas                        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Questions  │  │   Answers   │  │   Results   │         │
│  │    List     │──│    Form     │──│   Screen    │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│         ▲                                   │               │
│         │         SharePoint Lists          │               │
│         └───────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

**How to Embed:**
1. Create app in Power Apps
2. Share the app and copy the App ID/URL
3. Add **Power Apps** web part to SharePoint page
4. Paste the app link

**Licensing Considerations:**
| Data Source | License Required |
|-------------|------------------|
| SharePoint only | Included in M365 |
| Dataverse, SQL, custom connectors | Premium Power Apps license |

**IT Permissions Required:**
- None for basic apps with SharePoint data
- IT coordination for premium connectors
- App sharing permissions

**References:**
- [DataBear - Embed Power Apps in SharePoint](https://databear.com/embed-power-apps-sharepoint/)
- [SPGuides - PowerApps Quiz App](https://www.spguides.com/powerapps-quiz-app/)
- [Microsoft Community - Quiz/Survey with Power Apps](https://techcommunity.microsoft.com/t5/sharepoint/build-a-quiz-survey-using-sharepoint-amp-power-apps-which-allow/td-p/3609789)

---

### 4.2 Viva Learning - Training Content Hub

**Best For:** Formal training programs, course management, learning tracking

Viva Learning is Microsoft's dedicated learning experience platform integrated with Teams and SharePoint.

**Capabilities:**
- Centralized learning content from multiple sources
- SharePoint folder integration for custom content
- Progress tracking
- Social learning features
- Integration with LinkedIn Learning, Microsoft Learn
- User-generated content in Teams tabs

**How to Add Custom Content:**
1. Admin configures SharePoint as a content source in M365 Admin Center
2. Learning Service creates a "Learning App Content Repository" list
3. Add links to SharePoint folders containing learning content
4. Content appears in Viva Learning for all users

**Licensing:**
| Version | Cost | Features |
|---------|------|----------|
| Basic | Included in M365 E3/E5 | 125 LinkedIn Learning courses, Microsoft Learn |
| Full | $4/user/month | All integrations, full tracking |
| Viva Suite | $9/user/month | All Viva modules |

**IT Permissions Required:**
- Knowledge Admin role to configure SharePoint integration
- SharePoint Admin for folder structure setup

**References:**
- [Microsoft Learn - Viva Learning Overview](https://learn.microsoft.com/en-us/viva/learning/overview-viva-learning)
- [Add SharePoint as Content Source](https://learn.microsoft.com/en-us/viva/learning/configure-sharepoint-content-source)
- [VisualSP Guide](https://www.visualsp.com/blog/microsoft-viva-learning/)

---

### 4.3 H5P Interactive Content

**Best For:** Rich interactive learning objects (interactive videos, presentations, quizzes, simulations)

H5P is an open-source content authoring framework supporting 50+ interactive content types.

**Content Types Include:**
- Interactive videos with embedded questions
- Course presentations with navigation
- Drag-and-drop activities
- Hotspot images
- Timeline visualizations
- Memory games
- Branching scenarios

**Integration Options:**

| Option | Cost | Integration Method |
|--------|------|-------------------|
| H5P.com (SaaS) | From $570/year | Direct embed, OneNote integration |
| Self-hosted (WordPress/Drupal) | Free | Embed via iframe in SharePoint |
| LMS Integration (Moodle, etc.) | Varies | LTI connector |

**SharePoint Integration Workaround:**
1. Host H5P content on WordPress or H5P.com
2. Get the embed iframe code
3. Add the hosting domain to SharePoint's allowed iframe domains
4. Use Embed web part with iframe code

**IT Permissions Required:**
- Site Collection Admin to whitelist H5P hosting domain
- Or external hosting setup

**References:**
- [H5P.org](https://h5p.org/)
- [H5P Content Types](https://h5p.org/content-types-and-applications)
- [Microsoft Tech Community - H5P Teams Integration](https://techcommunity.microsoft.com/discussions/microsoftteamsforeducation/h5p-interactive-content-teams-integration/2043265)

---

## 5. Developer Solutions (IT Approval Required)

### 5.1 SharePoint Framework (SPFx) Custom Web Parts

**Best For:** Full custom interactivity, complex visualizations, enterprise-grade solutions

SPFx is Microsoft's **official and recommended** approach for custom SharePoint development.

**Capabilities:**
- **Full JavaScript execution** within governed framework
- Use any framework (React, Vue, Angular)
- Access SharePoint data via APIs
- Data visualization with Chart.js, D3.js
- Custom interactive components
- Mobile-responsive design
- Audience targeting

**Key Advantages:**
- Runs in page context (no iframes)
- Full access to SharePoint APIs
- Governed and auditable
- Version controlled
- Can be deployed tenant-wide or to specific sites

**Development Requirements:**
```
Prerequisites:
├── Node.js (LTS version)
├── npm or yarn
├── Yeoman generator (@microsoft/sharepoint)
├── TypeScript knowledge
├── React (recommended) or other framework
└── Visual Studio Code or similar IDE
```

**Deployment Process:**
```
Development ──► Package (.sppkg) ──► App Catalog ──► Approval ──► Deploy
     │                                    │              │
     │              IT Admin uploads to   │   IT Admin   │
     └──── Developer builds ─────────────►│   reviews    │
                                          │   & approves │
                                          └──────────────┘
```

**IT Permissions Required:**
- **Tenant Admin** or **SharePoint Admin**: Create/manage App Catalog
- **Site Collection Admin**: Deploy to specific sites
- **API Permission Approval**: For solutions requiring Graph API access

**Getting Started:**
```bash
# Install Yeoman and SPFx generator
npm install -g yo @microsoft/generator-sharepoint

# Create new project
yo @microsoft/sharepoint
```

**References:**
- [Microsoft Learn - SPFx Overview](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/sharepoint-framework-overview)
- [Build Your First Web Part](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/web-parts/get-started/build-a-hello-world-web-part)
- [PnP SPFx Samples](https://pnp.github.io/sp-dev-fx-webparts/)
- [GitHub - SPFx Web Parts](https://github.com/pnp/sp-dev-fx-webparts)

---

### 5.2 PnP Modern Script Editor Web Part

**Best For:** Quick HTML/CSS/JS solutions, migrating classic page scripts

The community-built PnP Script Editor brings Script Editor functionality to modern pages as an SPFx solution.

**Capabilities:**
- Insert arbitrary HTML, CSS, JavaScript
- jQuery support
- JSOM (JavaScript Object Model) support
- Audience targeting (SharePoint Groups, Entra Groups)
- CSP-compliant script loading (as of SPFx 1.20.1)

**Important Considerations:**
- Must be deployed via App Catalog (IT approval required)
- Security responsibility shifts to content authors
- Not officially supported by Microsoft
- Requires governance policies

**Installation:**
1. Download `.sppkg` from [GitHub releases](https://github.com/pnp/sp-dev-fx-webparts/blob/main/samples/react-script-editor/README.md)
2. IT Admin uploads to Tenant App Catalog
3. Deploy to sites or tenant-wide
4. Users can add "Script Editor" web part to pages

**IT Permissions Required:**
- **SharePoint Admin**: Upload to App Catalog, approve deployment
- **Site Collection Admin**: Enable on specific sites

**References:**
- [GitHub - React Script Editor](https://github.com/pnp/sp-dev-fx-webparts/blob/main/samples/react-script-editor/README.md)
- [HANDS ON SharePoint Guide](https://sharepoint.handsontek.net/2023/03/15/use-script-editor-modern-sharepoint-sites/)

---

### 5.3 Microsoft Graph API for Page Creation

**Best For:** Automated page generation, programmatic content deployment

The Graph API allows creating SharePoint pages programmatically with HTML content.

**Capabilities:**
- Create, read, update, delete pages
- Add web parts programmatically
- Create news posts automatically
- Template-based page generation
- Integration with Power Automate

**API Endpoint:**
```
POST https://graph.microsoft.com/v1.0/sites/{site-id}/pages
```

**Example - Create Page with HTML:**
```json
{
  "@odata.type": "#microsoft.graph.sitePage",
  "name": "interactive-content.aspx",
  "title": "Interactive Content",
  "pageLayout": "article",
  "canvasLayout": {
    "horizontalSections": [{
      "columns": [{
        "webparts": [{
          "@odata.type": "#microsoft.graph.textWebPart",
          "innerHtml": "<p><b>Hello!</b></p>"
        }]
      }]
    }]
  }
}
```

**Limitations:**
- Only **supported web parts** can be added via API
- HTML content limited to what textWebPart supports
- No arbitrary JavaScript injection

**IT Permissions Required:**
- **Sites.ReadWrite.All** permission in Entra ID
- Application registration and consent

**References:**
- [Microsoft Learn - Create SharePoint Page](https://learn.microsoft.com/en-us/graph/api/sitepage-create)
- [Office 365 IT Pros Guide](https://office365itpros.com/2025/01/14/sharepoint-pages-api/)
- [Microsoft 365 Developer Blog](https://devblogs.microsoft.com/microsoft365dev/microsoft-graph-api-for-sharepoint-pages-is-now-generally-available/)

---

## 6. Third-Party Tools

### 6.1 ShortPoint Code Editor Web Part (FREE)

**Best For:** Adding custom HTML/CSS/JS without full SPFx development

ShortPoint offers a **free** Code Editor web part that allows inserting custom code on modern pages.

**Features:**
- Separate fields for HTML, CSS, JavaScript
- Syntax highlighting and error detection
- Real-time preview
- **Sandbox Mode** (runs in isolated iframe)
- Import/export code snippets
- Device visibility controls (show/hide on mobile, etc.)
- Emergency disable (`?spdisablecode=1` URL parameter)

**Security Features:**
- Sandbox mode prevents code from affecting other page elements
- Emergency kill switch for broken code
- IT can control who can add the web part

**Installation:**
1. Download from [ShortPoint GitHub](https://github.com/ShortPoint/code-webpart)
2. IT Admin uploads to App Catalog
3. Deploy to tenant or specific sites

**IT Permissions Required:**
- **SharePoint Admin**: App Catalog deployment
- Optional: Site-level restrictions on who can use it

**References:**
- [ShortPoint Code Web Part (Free)](https://www.shortpoint.com/code-webpart)
- [GitHub Repository](https://github.com/ShortPoint/code-webpart)
- [Support Documentation](https://support.shortpoint.com/support/solutions/articles/1000327247-adding-sharepoint-custom-codes-get-started-with-the-shortpoint-code-editor)

---

### 6.2 ShortPoint Design Suite (PAID)

**Pricing:** $2,800 one-time service fee (includes implementation)

**Additional Features Beyond Free Code Editor:**
- Drag-and-drop design elements
- Pre-built templates
- Advanced components
- Professional design support

**References:**
- [ShortPoint Pricing](https://www.shortpoint.com/pricing/)

---

### 6.3 BindTuning Script Editor

Another third-party option for adding scripts to modern pages.

**References:**
- [BindTuning Blog](https://bindtuning.com/resources/blog/a-script-editor-for-modern-pages)

---

## 7. IT Permissions Reference Guide

### Permission Levels Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                     PERMISSION HIERARCHY                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Global Administrator                                                │
│         │                                                            │
│         ▼                                                            │
│  SharePoint Administrator ◄── Can manage App Catalog                │
│         │                     Can enable custom scripts              │
│         │                     Can manage CSP trusted sources         │
│         ▼                                                            │
│  Site Collection Administrator ◄── Can configure HTML Field Security│
│         │                          Can deploy apps to site           │
│         │                          Can whitelist iframe domains      │
│         ▼                                                            │
│  Site Owner ◄── Can add web parts to pages                          │
│         │                                                            │
│         ▼                                                            │
│  Site Member ◄── Can view/use interactive content                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Specific Permission Requirements by Task

| Task | Required Role | How to Request |
|------|--------------|----------------|
| Deploy SPFx solution to App Catalog | SharePoint Admin | IT ticket, business justification |
| Enable custom scripts on a site | SharePoint Admin | IT ticket (note: resets every 24 hours) |
| Whitelist iframe domain | Site Collection Admin | May be able to self-serve |
| Add trusted script sources (CSP) | SharePoint Admin | IT ticket |
| Create Power Apps with premium connectors | Power Platform Admin | License request |
| Configure Viva Learning | Knowledge Admin | IT coordination |

### How to Request Custom Script Enablement

If your organization requires custom scripts, here's what IT needs to do:

**Via SharePoint Admin Center:**
1. Go to SharePoint Admin Center
2. Navigate to **Sites** → **Active sites**
3. Select the site
4. **Settings** tab → **Custom Scripts** → **Edit**
5. Select "Allowed"
6. Save

**Via PowerShell:**
```powershell
# Connect to SharePoint Online
Connect-SPOService -url https://yourtenant-admin.sharepoint.com

# Enable custom scripts
Set-SPOsite <SiteURL> -DenyAddAndCustomizePages 0
```

**Important:** As of November 2024, Microsoft **resets custom scripts to disabled every 24 hours**. To delay this:
```powershell
Set-SPOTenant -DelayDenyAddAndCustomizePagesEnforcement $True
```

---

### Configuring HTML Field Security (iframe Whitelist)

**For Site Collection Admins:**

1. Navigate to: `https://yoursite.sharepoint.com/_layouts/15/HtmlFieldSecurity.aspx`
2. Or: **Site Settings** → **Site Collection Administration** → **HTML Field Security**

**Options:**
- Block all iframes
- Allow from any domain (not recommended)
- Allow from specific domains (add to whitelist)

**To add a domain:**
1. Select "Allow contributors to insert iframes only from the following domains"
2. Enter the domain (e.g., `h5p.com`)
3. Click **Add**
4. Save

---

## 8. Content Security Policy (CSP) - Critical 2026 Changes

### Timeline

| Date | Status |
|------|--------|
| Now - Feb 2026 | CSP in **report-only mode** (scripts not blocked, violations logged) |
| **March 1, 2026** | **CSP enforcement begins** - non-compliant scripts blocked |
| June 1, 2026 | Deadline for 90-day delay option |

### What This Means

Starting March 1, 2026, SharePoint will **block scripts** from sources not on the trusted list. This affects:

- SPFx solutions loading external scripts
- Inline scripts (will be blocked)
- Third-party script sources

### How to Prepare

**1. Test Your Solutions Now:**
Add `?csp=enforce` to any SharePoint page URL to test CSP enforcement:
```
https://yoursite.sharepoint.com/sites/test/SitePages/Home.aspx?csp=enforce
```

**2. Check for Violations:**
- Open browser DevTools (F12)
- Look for CSP violation messages in Console
- Messages start with "Loading the script violates..." or "Executing inline script violates..."

**3. Add Trusted Script Sources:**
IT Admins can add trusted sources:
1. SharePoint Admin Center → **Advanced** → **Script sources**
2. Add required external domains
3. Note: Wildcards like `*` or `*.domain` are not allowed
4. Maximum 300 entries

**4. Request a Delay (if needed):**
```powershell
Set-SPOTenant -DelayContentSecurityPolicyEnforcement $true
```
This delays enforcement until June 1, 2026.

### Monitoring Violations

Violations are logged to **Microsoft Purview**:
1. Microsoft 365 Admin Center → Purview
2. **Audit** → **Search**
3. Search for activity: "Violated Content Security Policy"

**References:**
- [Microsoft Tech Community - CSP Enforcement](https://techcommunity.microsoft.com/blog/spblog/sharepoint-online-content-security-policy-csp-enforcement-dates-and-guidance/4472662)
- [Microsoft Learn - CSP Support](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/content-secursy-policy-trusted-script-sources)
- [Voitanos CSP Guide](https://www.voitanos.io/blog/sharepoint-online-content-security-policy-rollout-suggestions/)

---

## 9. Comparison Matrix

### Feature Comparison

| Solution | JavaScript Support | IT Approval Required | Complexity | Best Use Case |
|----------|-------------------|---------------------|------------|---------------|
| **Microsoft Forms** | No | None | Very Low | Simple quizzes, surveys |
| **Microsoft Sway** | No | None | Low | Interactive presentations |
| **Embed Web Part** | No (iframe only) | Domain whitelist | Low | External content |
| **Power Apps** | Limited (formulas) | Low-Medium | Medium | Interactive forms, data apps |
| **Viva Learning** | No | Medium | Medium | Training programs |
| **H5P** | Yes (iframe) | Domain whitelist | Medium | Rich learning interactions |
| **ShortPoint Code Editor** | Yes | App Catalog | Medium | Quick custom code |
| **PnP Script Editor** | Yes | App Catalog | Medium | Script migration |
| **SPFx Custom Web Part** | Full | App Catalog | High | Enterprise solutions |

### Cost Comparison

| Solution | Cost |
|----------|------|
| Microsoft Forms | Included in M365 |
| Microsoft Sway | Included in M365 |
| Embed Web Part | Included |
| Power Apps (SharePoint data) | Included in M365 |
| Power Apps (Premium) | $20/user/month |
| Viva Learning (Basic) | Included in M365 E3/E5 |
| Viva Learning (Full) | $4/user/month |
| H5P (Self-hosted) | Free |
| H5P.com (SaaS) | From $570/year |
| ShortPoint Code Editor | Free |
| ShortPoint Design Suite | $2,800 one-time |
| PnP Script Editor | Free |
| SPFx Custom Development | Developer time |

---

## 10. Recommended Approaches by Use Case

### Use Case 1: Simple Knowledge Quizzes

**Recommended:** Microsoft Forms
```
Effort: ●○○○○ (Very Low)
IT Involvement: None
Time to Implement: Minutes
```

**Steps:**
1. Create quiz in Microsoft Forms
2. Add Microsoft Forms web part to page
3. Embed quiz URL

---

### Use Case 2: Interactive Data Sliders/Charts

**Recommended Path A:** Power Apps (if data from SharePoint lists)
```
Effort: ●●●○○ (Medium)
IT Involvement: Low
Time to Implement: Hours to Days
```

**Recommended Path B:** SPFx Web Part with Chart.js/D3.js (for complex visualizations)
```
Effort: ●●●●○ (High)
IT Involvement: App Catalog approval
Time to Implement: Days to Weeks
```

---

### Use Case 3: Interactive Training Modules

**Option A:** Microsoft Sway + Forms (No IT approval)
```
Effort: ●●○○○ (Low)
```
- Use Sway for presentation flow
- Embed Forms quizzes at checkpoints
- Link Sways together for course structure

**Option B:** H5P (Rich interactions, requires IT)
```
Effort: ●●●○○ (Medium)
```
- Host H5P content externally
- IT whitelists domain
- Embed via iframe

**Option C:** Viva Learning + SharePoint (Formal LMS)
```
Effort: ●●●●○ (High initial setup)
```
- Full learning management
- Progress tracking
- Multiple content sources

---

### Use Case 4: Custom Interactive Widgets

**Recommended:** SPFx Custom Web Part or ShortPoint Code Editor

**For Quick Prototypes:**
1. Request ShortPoint Code Editor deployment
2. Write HTML/CSS/JS in editor
3. Use sandbox mode for safety

**For Production:**
1. Develop SPFx web part
2. Submit to IT for App Catalog deployment
3. Deploy to production sites

---

## 11. Implementation Roadmap

### Phase 1: Quick Wins (Week 1-2)

**No IT Approval Required:**

- [ ] Create quizzes using Microsoft Forms
- [ ] Build interactive presentations in Sway
- [ ] Identify existing approved embed domains
- [ ] Document learning content requirements

### Phase 2: IT Coordination (Week 2-4)

**Requires IT Communication:**

- [ ] Request HTML Field Security update for needed domains
- [ ] Evaluate Power Apps for interactive forms
- [ ] Discuss Viva Learning implementation
- [ ] Request CSP testing and compliance review

### Phase 3: Custom Development (Month 2+)

**Requires Development & IT Approval:**

- [ ] Submit business case for App Catalog deployment
- [ ] Evaluate ShortPoint Code Editor vs. SPFx
- [ ] Develop or commission SPFx web parts
- [ ] Create governance documentation

### Conversation Starters for IT

**Email Template:**

```
Subject: Request for SharePoint Interactive Content Capabilities

Hi [IT Contact],

I'm working on creating interactive learning content for [department/team]
and would like to discuss options for adding interactivity to our SharePoint
pages.

Specifically, I'm interested in:
1. Understanding our current allowed embed domains (HTML Field Security)
2. Exploring the possibility of deploying [ShortPoint Code Editor /
   PnP Script Editor] to the App Catalog
3. Discussing Content Security Policy preparation for March 2026

Could we schedule a brief call to discuss what's possible within our
security policies?

Best regards,
[Your name]
```

---

## 12. Sources and References

### Microsoft Official Documentation

- [Allow or Restrict Embedding Content](https://support.microsoft.com/en-us/office/allow-or-restrict-the-ability-to-embed-content-on-sharepoint-pages-e7baf83f-09d0-4bd1-9058-4aa483ee137b)
- [Embed Web Part](https://support.microsoft.com/en-us/office/add-content-to-your-page-using-the-embed-web-part-721f3b2f-437f-45ef-ac4e-df29dba74de8)
- [Script Editor Web Part - Where Is It?](https://support.microsoft.com/en-us/office/where-are-the-content-editor-and-script-editor-web-parts-in-sharepoint-ed6cc9ce-8b2a-480c-a655-1b9d7615cdbd)
- [Allow or Prevent Custom Script](https://learn.microsoft.com/en-us/sharepoint/allow-or-prevent-custom-script)
- [SPFx Overview](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/sharepoint-framework-overview)
- [Build Your First SPFx Web Part](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/web-parts/get-started/build-a-hello-world-web-part)
- [CSP Trusted Script Sources](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/content-secursy-policy-trusted-script-sources)
- [Viva Learning Overview](https://learn.microsoft.com/en-us/viva/learning/overview-viva-learning)
- [Graph API - Create SharePoint Page](https://learn.microsoft.com/en-us/graph/api/sitepage-create)

### Microsoft Community & Blogs

- [CSP Enforcement Dates and Guidance](https://techcommunity.microsoft.com/blog/spblog/sharepoint-online-content-security-policy-csp-enforcement-dates-and-guidance/4472662)
- [Microsoft 365 Developer Blog - Graph API for Pages](https://devblogs.microsoft.com/microsoft365dev/microsoft-graph-api-for-sharepoint-pages-is-now-generally-available/)
- [Interactive Quiz in SharePoint Discussion](https://techcommunity.microsoft.com/discussions/sharepoint_general/how-do-i-add-an-interactive-quiz-in-sharepoint/3886566)

### Community Resources

- [PnP SPFx Web Part Samples](https://pnp.github.io/sp-dev-fx-webparts/)
- [GitHub - SPFx Web Parts Repository](https://github.com/pnp/sp-dev-fx-webparts)
- [PnP Modern Script Editor](https://github.com/pnp/sp-dev-fx-webparts/blob/main/samples/react-script-editor/README.md)
- [ShortPoint Code Web Part](https://www.shortpoint.com/code-webpart)
- [ShortPoint GitHub](https://github.com/ShortPoint/code-webpart)

### Third-Party Guides

- [SharePoint Diary - Enable Custom Scripts](https://www.sharepointdiary.com/2017/12/how-to-enable-custom-script-in-sharepoint-online.html)
- [SharePoint Diary - HTML Field Security](https://www.sharepointdiary.com/2018/04/html-field-security-in-sharepoint-online.html)
- [HANDS ON SharePoint - Script Editor](https://sharepoint.handsontek.net/2023/03/15/use-script-editor-modern-sharepoint-sites/)
- [Voitanos - CSP Rollout Guide](https://www.voitanos.io/blog/sharepoint-online-content-security-policy-rollout-suggestions/)
- [Process Street - Add HTML to SharePoint](https://www.process.st/how-to/add-html-code-in-sharepoint-online-modern-page/)
- [DataBear - Embed Power Apps](https://databear.com/embed-power-apps-sharepoint/)

### Learning & Training

- [H5P.org - Interactive Content](https://h5p.org/)
- [H5P Content Types](https://h5p.org/content-types-and-applications)
- [SPGuides - PowerApps Quiz App](https://www.spguides.com/powerapps-quiz-app/)
- [VisualSP - Viva Learning Guide](https://www.visualsp.com/blog/microsoft-viva-learning/)

---

## Document Information

**Version:** 1.0
**Last Updated:** January 2026
**Author:** Research conducted for SharePoint interactive content implementation

**Disclaimer:** SharePoint features and policies change frequently. Always verify current capabilities with your IT department and Microsoft's official documentation before implementation.
