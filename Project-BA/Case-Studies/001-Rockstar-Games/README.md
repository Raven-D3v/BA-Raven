# Case Study #001 — Rockstar Games

<p align="center">
<img src="src/Rockstar-Banner.webp" alt="Rockstar Games Banner" width="100%">
</p>

> **Project BA — 1-Year Quest to Map 100 Business Processes**

## 🎯 Case Study Overview

How could a major video game release process work, and how could Business Analysis help improve it?

For this case study, I explored a conceptual simulation of Rockstar Games' **Major Game Release Planning and Launch** process.

The objective was to apply Business Analysis concepts to a recognizable business scenario: understand the business context, identify potential business needs and process problems, map the existing workflow, and propose improvements through an optimized To-Be BPMN model.

Rather than simply creating process diagrams, this case study demonstrates how I approach a business problem:

**Understand the business → Identify problems → Analyze the process → Design improvements.**

> **Important Disclaimer:** This is an educational simulation based on publicly available business context and general gaming industry assumptions. It does NOT represent Rockstar Games' actual internal workflows, organizational structure, or confirmed business problems. All identified gaps and proposed improvements are conceptual.

---

## 📌 What This Case Study Covers

| Phase                             | Analysis                              | Purpose                                                                                                     |
| --------------------------------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **I. Business Context**           | Business Context Analysis             | Understand Rockstar Games' business model, products, customers, operations, and business environment.       |
| **II. Business Needs & Problems** | Business Needs, Problems & Objectives | Identify potential business needs, challenges, objectives, opportunities, and desired outcomes.             |
| **III. As-Is Process**            | Current-State BPMN Analysis           | Visualize how a major game release could operate and identify potential process gaps.                       |
| **IV. To-Be Process**             | Future-State BPMN Analysis            | Propose process improvements through better release readiness, issue management, and approval coordination. |

---

## 1. Business Context — Understanding the Business

Before mapping a process, it is important to understand the organization and the business environment in which the process operates.

The initial analysis explored Rockstar Games as a video game developer and publisher known for major franchises such as Grand Theft Auto and Red Dead Redemption.

### Key Business Areas Identified

| Area                    | Analysis                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| **Business Model**      | Premium game sales, in-game purchases, subscriptions, and online gaming services.                       |
| **Products & Services** | Video games, online gaming experiences, digital distribution, and subscription offerings.               |
| **Target Customers**    | Console and PC gamers, online gaming communities, roleplay players, and content creators.               |
| **Value Proposition**   | Immersive game worlds, distinctive storytelling, and long-running gaming franchises.                    |
| **Business Operations** | Game development, quality assurance, publishing, marketing, platform distribution, and live operations. |

### Key Business Consideration

Major game releases involve coordination across several business functions.

A successful release requires more than completing game development. It also involves quality validation, platform certification, publishing preparation, marketing coordination, and initial operational support.

This provided the business context for selecting the release planning and launch process as the focus of the case study.

---

## 2. Business Needs, Problems & Objectives

Based on the business context, I identified potential business needs and challenges that could affect a major game publisher.

### Identified Business Needs

- Sustain long-term player engagement.
- Deliver successful major game releases.
- Strengthen recurring revenue streams.
- Maintain product quality and innovation.
- Ensure sustainable game development and operations.

### Potential Business Problems

| Potential Problem                                | Possible Business Impact                                                    |
| ------------------------------------------------ | --------------------------------------------------------------------------- |
| Dependence on major game releases and franchises | Revenue may be exposed to release delays or underperformance.               |
| Maintaining player engagement                    | Declining engagement may affect long-term game value and recurring revenue. |
| Increasing development complexity and costs      | May increase production costs and extend development timelines.             |
| Maintaining a stable online gaming environment   | Disruptions and poor player experiences may affect customer satisfaction.   |
| Coordination across release activities           | Misalignment between participating functions may affect release readiness.  |

### Business Analysis Direction

The analysis established a broader understanding of the business, but it also highlighted the importance of examining how individual business processes operate.

For this case study, I selected **Major Game Release Planning and Launch** as the process to investigate further.

---

## 3. As-Is BPMN — Understanding the Current Process

\<text>**Objective:** Visualize how a major game release could currently operate and identify potential process gaps.\</text>

### As-Is Process Diagram

\<p align="center">   \<img src="src/001 - Rockstar Games - BPMN(1).png" alt="Rockstar Games Major Game Release Planning and Launch - As-Is BPMN Diagram" width="100%"> \</p>

**Modeling Tool:** Camunda Modeler

The As-Is BPMN model represents a conceptual workflow beginning with the approval of a game project for release planning and ending with the completion of the initial player support and operations handover.

### What Was Mapped?

The process covers six participating business functions:

| Business Function                 | Main Responsibility                                                      |
| --------------------------------- | ------------------------------------------------------------------------ |
| Executive / Publishing Leadership | Establish release plans and make final release approval decisions.       |
| Game Development                  | Develop game features, prepare builds, and resolve defects.              |
| Quality Assurance (QA)            | Perform testing and evaluate game quality.                               |
| Publishing / Release Management   | Coordinate platform certification, release preparation, and game launch. |
| Marketing                         | Prepare and coordinate marketing campaigns.                              |
| Live Operations / Support         | Prepare initial player support and operational handover.                 |

### Important Process Decisions

The As-Is model contains two major decision points:

1. **Does the Game Meet Quality Requirements?**

   - Yes: Proceed to release candidate preparation.
   - No: Return for defect correction and another testing cycle.

2. **Is the Release Approved?**

   - Yes: Proceed with publishing and launch.
   - No: Address outstanding release concerns before another approval attempt.

### Potential Process Gaps Identified

| Potential Gap                                                  | Possible Business Impact                                          |
| -------------------------------------------------------------- | ----------------------------------------------------------------- |
| Repeated QA testing and defect correction cycles               | May increase development time and resource utilization.           |
| Repeated release approval and coordination cycles              | May contribute to release delays.                                 |
| No explicit platform certification pass/fail decision          | Certification failures and rework may not be clearly represented. |
| Limited visibility into release readiness and responsibilities | May make it harder to coordinate outstanding activities.          |

### Priority Improvement Area

**Release-Readiness Coordination and Issue Management**

The process could benefit from clearer release-readiness criteria, centralized tracking of outstanding concerns, and more defined responsibilities for resolving issues before final approval.

This became the primary direction for the proposed To-Be model.

---

## 4. To-Be BPMN — Designing the Improved Process

\<text>**Objective:** Address the potential gaps identified in the As-Is process while maintaining the same overall process boundaries and participating business functions.\</text>

### To-Be Process Diagram

\<p align="center">
&#x20; \<img src="src/001 - Rockstar Games - To-Be - BPMN.png" alt="Rockstar Games Major Game Release Planning and Launch - To-Be BPMN Diagram" width="100%">
\</p>

**Modeling Tool:** Camunda Modeler

The proposed To-Be model retains the original release planning and launch workflow but introduces additional controls, decision points, and activities to improve release coordination.

### Three Proposed Improvements

**1. Standardized Release Readiness Checklist**

Introduces a structured checklist covering:

- Game quality and QA status.
- Platform certification.
- Publishing and distribution requirements.
- Marketing campaign readiness.
- Initial player support and operations readiness.

**Expected Benefit:** Provides a more consistent view of release readiness before leadership approval.

**2. Centralized Release Issue Tracking**

Introduces two activities:

- Log Outstanding Issues and Assign Owners.
- Coordinate Issue Resolution and Verify Closure.

Each issue could include an ID, description, category, assigned owner, priority, due date, and status.

**Expected Benefit:** Improves visibility, accountability, and coordination when resolving outstanding concerns.

**3. Structured Release Approval**

Introduces a consolidated release-readiness package for leadership review.

The package includes:

- Completed readiness checklist.
- Platform certification status.
- QA status.
- Outstanding issue summary.
- Marketing readiness status.
- Initial operations readiness status.

**Expected Benefit:** Supports a more structured release approval decision using consolidated readiness information.

### Additional Decision Points

The To-Be model expands the original two decision points into four:

| Decision Point                           | Purpose                                                                      |
| ---------------------------------------- | ---------------------------------------------------------------------------- |
| Does the Game Meet Quality Requirements? | Determines whether the game build can proceed or requires defect correction. |
| Has Platform Certification Been Passed?  | Introduces an explicit certification pass/fail decision.                     |
| Are All Release Readiness Criteria Met?  | Determines whether outstanding release requirements have been satisfied.     |
| Is the Release Approved?                 | Determines whether leadership authorizes the game launch.                    |

The proposed model also includes feedback loops for certification findings, outstanding issues, and approval feedback.

---

## 5. As-Is vs. To-Be — Summary of Improvements

The main purpose of the To-Be model is to address the potential gaps identified during the As-Is analysis without changing the overall business purpose.

| Area                   | As-Is Process                                                       | Proposed To-Be Process                                                              |
| ---------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| QA Testing             | Defect correction and retesting loop.                               | Retains the QA loop with clearer defect prioritization.                             |
| Platform Certification | Represented as a single activity.                                   | Adds an explicit pass/fail gateway and correction loop.                             |
| Release Readiness      | Preparation activities lead to final approval.                      | Introduces a standardized readiness checklist.                                      |
| Issue Management       | Outstanding concerns are addressed before another approval attempt. | Introduces centralized issue logging, assigned owners, and resolution verification. |
| Release Approval       | Approval may require repeated coordination.                         | Introduces a consolidated readiness package for leadership review.                  |
| Responsibilities       | Identified through swimlanes.                                       | Further clarifies issue ownership and resolution responsibilities.                  |

### What Remains Consistent?

For a meaningful comparison, both models retain:

- The same process name.
- The same starting event.
- The same ending event.
- The same overall business purpose.
- The same six participating business functions.
- The same primary release planning and launch scope.

**The goal is to improve how the process works without changing what the process is intended to accomplish.**

---

## 6. AI-Assisted Business Process Modeling

An important part of this case study was exploring how AI could support the Business Analysis workflow, particularly the translation of structured process requirements into BPMN diagrams.

Instead of manually creating every BPMN element from scratch, I experimented with an AI-assisted approach.

### My AI-Assisted Workflow

| Step | Tool                       | Activity                                                                                                                 |
| ---- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 1    | ChatGPT                    | Developed the process outline based on the business context, As-Is analysis, identified gaps, and proposed improvements. |
| 2    | Claude AI                  | Translated the structured process outline into a BPMN XML (`.bpmn`) file.                                                |
| 3    | Camunda Modeler            | Imported the generated BPMN XML and rendered the process diagram.                                                        |
| 4    | Manual Review & Validation | Reviewed the process flow, decision paths, responsibilities, and adjusted the diagram where necessary.                   |

### Key Takeaway

AI helped accelerate the initial creation of the BPMN model, reducing the amount of manual diagram construction required.

However, generating a diagram is not the same as performing Business Analysis.

The analyst still needs to:

- Understand the business context.
- Identify and analyze process problems.
- Define appropriate improvements.
- Review the generated process flow.
- Validate decision paths and responsibilities.
- Ensure the final diagram reflects the intended business logic.

**AI can accelerate the creation of a process model, but Business Analysis determines what the process should represent.**

The goal is not simply to create diagrams faster. It is to reduce repetitive modeling effort so more time can be spent understanding problems, evaluating solutions, and validating improvements.

---

## 7. Key Skills Demonstrated

This case study demonstrates the application of several Business and Systems Analysis capabilities.

| Skill Area                                | Demonstrated Application                                                                                       |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Business Context Analysis**             | Understanding the business model, customers, operations, and business environment.                             |
| **Business Needs Analysis**               | Identifying potential business needs, problems, objectives, and opportunities.                                 |
| **Process Analysis**                      | Examining process activities, feedback loops, decision points, and potential bottlenecks.                      |
| **BPMN Modeling**                         | Translating business activities into structured process diagrams using BPMN notation.                          |
| **As-Is / To-Be Analysis**                | Comparing an existing conceptual workflow with a proposed improved process.                                    |
| **Process Improvement**                   | Designing potential improvements to release readiness, issue management, and approval coordination.            |
| **Stakeholder & Responsibility Analysis** | Identifying participating business functions and their responsibilities through swimlanes.                     |
| **AI-Assisted Modeling**                  | Using AI to translate structured process requirements into BPMN XML, followed by manual review and validation. |
| **Business Documentation**                | Documenting analysis findings, assumptions, process models, and recommendations.                               |

### Tools Used

- **ChatGPT** — Business analysis guidance and process outlining.
- **Claude AI** — BPMN XML generation.
- **Camunda Modeler** — BPMN diagram rendering, editing, and validation.
- **GitHub** — Documentation and portfolio management.

---

## 8. Overall Findings and Conclusion

This case study demonstrates how Business Analysis can connect business understanding, process modeling, and process improvement.

Starting with the business context, I identified potential business needs and challenges before focusing on a specific business process.

The As-Is BPMN model helped visualize how a major game release could operate across six business functions. It also provided a basis for identifying potential gaps in QA feedback loops, platform certification, release readiness, and approval coordination.

The To-Be model then translated those observations into proposed improvements:

1. A standardized release-readiness checklist.
2. Centralized issue tracking and ownership.
3. Structured release approval supported by a consolidated readiness package.

The exercise also demonstrated how AI tools can assist in accelerating BPMN development while keeping the analyst responsible for process logic, validation, and business decisions.

### Final Takeaway

**Business Analysis is not just about documenting how a business works. It is about understanding why it works that way, identifying where it can improve, and proposing solutions that support better business outcomes.**

---

## 📂 Case Study Documentation

For readers who want to explore the detailed analysis behind each phase, the following documents provide the complete breakdown.

| Document                                                                              | Description                                                                                                |
| ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [I. Business Context Analysis](I-business-context.md)                                 | Business overview, products and services, customers, business model, operations, and potential challenges. |
| [II. Business Needs, Problems & Objectives](II-business-needs-problems-objectives.md) | Identified business needs, potential problems, objectives, opportunities, and desired outcomes.            |
| [III. As-Is BPMN Process Analysis](III-as-is-process-analysis.md)                     | Current-state process model, participating functions, process flow, decision points, and potential gaps.   |
| [IV. To-Be BPMN Process Analysis](IV-to-be-process-analysis.md)                       | Proposed process improvements, future-state BPMN model, decision points, and As-Is vs. To-Be comparison.   |

### Repository Structure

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
        ├── III-as-is-process-analysis.md
        ├── IV-to-be-process-analysis.md
        │
        └── src/
            ├── Rockstar-Banner.webp
            ├── 001 - Rockstar Games - BPMN(1).png
            └── 001 - Rockstar Games - To-Be - BPMN.png
```

---

## 📚 About Project BA

**Project BA — 1-Year Quest to Map 100 Business Processes**

A personal learning and portfolio initiative focused on developing Business and Systems Analysis capabilities through practical business process analysis.

The objective is to study real-world business scenarios, understand how processes operate, identify potential problems, and design practical improvements.

**Case Study #001 — Rockstar Games**

*Project BA — 1-Year Quest to Map 100 Business Processes.*

*By: RavenKlein T. Rubin (Project Raven)*
