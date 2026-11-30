---
permalink: /research/
title: "Research"
author_profile: true
---

Featured study
------

### [TODO: study title, e.g., "Where do Nepali students get lost? A usability study of international university websites"]

*In progress. Write-up coming December 2026.*

This study tests the kind of international student website I designed for [AHUT](/projects/ahut/) with the people it was built for: students in Nepal applying to universities abroad.

#### Research question
[TODO: State the one question the study answers, e.g., which tasks Nepali applicants fail on international university websites, and why.]

#### Participants
[TODO: Who took part, how many, how they were recruited, and what they had in common (e.g., planning to apply abroad, first-generation applicants). Use real counts only.]

#### Method
[TODO: Describe the protocol: think-aloud tasks, task success, time on task, SUS questionnaire, short interview. Name the websites tested and the tasks given.]

#### Findings
[TODO: 3–5 findings, each backed by the data (task success rates, SUS scores, recurring quotes from participants).]

#### Design implications
[TODO: What universities should change on their international pages, tied to each finding.]

#### Limitations
[TODO: Sample size, recruitment bias, lab vs. real setting, websites chosen, single researcher coding the data.]

#### What I'd study next
[TODO: 1–2 follow-up research questions the findings raised.]

{% assign study_pdf = site.static_files | where: "path", "/files/usability-study.pdf" | first %}{% if study_pdf %}[Full write-up (PDF)]({{ site.baseurl }}/files/usability-study.pdf){% else %}Full write-up (PDF): coming December 2026.{% endif %}

Open questions I want to study
------

Each question below came from a problem I ran into while designing. The linked project explains where it came from.

### 1. Trust in AI for high-stakes decisions

- **How do students decide whether to trust an AI-supported study plan for a high-stakes exam?** Which cues (progress data, explanations, source of the content) raise or lower that trust? *Raised by [CSCA.AI](/projects/csca/).*
- **What makes an applicant accept or override an AI recommendation about where to apply?** How do the applicant's own goals, cost concerns and family input interact with the recommendation? *Raised by [WiseAdmit](/projects/wiseadmit/).*

### 2. Designing for the Global South

- **Where do applicants from Nepal fail when they use university websites built for other audiences, and which failures come from content rather than layout?** *Raised by [AHUT](/projects/ahut/), and tested in the featured study above.*
- **How do applicants who cannot visit a campus build a picture of daily life and costs from a website, and which information do they treat as most credible?** *Raised by [CZIMT](/projects/czimt/).*

### 3. Usability of complex systems for non-experts

- **What errors do non-technical staff make when managing course content in an admin CMS, and which interface patterns prevent them?** *Raised by the admin CMS in [CSCA.AI](/projects/csca/).*
- **When a first-time visitor scans an organization's website, how quickly can they tell what it does and where to go, and how does navigation structure change that?** *Raised by [Lumino Technology](/projects/lumino/).*
