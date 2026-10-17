# Improve Your Business with Excellent Customer Service

A one-day WSQ course on collecting and analysing customer feedback and turning it into practical service improvements, built around nine real-world Singapore case studies.

| Course detail | Information |
|---|---|
| Course code | `TGS-2025056191` |
| Programme | WSQ — Skills Framework TSC Customer Service Innovation Management (`EPW-CEX-3034-1.1`) |
| Duration | 1 day / 8 hours (including 1 hour of assessment) |
| Registration | [View course details and register](https://www.tertiarycourses.com.sg/wsq-improve-your-business-with-excellent-customer-service.html) |
| Funding | Up to 70% course-fee funding for eligible learners and employers. Eligibility and terms apply; confirm current terms on the registration page. |
| Current courseware | v2.0 |
| LMS / TMS | [lms-tms.tertiaryinfotech.com](https://lms-tms.tertiaryinfotech.com/) |

## About the course

Learners explore what customers need and expect across in-person, phone, email and chat channels, practise service attitude and positive language, and then use customer and operational feedback to generate return business, recover difficult customers and decide when to escalate. Activities are case studies and role plays with a scenario, discussion questions, step-by-step procedure, trainer debrief and self-check.

---

## Learning outcomes

| | Outcome |
|---|---|
| **LO1** | Collect and analyse customer feedback to assess needs and expectations using effective communication principles. |
| **LO2** | Identify and recommend areas for improvement based on customer feedback and operational insights. |

## Skills Framework mapping

| Code | Ability | | Code | Knowledge |
|---|---|---|---|---|
| **A1** | Carry out collection of customer feedback on service | | **K1** | Principles of effective communication |
| **A2** | Determine customer's needs and expectations in relation to products and services | | **K2** | Customer feedback channels |
| **A3** | Determine areas of improvement as per customer feedback | | **K3** | Operation and process personnel feedback channels |

---

## Topics covered

**LU1 — Customer's Needs and Feedback** (LO1 · K1, K2, A1, A2 · 4 h)

| Topic | Title |
|---|---|
| 1 | Understanding Customers & Customer Service |
| 2 | Establishing Your Service Attitude |
| 3 | Identifying and Addressing Customer Needs |
| 4 | In-Person Customer Service |
| 5 | Customer Service Over the Phone |
| 6 | Customer Service via Email and Chat |

**LU2 — Improving Customer's Needs Based on Feedback** (LO2 · K3, A3 · 3 h)

| Topic | Title |
|---|---|
| 7 | Generating Return Business from Feedback |
| 8 | Recovering Difficult Customers |
| 9 | Understanding When to Escalate |

---

## Repository layout

```
courseware/
├── courseware/          the deliverables
│   ├── Improve Your Business with Excellent Customer Service-v2.0.pptx   111-slide deck (+ PDF)
│   ├── LP-Improve Your Business with Excellent Customer Service.docx     Lesson Plan, 9 pp (+ PDF)
│   └── LG-Improve Your Business with Excellent Customer Service.docx     Learner Guide, 39 pp (+ PDF)
├── activities/          9 case-study activities — one folder each, containing
│                        the brief (.md + .pdf), a reflection worksheet (.pdf),
│                        and for the 6 role plays an observer checklist (.pdf)
├── assets/              brand graphics (generated, matplotlib) + logo
├── build/               the single-source build pipeline
└── .env                 courseware + Drive links
```

> The `assessment/` folder (OQ + RP question papers and answer keys) is **trainer-only and
> deliberately excluded** from this repository.

---

## The activities

Nine real-world Singapore case studies. Each has a **scenario**, **discussion questions**, a
detailed **step-by-step**, a trainer **debrief** and a **self-check** standard.

| # | Activity | Topic | Format | Min | Checklist |
|---|---|---|---|---|---|
| 1 | [Mapping the Service Chain at a Singapore Bank Branch](activities/activity-01-mapping-the-service-chain-at-a-singapore-bank-branch/) | 1 | Case Study + Peer Sharing | 20 | — |
| 2 | [Attitude and Positive Language at a Changi Airport Service Counter](activities/activity-02-attitude-and-positive-language-at-a-changi-airport-service-c/) | 2 | Role Play + Peer Sharing | 15 | ✅ |
| 3 | [Diagnosing Customer Needs at a Growing SME — TechNova Account Review](activities/activity-03-diagnosing-customer-needs-at-a-growing-sme-technova-account-/) | 3 | Case Study + Role Play | 20 | ✅ |
| 4 | [The Walk-In Interruption — Retail Service Counter, Bugis](activities/activity-04-the-walk-in-interruption-retail-service-counter-bugis/) | 4 | Role Play | 15 | ✅ |
| 5 | [The Angry Delivery Call — Logistics Hotline](activities/activity-05-the-angry-delivery-call-logistics-hotline/) | 5 | Role Play | 15 | ✅ |
| 6 | [Rewriting the Refund Email — E-Commerce Support Inbox](activities/activity-06-rewriting-the-refund-email-e-commerce-support-inbox/) | 6 | Case Study + Practical Writing | 15 | — |
| 7 | [Closing the Loop — F&B Chain Losing Repeat Customers](activities/activity-07-closing-the-loop-f-b-chain-losing-repeat-customers/) | 7 | Case Study + Group Presentation | 20 | — |
| 8 | [Service Recovery Under Pressure — The Wedding Catering Failure](activities/activity-08-service-recovery-under-pressure-the-wedding-catering-failure/) | 8 | Role Play + Case Study | 15 | ✅ |
| 9 | [Drawing the Line — Escalation and Abuse at a Service Counter](activities/activity-09-drawing-the-line-escalation-and-abuse-at-a-service-counter/) | 9 | Role Play + Decision Exercise | 15 | ✅ |

Every folder also carries a **reflection worksheet** (used after the debrief, to transfer the
activity to the learner's own workplace). The six role-play activities additionally carry a
one-page **observer checklist** whose criteria are taken from that activity's own debrief points —
so what the observer scores is exactly what the trainer debriefs and what the assessor looks for
in the Role Play assessment.

See [`activities/README.md`](activities/README.md) for the full index and the activity → assessment mapping.

---

## Assessment

| Instrument | Format | Duration | Mapping |
|---|---|---|---|
| **Oral Questioning (OQ)** | 3 open-ended questions, individual, open book | 30 min | K1, K2, K3 |
| **Role Play (RP)** | 2 simulated customer interactions, individual, open book | 30 min | A1, A2, A3 |

A minimum of **75% attendance** is required, and the candidate must be assessed **Competent in both
instruments**, to be eligible for funding. Oral Clarification of up to 10 minutes may be conducted
1:1 to close minor performance gaps; it is not counted in the assessment duration.

---

## Building the courseware

Everything is generated from a **single source of truth** — `build/course_data.py` plus
`build/data_domain1.py` and `build/data_domain2.py` — so the deck, Lesson Plan, Learner Guide and
the activity handouts can never drift apart.

```bash
cd build
python3 make_graphics.py        # brand graphics  -> assets/*.png
python3 build_slides.py         # slide deck      -> courseware/*.pptx
python3 build_lesson_plan.py    # lesson plan     -> courseware/LP-*.docx
python3 build_learner_guide.py  # learner guide   -> courseware/LG-*.docx
python3 build_activities.py     # activities      -> activities/activity-NN-*/
python3 build_assessment.py     # assessment      -> assessment/  (trainer-only)
```

Render the DOCX/PPTX to PDF and inject page-numbered tables of contents:

```bash
soffice --headless --convert-to pdf --outdir ../courseware ../courseware/*.docx ../courseware/*.pptx
python3 inject_toc.py "../courseware/LP-….docx" "../courseware/LP-….pdf" 2
```

### Design rules encoded in the build

- All-white slides, Arial, brand palette; footer with course · code · © · slide number.
- **No step-by-step procedure on the slides** — each activity gets a case-study briefing,
  discussion questions and a debrief. The detailed procedure lives only in the Learner Guide
  and the activity handouts.
- Admin order: *Briefing for Assessment* → *Assessment* → *Assessment Flow*; TRAQOM digital
  attendance appears at the **front and again at the end**.
- Restrained motion: content slides fade, section dividers push. Applied in one pass.

---

## Content sources

The approved legacy deck (v1) was used as the coverage floor, then deepened from current industry
practice: [Zendesk](https://www.zendesk.com/sg/blog/important-customer-service-skills/),
[Help Scout](https://www.helpscout.com/blog/customer-service-skills/),
[Qualtrics](https://www.qualtrics.com/articles/customer-experience/customer-service-skills/),
[SurveyMonkey](https://www.surveymonkey.com/learn/customer-feedback/15-qualities-good-customer-service/),
[Coursera](https://www.coursera.org/articles/customer-service-skills),
[Tidio](https://www.tidio.com/blog/customer-service-skills/),
[Intercom](https://www.intercom.com/learning-center/customer-service-skills),
[Indeed SG](https://sg.indeed.com/career-advice/resumes-cover-letters/customer-service-skills) and
[Global Response](https://www.globalresponse.com/blog/customer-service-skills/).

---

## Distribution boundary

This public repository contains learner-facing courseware (slides, Lesson Plan, Learner Guide and activity handouts) and the build pipeline. The `assessment/` folder (question papers and answer keys) and `reference/` source material are trainer-only and are never published here.

## Provider

Developed and delivered by **Tertiary Infotech Academy Pte Ltd** (UEN 201200696W).

© 2026 Tertiary Infotech Academy Pte Ltd (UEN 201200696W). All rights reserved.
enquiry@tertiaryinfotech.com · +65 6100 0613 · [www.tertiarycourses.com.sg](https://www.tertiarycourses.com.sg)
