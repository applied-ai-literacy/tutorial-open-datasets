# Curating Ethical Open Datasets  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Open data enables collaboration, innovation, and transparency—but curating and publishing datasets responsibly requires care.  
This tutorial guides you through the process of preparing, describing, and releasing ethical open datasets using **Azure AI Vision**, **Excel**, and **GitHub**. You’ll assess data sensitivity, generate structured metadata with AI assistance, and publish datasets that meet ethical, legal, and accessibility standards.  
By the end, you’ll know how to create a reusable, well-documented dataset that balances openness with privacy, consent, and equity.

## What You’ll Learn
- Evaluate datasets for sensitivity, consent, and ethical risk.  
- Use **Azure AI Vision** to generate descriptive metadata automatically.  
- Review, edit, and validate metadata in **Excel**.  
- Publish datasets and metadata transparently on **GitHub**.  
- Reflect on ethical challenges in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).  

## Tools You’ll Use
- **Azure AI Vision** – to extract metadata and validate image or text content.  
- **Excel** – to clean, organize, and document metadata.  
- **GitHub** – to publish and version open datasets responsibly.  

## Prerequisites
- A Microsoft account with access to **Azure AI Vision** and **Excel**.  
- A dataset of images, text, or tabular records you have rights and consent to share.  
- Basic familiarity with open licensing and repository management.  

> **Before you start:** Microsoft will retire the Azure AI Vision image analysis service on September 25, 2028. This tutorial works until then.

## Hands-On Build

### Step 1 – Assess Data Sensitivity and Rights  
**What:** Review your dataset for personally identifiable information (PII), cultural sensitivity, or consent restrictions.  
**Why:** Identifying risk early ensures ethical publication and compliance with legal and institutional standards.  
**Validate:** Each dataset entry is categorized as *Open*, *Restricted*, or *Sensitive*, with justification notes in Excel.

### Step 2 – Prepare the Dataset in Excel  
**What:** Create a new spreadsheet listing all files or records with columns for filename, type, description, and rights.  
**Why:** Structured data ensures traceability and supports later metadata automation.  
**Validate:** Each row contains complete and accurate file-level details.

### Step 3 – Generate Metadata with Azure AI Vision  
**What:** Upload or connect your dataset to **Azure AI Vision** and run image or text analysis to extract tags, descriptions, and content summaries.  
**Why:** AI-assisted metadata creation accelerates description and improves discoverability.  
**Validate:** The output includes accurate fields such as “tags,” “captions,” and “confidence scores.”

### Step 4 – Review and Edit Metadata in Excel  
**What:** Import Azure output into Excel and review for relevance, accuracy, and bias.  
**Why:** Human validation corrects AI misinterpretations and ensures cultural sensitivity.  
**Validate:** All AI-generated fields are checked, edited where necessary, and approved for publication.

### Step 5 – Add Licensing and Provenance Information  
**What:** In Excel, add columns for `License`, `Source`, and `Creator Attribution`.  
**Why:** Provenance and license details clarify permissions and support transparent reuse.  
**Validate:** Each entry lists a valid license (e.g., CC BY 4.0) and data provenance details.

### Step 6 – Create a Metadata Summary File  
**What:** Export the validated spreadsheet as a `metadata.csv` file.  
**Why:** A machine-readable metadata file ensures interoperability and discoverability across platforms.  
**Validate:** The file opens without errors and displays consistent column headers.

### Step 7 – Publish the Dataset on GitHub  
**What:** Create a new GitHub repository named after your dataset and upload the data and metadata files.  
**Why:** Publishing on GitHub promotes transparency and enables version control for ongoing improvement.  
**Validate:** The repository contains `README.md`, `metadata.csv`, a `LICENSE` file, and sample data files.

### Step 8 – Add Documentation and Attribution  
**What:** In the repository README, include project context, contributor names, ethical review details, and citation format.  
**Why:** Clear documentation supports reproducibility and acknowledges all contributors.  
**Validate:** The README follows open data best practices and provides accessible summary information.

### Step 9 – Reflect on Ethics and Accessibility  
**What:** In `/deliverables/REFLECTION.md`, write a short reflection discussing consent, sensitivity, and the ethical decisions behind your dataset.  
**Why:** Reflection encourages continuous improvement and accountability in open data publishing.  
**Validate:** The reflection discusses at least one challenge related to privacy, bias, or inclusion.

## Responsible AI Checklist
| Principle | Dataset Question |
|------------|------------------|
| **Bias** | Does the dataset overrepresent or underrepresent any group? |
| **Consent** | Was permission granted for all data included in the collection? |
| **Provenance** | Are data origins, transformations, and creators clearly documented? |
| **Accessibility** | Are data and metadata usable with assistive technologies? |
| **Contextual Risk** | Could publication cause harm or misinterpretation? |

## Validate & Troubleshoot
- **Metadata errors?** Ensure consistent column naming and UTF-8 encoding in the CSV export.  
- **Azure Vision outputs irrelevant tags?** Refine the prompt or filter confidence levels below 0.7.  
- **License conflicts?** Recheck each dataset element’s source terms before public upload.  
- **Accessibility gaps?** Add text alternatives for media and test screen-reader compatibility on GitHub.  

## Deliverable Checklist
- [ ] Dataset reviewed for consent and sensitivity.  
- [ ] Metadata generated with Azure AI Vision.  
- [ ] Metadata validated and licensed in Excel.  
- [ ] Dataset published with documentation on GitHub.  
- [ ] Reflection written in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
