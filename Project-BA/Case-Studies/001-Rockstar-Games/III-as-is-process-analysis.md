# Case Study #001 — Rockstar Games

<p align="center">
  <img src="src/Rockstar-Banner.webp" alt="Rockstar Games Banner" width="100%">
</p>

## III. As-Is BPMN Process Analysis

> **Project BA — 1-Year Quest to Map 100 Business Processes**

---

## 📌 Overview

This document explores a conceptual simulation of Rockstar Games' **Major Game Release Planning and Launch** process using Business Process Model and Notation (BPMN).

After establishing the business context, identifying potential business needs and problems, and defining the process, this phase focuses on visualizing how a major game release could operate through a sequence of activities, decisions, and participating business functions.

The BPMN diagram was created using **Camunda Modeler**, providing an opportunity to revisit BPMN after previously spending more time working with ArchiMate diagrams and traditional flowcharts.

The objective is to understand the process flow, identify responsibilities, visualize decision points, and recognize potential areas for process improvement.

> **Important:** This is an educational simulation based on publicly available business context and general gaming industry assumptions. It does NOT represent Rockstar Games' actual internal workflow or confirmed business problems.

---

## 1. Process Overview

### Process Definition

| Attribute | Description |
|---|---|
| **Process Name** | Major Game Release Planning and Launch |
| **Business** | Rockstar Games |
| **Business Area** | Game Development, Publishing, Quality Assurance, Marketing, and Operations |
| **Process Owner** | TBD — Potentially a senior publishing or game development executive |
| **Process Purpose** | Coordinate the activities required to prepare, approve, and launch a major video game. |
| **Process Outcome** | A completed game successfully released to customers, followed by initial support and operational handover. |
| **Model Type** | Conceptual As-Is BPMN |
| **Diagramming Tool** | Camunda Modeler |

### Process Description

The Major Game Release Planning and Launch process represents the activities required to prepare and release a major video game.

It begins when a game project is approved for release planning and proceeds through development, quality assurance, release preparation, marketing coordination, final approval, and game launch.

The process concludes with the initial handover to player support and live operations.

---

## 2. BPMN Diagram

### As-Is Process Model

<p align="center">
  <img src="src/001 - Rockstar Games - BPMN(1).png" alt="Rockstar Games Major Game Release Planning and Launch - As-Is BPMN Diagram" width="100%">
</p>

**Diagram:** Major Game Release Planning and Launch — As-Is BPMN

**Modeling Tool:** Camunda Modeler

The diagram uses BPMN elements to represent the process activities, decision points, sequence flows, and responsibilities of participating business functions.

### BPMN Elements Used

| BPMN Element | Purpose |
|---|---|
| **Start Event** | Represents the approval of a game project for release planning. |
| **Tasks** | Represent activities performed throughout the release process. |
| **Exclusive Gateways** | Represent decisions that determine which process path should be followed. |
| **Sequence Flows** | Connect activities and illustrate the order of execution. |
| **Pool** | Represents the overall Major Game Release Planning and Launch process. |
| **Swimlanes** | Identify the business functions responsible for performing activities. |
| **End Event** | Represents the completion of the game release and initial support handover. |

---

## 3. Participating Business Functions

The process is organized into six swimlanes to identify the potential responsibilities of each participating business function.

| # | Business Function | Main Responsibilities |
|---|---|---|
| 1 | **Executive / Publishing Leadership** | Establish release plans, milestones, and make release approval decisions. |
| 2 | **Game Development** | Develop game features, prepare builds, resolve defects, and prepare release candidates. |
| 3 | **Quality Assurance (QA)** | Perform testing and evaluate whether the game meets quality requirements. |
| 4 | **Publishing / Release Management** | Coordinate platform certification, release preparation, outstanding concerns, and game launch. |
| 5 | **Marketing** | Prepare and coordinate marketing campaigns for the game release. |
| 6 | **Live Operations / Support** | Prepare initial player support and operational handover after launch. |

> These business functions represent a conceptual responsibility model based on general video game industry practices. They are not a verified Rockstar Games organizational structure.

---

## 4. High-Level Process Flow

The As-Is model illustrates the sequence of activities from initial release planning to game launch.

### Process Activities

| # | Activity | Responsible Function |
|---|---|---|
| 1 | Establish Release Plan and Milestones | Executive / Publishing Leadership |
| 2 | Develop and Integrate Game Features | Game Development |
| 3 | Prepare Game Build for Testing | Game Development |
| 4 | Perform Quality Assurance Testing | Quality Assurance |
| 5 | Evaluate Game Quality Requirements | Quality Assurance |
| 6 | Fix Identified Defects and Rework | Game Development |
| 7 | Prepare Release Candidate | Game Development |
| 8 | Coordinate Platform Certification and Release Preparation | Publishing / Release Management |
| 9 | Prepare and Coordinate Marketing Campaign | Marketing |
| 10 | Evaluate Final Release Approval | Executive / Publishing Leadership |
| 11 | Address Outstanding Release Concerns | Publishing / Release Management |
| 12 | Publish and Launch the Game | Publishing / Release Management |
| 13 | Prepare Initial Player Support and Operations Handover | Live Operations / Support |

### Process Boundaries

**Start Event:** Game Project Approved for Release Planning

**End Event:** Game Released and Initial Support Handover Completed

The model focuses on the activities required to prepare and launch a major game. Long-term post-launch content development and routine online service management are outside the primary process scope.

---

## 5. Decision Points and Feedback Loops

Two Exclusive Gateways are included to represent important decisions within the process.

### 1. Does the Game Meet Quality Requirements?

This decision determines whether the game build is ready to proceed to release candidate preparation.

| Decision | Process Path |
|---|---|
| **Yes** | Prepare Release Candidate. |
| **No** | Fix Identified Defects and Rework, then return to game build preparation and QA testing. |

**Analysis:** The feedback loop illustrates that a game build may require multiple rounds of correction and testing before it meets the expected quality requirements.

### 2. Is the Release Approved?

This decision determines whether the game can proceed to publishing and launch.

| Decision | Process Path |
|---|---|
| **Yes** | Publish and Launch the Game. |
| **No** | Address Outstanding Release Concerns, then revisit marketing preparation before another approval attempt. |

**Analysis:** The feedback loop represents the possibility of additional coordination and review before the release receives approval.

> The return paths are simplified assumptions for this conceptual model. Actual rework activities would depend on the type of issue identified.

---

## 6. Potential Process Gaps

The As-Is BPMN model provides an opportunity to identify potential process issues based on its activities, decision points, and feedback loops.

The following observations are hypotheses for further investigation, not confirmed Rockstar Games operational problems.

| # | Potential Process Gap | Potential Business Impact |
|---|---|---|
| 1 | Repeated QA testing and defect correction cycles. | May increase development time, resource utilization, and production costs. |
| 2 | Repeated release approval and coordination cycles. | May contribute to release delays and additional coordination efforts. |
| 3 | No explicit platform certification pass/fail decision. | Certification failures and required rework may not be clearly represented in the current process. |
| 4 | Simplified release-readiness coordination between publishing and marketing. | Dependencies, parallel activities, and outstanding responsibilities may not be fully visible. |

### Priority Improvement Area

**Release-Readiness Coordination and Issue Management**

The current process could benefit from clearer release-readiness criteria, centralized tracking of outstanding concerns, and defined responsibilities for resolving issues before final approval.

This area will be the primary focus of the upcoming To-Be process model.

---

## 7. Key Findings

The As-Is modeling exercise highlights several important observations:

| Category | Finding |
|---|---|
| **Process Complexity** | A major game release involves multiple business functions working together. |
| **Process Responsibilities** | Swimlanes help identify which business function is responsible for each activity. |
| **Decision Points** | QA validation and final release approval determine whether the process can proceed. |
| **Potential Bottleneck** | Repeated testing, defect correction, and release approval cycles may contribute to delays. |
| **Improvement Opportunity** | Better release-readiness coordination and issue management could improve process visibility. |

### Key Takeaway

A process diagram is not just about showing what happens next.

It helps Business Analysts understand:

- Who is responsible for each activity?
- Where are important decisions made?
- Where does work get repeated?
- What happens when an activity or decision does not produce the expected result?
- Where could the process be improved?

Understanding these elements provides a foundation for analyzing how work happens and identifying opportunities for improvement.

---

## 8. Assumptions and Limitations

### Assumptions

- A major game release requires coordination between development, QA, publishing, marketing, and support functions.
- Failed QA results require defect correction and another testing cycle.
- Release approval considers the readiness of the game and associated release activities.
- Outstanding release concerns must be addressed before another approval attempt.
- The process eventually reaches a successful game release.

### Limitations

- The process is a conceptual simulation based on publicly available information and general gaming industry assumptions.
- Rockstar Games' actual internal workflows and organizational responsibilities have not been verified.
- Internal approval procedures, testing standards, and release management policies are unavailable.
- Platform certification is represented as an activity without a separate pass/fail gateway.
- Activities that may occur in parallel are represented sequentially for simplicity.
- Cancellation and indefinite postponement scenarios are not included.

---

## 9. Conclusion

The As-Is BPMN model provides a conceptual representation of how a major game release process could operate, from initial release planning to game launch and initial support handover.

Using Camunda Modeler allowed me to revisit BPMN notation and practice translating business activities into a structured process model with tasks, gateways, sequence flows, and swimlanes.

More importantly, the exercise demonstrated how process modeling can support Business Analysis by making responsibilities, decision points, feedback loops, and potential process gaps more visible.

The initial analysis identified repeated QA cycles, release approval coordination, and platform certification visibility as potential areas for further investigation.

These findings provide the foundation for the next phase: designing a To-Be process that introduces improvements to release-readiness coordination and issue management.

---

## 🔍 Next Analysis Phase

The next step is to design an improved version of the current process.

**Next: To-Be BPMN — Improved Major Game Release Planning and Launch**

The proposed improvements will explore:

1. Standardized Release Readiness Checklist.
2. Centralized Outstanding Issue Tracking.
3. Clearer Issue Ownership and Responsibility.
4. Structured Release Approval and Readiness Review.

The objective is to compare the conceptual As-Is and proposed To-Be workflows while maintaining the same overall process boundaries.

---

## 📚 Project BA

This case study is part of:

**Project BA — 1-Year Quest to Map 100 Business Processes**

The objective is to develop Business and Systems Analysis capabilities through practical analysis of business processes, problems, requirements, and potential solutions.

### Related Case Study Documentation

```text
project-ba/
│
├── README.md
│
└── case-studies/
    │
    └── 001-rockstar-games/
        ├── README.md
        ├── I-business-context.md
        ├── II-business-needs-problems-objectives.md
        └── III-as-is-process-analysis.md
        
```

### Related Content

- **LinkedIn:** [Rockstar Games Analysis Before GTA 6 PC (Pt. 2) - As-Is BPMN Process](https://www.linkedin.com/posts/raven-rubin_businessanalysis-bpmn-rockstargames-share-7532781292506001408-2ZL4/?utm_source=social_share_send&utm_medium=member_desktop_web&rcm=ACoAAEvlUFQBrsjqkI6ggIYgc8axm-0DhASciQ4)
- **BPMN Tool:** [Camunda Modeler](https://camunda.com/download/modeler/)

---

*Project BA — 1-Year Quest to Map 100 Business Processes.*  
*By: RavenKlein T. Rubin (Project Raven)*
