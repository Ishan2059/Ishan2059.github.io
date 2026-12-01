---
title: "NUAA Student Portal: Applying to a university in China from abroad"
excerpt: "International students applying to an aerospace university in China had to get through a long application full of rules, uploads and a payment, with no one nearby to ask when something went wrong."
collection: portfolio
order: 3
permalink: /projects/nuaa/
---

## The problem

International students applying to NUAA, an aerospace and engineering university in Nanjing, China, have to fill in a long application with strict rules, many documents and a fee, and one missed detail or failed upload can cost them a place they have no one nearby to ask about.

## What made it hard

- **The form is long, and most of it depends on who you are.** A student who has studied in China before, is under 19, is applying to a Chinese-taught programme or already lives in China needs different questions and documents from everyone else.
- **Small mistakes have big consequences.** A passport that expires too soon or the wrong language certificate can sink an application weeks later.
- **Things fail halfway.** Uploads drop on a weak connection. Payments get declined. People close the tab and come back days later.
- **Many applicants work in a second language.** Labels and error messages have to make sense to someone reading carefully in English.

## What I did to understand it

I started with the admission rules and worked backwards. For every section of the application I listed what the university needs, which questions only apply to some students, and which answers change what comes next. I mapped those form dependencies before drawing screens, so the review page and the error states came from the same map as the form itself.

## Key decisions and why

1. **I chose to make students pick their entry pathway before the form starts over asking about it inside the form**, because direct entry and foundation entry lead to different requirements, time and cost. The foundation card shows the extra six months and CNY 8,400 up front, so nobody finds out after they've applied.

![Choose your application pathway: direct entry or foundation entry](/images/projects/nuaa-pathway.jpg)
*Students choose between direct and foundation entry first, and they see the extra time and cost before they commit.*

2. **I chose to check answers as students type over saving all the errors for the end**, because a problem is easiest to fix the moment it happens. If a passport has less than six months left, the field says so right there and asks for the renewed one.

![Passport and visa step showing an expiry date warning](/images/projects/nuaa-passport.jpg)
*The expiry check catches a passport that would block the visa, while the student still has it in hand.*

3. **I chose to keep the student's work safe through every failure over making them start again**, because losing an hour of form-filling is how people give up. Files they already uploaded carry over. A failed upload says what went wrong and how to retry. A declined payment says the application is saved.

![Documents step with a failed upload message](/images/projects/nuaa-upload.jpg)
*A failed upload explains itself in plain words and leaves everything else in place.*

![Payment wasn't completed screen telling the student their application is saved](/images/projects/nuaa-payment.jpg)
*When payment fails, the first thing the student reads is that nothing is lost.*

## Outcome

I designed the full journey in Figma: exploring programmes with filters, programme details, the pathway choice, a six-section application form (personal details, contact and address, passport and visa, education and language, people and funding, documents), payment, save and exit, and a final review where each section can be opened and edited before submitting.

## What I'd study next

- When people fill in a long, high-stakes form in a second language, which mistakes do inline warnings actually prevent, and which ones do they just move somewhere else?
- After an upload or payment fails, what makes someone trust that their work is saved and keep going instead of starting over or giving up?

---

**Role:** Designer · **Scope:** student portal, application form, payment and review flows
