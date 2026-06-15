# Report Lens Agent: Power BI Report Q&A without Fabric Data Agent

## Project Overview

**Report Lens Agent** is a Power BI Report Q&A Assistant designed for scenarios where **Fabric Data Agent is not available or not preferred**. The project helps users move beyond simply viewing a Power BI report and ask practical **“what” questions** about the data, model, measures, relationships, and approved results behind report visuals.

Instead of relying on Fabric Data Agent, this solution combines:

1. **Semantic model documentation** generated from Power BI TMDL files.
2. **Approved Excel data** created from Power BI semantic model connections.
3. **Automated Excel refresh** using Power Automate and Office Script.
4. **Copilot Studio Agent** as the report Q&A experience.

The agent is designed to explain what the available sources confirm. It does not replace Power BI as the calculation layer, and it does not invent unsupported “why” explanations.

---

## Project Background

Power BI reports are excellent for presenting insights, but users often have follow-up questions after seeing a visual, metric, or trend:

- What does this number mean?
- What measure is used behind this chart?
- What fields support this visual?
- What tables are connected behind this breakdown?
- What does this decomposition path represent?
- What data confirms this result?

In some environments, Fabric Data Agent may not be available due to regional, licensing, data residency, or data sovereignty considerations. This project demonstrates a lightweight alternative pattern for Power BI report Q&A by using Microsoft 365 tools that are easier to package and demonstrate in a hackathon setting.

---

## Solution Summary

The solution has four main layers:

### 1. Semantic Model Documentation Layer

A Python process converts Power BI semantic model metadata from TMDL files into Markdown documentation. This documentation describes:

- Tables
- Columns
- Measures
- DAX definitions
- Relationships
- Model structure
- Report Q&A boundaries

The generated documentation is packaged as:

```text
agent_markdown_output.zip
```

This file can be uploaded as a knowledge source for the Copilot Studio agent.

### 2. Approved Excel Data Layer

The project uses an Excel workbook where tables are created from Power BI semantic model connections using:

```text
Get Data → From Fabric & Power Platform → From Power BI
```

This workbook acts as the approved data layer for numeric and result-based questions.

### 3. Automated Refresh Layer

An Office Script requests refresh of all Power BI-connected Excel tables in the workbook. The script can be run manually or through Power Automate.

The current script file is:

```text
RefreshPowerBIConnections.osts
```

Power Automate can run this Office Script on a schedule or on demand, helping keep the Excel data layer refreshed for agent use.

### 4. Agent Q&A Layer

The Copilot Studio agent uses the Markdown documentation and approved Excel data to answer practical Power BI report questions. The agent focuses on **what** the available sources confirm, rather than unsupported causal explanations.

---

## Architecture

```mermaid
flowchart TD
    U[User / Report Viewer] --> A[Report Lens Agent]

    A --> K[Markdown Knowledge Layer]
    A --> D[Approved Excel Data Layer]

    S[Power BI Semantic Model<br/>TMDL files] --> P[Python TMDL-to-Markdown Converter]
    P --> K
    K --> Z[agent_markdown_output.zip]

    R[Power BI Report<br/>Artificial Intelligence Sample] --> S
    R --> E[Excel Workbook<br/>Power BI-connected tables]

    F[Power Automate Flow] --> O[Office Script<br/>RefreshPowerBIConnections.osts]
    O --> E
    E --> D

    A --> Q1[Answers what questions]
    A --> Q2[Explains measures, fields, tables, and relationships]
    A --> Q3[Avoids unsupported why explanations]
```

---

## What the Agent Can Answer

The agent is designed to answer practical **what** questions, such as:

- What does Close % mean, and how is it calculated?
- What measure is used for Revenue Won by Product?
- What does the decomposition path Software → Design app → North America represent?
- What fields and relationships support this visual?
- What data does the approved Excel workbook confirm?
- What tables and measures exist behind this report?

---

## What the Agent Should Not Overclaim

The agent should not invent unsupported business causes or make claims that are not grounded in the available sources.

For example, if the user asks:

```text
Why was Nov 2020 the highest Revenue Won month?
```

The agent should respond along these lines:

```text
The available sources confirm what happened, but they do not confirm why it happened. To explain why, additional business context or deeper analysis would be needed.
```

---

## Innovation Points

### 1. Power BI Report Q&A without Fabric Data Agent

This project demonstrates a lightweight report Q&A pattern when Fabric Data Agent is not available or not preferred.

### 2. Semantic Model to Agent Knowledge

The solution converts Power BI TMDL metadata into Markdown documentation that an agent can use as structured knowledge.

### 3. Approved Excel Data Layer

Instead of allowing the agent to guess results, the project uses Excel tables connected to the Power BI semantic model as an approved data source.

### 4. Automated Refresh with Power Automate and Office Script

The refresh workflow gives the project an operational layer. Power Automate can run an Office Script to request refresh of all Power BI-connected Excel tables.

### 5. Clear What vs. Why Boundary

The project is designed around reliable answers. It explains what the data and model confirm, while avoiding unsupported causal claims.

---

## Repository Structure Recommendation

Recommended repository name:

```text
report-lens-agent
```

Recommended folder structure:

```text
report-lens-agent/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── demo-script.md
│   └── agent-instructions.md
├── knowledge/
│   └── agent_markdown_output.zip
├── scripts/
│   ├── RefreshPowerBIConnections.osts
│   └── tmdl_to_agent_markdown_minimal_redaction.py
├── samples/
│   └── Artificial Intelligence Sample.xlsx
└── architecture/
    └── report-lens-agent-architecture.png
```

If the Excel workbook should not be stored in the public repository, place only a note in `samples/README.md` explaining how the workbook is created from the public Power BI sample.

---

## Suggested Project Names

Recommended project name:

```text
Report Lens Agent
```

Recommended full submission title:

```text
Report Lens Agent: Power BI Report Q&A without Fabric Data Agent
```

Recommended code repository name:

```text
report-lens-agent
```

Recommended package folder name:

```text
report-lens-agent-submission
```

Recommended local working folder name:

```text
report-lens-agent-workspace
```

---

## Demo Flow

A strong demo can follow this sequence:

1. Show a Power BI report visual.
2. Ask the agent what the metric or visual means.
3. Show that the answer is grounded in semantic model documentation.
4. Ask a numeric or result-based question.
5. Show that the answer uses approved Excel data.
6. Show the refresh workflow using Power Automate and Office Script.
7. Ask a why question and show that the agent correctly avoids unsupported causal explanation.

---

## Example Demo Questions

```text
What does Close % by Product Category mean, and how is Close % calculated?
```

```text
What measure is used for Revenue Won by Product, and what does Revenue Won mean?
```

```text
What does the decomposition path Software → Design app → North America represent?
```

```text
How does the Power Automate and Office Script refresh workflow support the approved Excel data used by this agent?
```

```text
What data would be needed to explain why Nov 2020 had the highest Revenue Won?
```

---

## Final Positioning Statement

Report Lens Agent helps users move from **report viewing** to **report understanding**. It does not replace Power BI or Fabric Data Agent. Instead, it demonstrates a lightweight Enterprise Agent pattern that combines semantic model documentation, approved Excel data, and automated refresh to answer practical Power BI report **what** questions.
