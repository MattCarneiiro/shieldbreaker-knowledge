# Engineering roadmap

This is the approved sequence. The [project board](https://github.com/users/MattCarneiiro/projects/2) tracks execution. Order is independent of issue numbers. No dates, priorities or estimates are implied. System starts with recovery, security and daily usability. Months 2–4 contain epics only.

## Foundation · Sprint 0 — Engineering Setup

Order | Feature ID | Title
---:|---|---
1 | DISC-001 | Hardware Discovery
2 | DISC-002 | Device Readiness
3 | SETUP-001 | Engineering Bootstrap
4 | SETUP-002 | Knowledge System Validation
5 | SETUP-003 | Architecture and Stack Validation
6 | SETUP-004 | Windows Development Environment
7 | SETUP-005 | Android Development Environment
8 | SETUP-006 | Initial Communication Contracts

## Foundation · Sprint 1 — Hello Shield

Order | Feature ID | Title
---:|---|---
9 | FND-001 | Minimal Companion Host
10 | FND-002 | Minimal Android Client
11 | FND-003 | USB Communication
12 | FND-004 | Message Protocol
13 | FND-005 | Device Identity
14 | FND-006 | Pairing and Authentication
15 | FND-007 | Wi-Fi Communication
16 | FND-008 | Automatic Reconnection
17 | FND-009 | Connection State
18 | FND-010 | State Synchronization

## Foundation · Sprint 2 — First Useful Button

Order | Feature ID | Title
---:|---|---
19 | UI-001 | Fullscreen Interface
20 | UI-002 | Interactive Button
21 | MAC-001 | Authorized Action Registry
22 | MAC-002 | Remote Action Execution
23 | MAC-003 | Execution Feedback

## Foundation · Sprint 3 — Personal Stream Deck

Order | Feature ID | Title
---:|---|---
24 | UI-003 | Custom Launcher
25 | UI-004 | Page Management
26 | UI-005 | Button Configuration
27 | UI-006 | Basic Widgets
28 | UI-007 | Themes
29 | UI-008 | Layout Persistence
30 | MAC-004 | Keyboard Shortcuts
31 | MAC-005 | Application Launch
32 | MAC-006 | File and Directory Launch
33 | MAC-007 | Authorized Scripts
34 | MAC-008 | Sequential Macros
35 | MAC-009 | Conditional Macros
36 | MAC-010 | Audio and Media Control
37 | MAC-011 | Active Window Detection
38 | MAC-012 | Contextual Profiles
39 | MAC-013 | Dynamic Button State
40 | MAC-014 | Configuration Import and Export

## Foundation · Sprint 4 — Developer Control Center

Order | Feature ID | Title
---:|---|---
41 | DEV-001 | Workspace Registration
42 | DEV-002 | Project Selection
43 | DEV-003 | Git Status and Branch
44 | DEV-004 | Git Diff Viewer
45 | DEV-005 | VS Code Integration
46 | DEV-006 | Docker Container Listing
47 | DEV-007 | Docker Container Control
48 | DEV-008 | Authorized Task Execution
49 | DEV-009 | Test Execution
50 | DEV-010 | Build Execution
51 | DEV-011 | Log Streaming
52 | DEV-012 | WSL Integration
53 | DEV-013 | Local Server Monitoring

## Foundation · Sprint 5 — AI Agent Control Center

Order | Feature ID | Title
---:|---|---
54 | AI-001 | Generic Agent Contract
55 | AI-002 | Codex Adapter
56 | AI-003 | Codex Sessions
57 | AI-004 | Prompt Submission
58 | AI-005 | Event Streaming
59 | AI-006 | Execution State
60 | AI-007 | Operation Cancellation
61 | AI-008 | Claude Code Adapter
62 | AI-009 | Claude Code Sessions
63 | AI-010 | Multiple Session Management
64 | AI-011 | Notifications
65 | AI-012 | Code Changes Viewer
66 | AI-013 | Agent Approval Integration

## Foundation · Sprint 6 — Foundation Release

Order | Feature ID | Title
---:|---|---
67 | QA-001 | Integration Tests
68 | QA-002 | Connectivity Validation
69 | QA-003 | Security Validation
70 | QA-004 | Hardware Validation
71 | QA-005 | Regression Fixes
72 | QA-006 | User Documentation
73 | REL-001 | Release v0.1

## System

Order | Feature ID | Title
---:|---|---
74 | EP-S | S — Backup and Recovery
75 | EP-Q | Q — Security
76 | EP-U | U — Daily Usage Validation
77 | EP-L | L — Dedicated Device Experience
78 | EP-V | V — Windows Integration
79 | EP-N | N — Power and Battery
80 | EP-O | O — Process Stability
81 | EP-K | K — Custom Operating System
82 | EP-R | R — Observability
83 | EP-M | M — Hardware Optimization
84 | EP-P | P — Updates and Distribution
85 | EP-T | T — Engineering Infrastructure

The maintainer opened EP-U first on 2026-12-29. Its features are:

Order | Feature ID | Title | Needs
---:|---|---|---
1 | U-001 | Host as a Windows program | —
1 | U-002 | Remembered grants | —
1 | U-003 | Automatic connection on the tablet | —
2 | U-004 | Settings window | U-001, U-002
3 | U-005 | Mouse and keyboard | U-002, UI-009
4 | U-006 | Open any program of the PC | U-005
4 | U-007 | Real volume and PC keys | U-005
4 | U-008 | Names of the slots | U-004
4 | U-009 | Ask for a permission from the tablet | U-002, U-005
4 | U-010 | State of the PC on the tablet | UI-009
4 | U-011 | The app in Portuguese | UI-009
5 | U-012 | The PC keeps the screen of the tablet | U-002, U-006
5 | U-013 | The tablet shows only what was chosen | U-012
5 | U-014 | Put the screen together on the PC | U-012
5 | U-015 | A toolkit that lets Claude set up the screen | U-012

## Expansion

Order | Feature ID | Title
---:|---|---
86 | EP-M3-01 | Product Audit
87 | EP-M3-02 | Architectural Review
88 | EP-M3-03 | Corrections and Outstanding Tasks
89 | EP-D | D — Virtual Display
90 | EP-E | E — System Monitor
91 | EP-H | H — SDK and Plugin Manager
92 | EP-I | I — Third-party Integrations
93 | EP-J | J — Companion Studio
94 | EP-M3-09 | Extensibility Validation
95 | EP-M3-10 | Release v0.3

## Native Linux

Order | Feature ID | Title
---:|---|---
96 | EP-M4-01 | Bootloader Investigation
97 | EP-M4-02 | Kernel Investigation
98 | EP-M4-03 | Driver Compatibility
99 | EP-M4-04 | Experimental Boot
100 | EP-M4-05 | GPU and Rendering
101 | EP-M4-06 | Touchscreen
102 | EP-M4-07 | Connectivity
103 | EP-M4-08 | Power Management
104 | EP-M4-09 | Client Portability
105 | EP-M4-10 | Android vs Linux Benchmarks
106 | EP-M4-11 | Migration Decision
