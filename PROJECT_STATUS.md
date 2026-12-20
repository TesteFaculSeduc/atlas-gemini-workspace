# Project Status

This is an initial portfolio-level snapshot. It is not a live build report. Status labels describe the broad stage of each idea based on documented context and must be verified against the current source code before implementation work begins.

## Portfolio

| Project | Purpose | Known technical direction | Initial status |
|---|---|---|---|
| EPI Track | Track the delivery, use, and return of workplace protective equipment through an integrated workflow. | Identification, QR codes, application, inventory workflow, role-based rules, and reports. | Concept / design |
| Assistente de Compras | Explore a tool to support purchasing workflows and decisions. | Requirements and technical approach still need definition. | Idea |
| Public-data spreadsheet automation | Analyze and compare structured public datasets and export useful reports. | Python, Flask, spreadsheet processing, Excel export, and dashboards. | Prototype explored; limitations documented |
| Gameplay Agent / Studio | Turn gameplay or livestream recordings into reviewed short-form video clips. | Python pipeline, video acquisition, transcription, analysis, FFmpeg, and editing automation. | Incremental prototype / planned expansion |

## Gameplay Agent / Studio — target pipeline

The proposed multi-agent workflow has these responsibilities:

- **Atlas:** coordination and task planning.
- **Hunter:** source media acquisition.
- **Oracle:** transcription and content analysis.
- **Vision:** visual review and selection direction.
- **Cutter:** clip assembly and formatting.
- **Sentinel:** final quality review.

The intended workflow includes source acquisition, transcription, detection of relevant moments, vertical editing, subtitles, and final review.

A later visualization concept is a pixel-art virtual office in which agents have visible states and coordinated responsibilities. Treat this as a future direction, not as an implemented feature.

## Engineering practices to apply

- Keep each project in its own repository or clearly separated directory.
- Write a concise README with prerequisites, setup, configuration, and execution steps.
- Keep secrets outside source control.
- Track requirements and acceptance criteria before major implementation.
- Add tests for important logic and document known limitations.
- Use version control with small, descriptive commits.

## Status update template

When updating a project, record:

- **Date:** YYYY-MM-DD
- **Version / commit:** exact value, if known
- **Completed:** changes actually implemented
- **In progress:** current work
- **Validation:** commands or tests actually executed and their results
- **Known limitations:** confirmed issues or unverified areas
- **Next steps:** prioritized actions
- **Decisions needed:** questions requiring project-owner approval

Do not mark a project as complete based only on a plan, design, or generated code.
