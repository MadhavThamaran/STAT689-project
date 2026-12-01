# Agentic Virtual Campus: design doc

STAT 689, Fall 2026. Draft of Nov 30, 2026.

This is the written plan for the next version of the course website. It says what the website does today and what we will change. A coding agent builds the new version from it, so each point has to be clear and specific.

The changes come from the suggestions the class submitted as pull requests, and from the instructor's own list in `suggestions/jade.md`.

## How the doc is organized

One file for each part of the website.

| | Section | What it covers | Updates |
|---|---|---|---|
| 01 | [Overview](01-overview.md) | What the website is, who uses it, the two servers behind it, and the words this doc uses. |  |
| 02 | [Campus](02-campus.md) | The map, moving around, finding rooms, the first visit, virtual students, avatars. | 7 |
| 03 | [Side panel and chat window](03-side-panel-and-chat.md) | The panel beside the map: its layout, the chat box, status messages, small screens, screen readers. | 6 |
| 04 | [Virtual TA](04-virtual-ta.md) | What the TA knows, how its answers look, sources, chat history, the TA Office. | 12 |
| 05 | [Library](05-library.md) | The shelf of readings, the reading pages, the Library board. | 5 |
| 06 | [Announcements and deadlines](06-announcements-and-deadlines.md) | How course news and due dates reach students. | 5 |
| 07 | [Student offices and handouts](07-offices-and-handouts.md) | Each student's office, the handouts in it, visiting other offices, and the student's personal agent. | 4 |
| 08 | [Classroom](08-classroom.md) | The Classroom, which is closed today, and what it does when it opens. | 2 |
| 09 | [Prep Room, Computer Lab and new rooms](09-prep-room-computer-lab-new-rooms.md) | The two working rooms as they are, and proposals for new rooms and activities. | 3 |
| 10 | [Students and agents talking to each other](10-students-and-agents.md) | Chat between students, and messages between the agents that act for them. | 3 |
| 11 | [A plain course website](11-plain-website.md) | Ordinary web pages that show the same course information as the campus. | 2 |
| 12 | [Accounts, data and deployment](12-accounts-data-deployment.md) | Sign-in, what is stored, the limits every update must respect, and one shared building block. | 1 |
| A | [Suggestion map](appendix-a-suggestion-map.md) | Every suggestion, and the update that answers it. | |
| B | [Build order](appendix-b-build-order.md) | The order the coding agent builds the updates in. | |

## What is inside each section

1. **What exists now.** How this part of the website behaves today, and which files make it work.
2. **What students reported.** The problems people ran into, each with the suggestion it came from.
3. **Proposed updates.** One entry for each change: what changes, how it should behave, and how we check that it works.
4. **Open questions.** Anything that still needs a decision.

## Labels

Each update has a short name such as `TA-5`. The letters say which section it belongs to.

Each update has a status:

- **Do this round**: we plan to build it in this version.
- **Decide**: not settled yet. The section gives the options. The outline shows what this draft suggests: do it, do a smaller version, or leave it for later.
- **Not this round**: a good idea that waits for a later version. The section says why.

The statuses in this draft are proposals. The students who review a section settle them, as described under Reviewing a section.

Each update has a size: **S** is a few hours of work for the coding agent, **M** is about a day, **L** is several days or touches many files.

Suggestions are cited by pull request and item number:

- `PR 2.3` is item 3 of pull request 2 in `STAT689-project`.
- `Site PR 1.3` is item 3 of pull request 1 in `STAT689-website`.
- `Instructor 1` is item 1 of `suggestions/jade.md`.
- `Code reading` marks a problem nobody reported. It was found while reading the code for this doc.
- `Needed by ...` marks a building block that several updates share.

## Reviewing a section

The instructor assigns the sections. When you review one, check three things:

1. Is your suggestion there, and does the update say what you meant? Appendix A shows where each suggestion went.
2. Is each step under "How it should behave" clear enough that two people would build the same thing?
3. Is anything missing: a case the update forgets, or a check that would not catch a mistake?
4. For each update marked Decide, make the call. Pick one of the options, change the status to Do this round or Not this round, and add a sentence that says why. You may disagree with what the draft suggests.
5. Answer the open questions at the end of the section, and move each answer into the update it belongs to. If a question can only be answered by the instructor, such as a budget or a fact about the live site, leave it and add "for the instructor".

Send your changes as a pull request to `STAT689-project` that edits the section file. Keep one pull request to one section.

## Outline

50 updates. They answer 47 suggestions. One more fixes a problem found in the code, and one is a building block that other updates share. Proposed so far: 30 to do this round, 20 to decide.

### 01. Overview

What the website is, who uses it, the two servers behind it, and the words this doc uses.

No updates. This section is the background the other sections rely on.

### 02. Campus

The map, moving around, finding rooms, the first visit, virtual students, avatars.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [CAM-1](02-campus.md#cam-1-a-welcome-guide-on-the-first-visit-and-a-help-button) | A welcome guide on the first visit, and a Help button | PR 1.1, PR 7.1 | Do this round | S |
| [CAM-2](02-campus.md#cam-2-a-go-to-menu-that-takes-you-to-a-room) | A "Go to" menu that takes you to a room | PR 5.5, PR 7.6, Site PR 1.2 | Do this round | S |
| [CAM-3](02-campus.md#cam-3-a-click-that-cannot-be-walked-to-says-why) | A click that cannot be walked to says why | PR 7.6 | Do this round | S |
| [CAM-4](02-campus.md#cam-4-tell-virtual-students-classmates-and-yourself-apart-on-the-map-virtual-students-greet-you) | Tell virtual students, classmates and yourself apart on the map; virtual students greet you | PR 7.2 | Do this round | S |
| [CAM-5](02-campus.md#cam-5-closed-rooms-say-why-they-are-closed-and-when-they-open) | Closed rooms say why they are closed and when they open | PR 7.3 | Do this round | S |
| [CAM-6](02-campus.md#cam-6-name-labels-never-cover-a-room-sign) | Name labels never cover a room sign | PR 2.9 | Do this round | S |
| [CAM-7](02-campus.md#cam-7-students-choose-how-their-avatar-looks) | Students choose how their avatar looks | PR 6.6 | Decide (suggested: a smaller version) | M |

### 03. Side panel and chat window

The panel beside the map: its layout, the chat box, status messages, small screens, screen readers.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [PAN-1](03-side-panel-and-chat.md#pan-1-collapse-the-room-panel-or-switch-between-chat-and-room-tabs) | Collapse the room panel, or switch between Chat and Room tabs | PR 1.2, PR 2.5 | Do this round | M |
| [PAN-2](03-side-panel-and-chat.md#pan-2-show-the-current-room-next-to-the-chat-box) | Show the current room next to the chat box | PR 2.9 | Do this round | S |
| [PAN-3](03-side-panel-and-chat.md#pan-3-clear-loading-and-failure-messages-with-a-retry-button) | Clear loading and failure messages, with a Retry button | PR 7.5, Site PR 1.4 | Do this round | S |
| [PAN-4](03-side-panel-and-chat.md#pan-4-a-warning-before-the-idle-disconnect) | A warning before the idle disconnect | PR 5.4 | Do this round | S |
| [PAN-5](03-side-panel-and-chat.md#pan-5-a-layout-that-works-on-phones) | A layout that works on phones | PR 2.10 | Decide (suggested: a smaller version) | M |
| [PAN-6](03-side-panel-and-chat.md#pan-6-labels-and-live-regions-for-screen-readers) | Labels and live regions for screen readers | PR 2.10 | Do this round | S |

### 04. Virtual TA

What the TA knows, how its answers look, sources, chat history, the TA Office.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [TA-1](04-virtual-ta.md#ta-1-correct-answers-about-dates-deadlines-and-grading) | Correct answers about dates, deadlines and grading | PR 2.1 | Do this round | M |
| [TA-2](04-virtual-ta.md#ta-2-math-markdown-and-code-render-in-the-chat) | Math, Markdown and code render in the chat | PR 2.3, PR 3.2, Site PR 1.4 | Do this round | M |
| [TA-3](04-virtual-ta.md#ta-3-a-long-answer-opens-as-a-full-page) | A long answer opens as a full page | PR 2.5, PR 3.2 | Do this round | M |
| [TA-4](04-virtual-ta.md#ta-4-citations-link-to-the-exact-slide-or-passage) | Citations link to the exact slide or passage | PR 2.4, PR 3.3, Site PR 1.4 | Do this round | L |
| [TA-5](04-virtual-ta.md#ta-5-chat-history-comes-back-after-a-reload) | Chat history comes back after a reload | PR 1.3, PR 2.2, PR 3.1 | Do this round | M |
| [TA-6](04-virtual-ta.md#ta-6-a-my-conversations-page-with-markdown-export) | A "My conversations" page with Markdown export | PR 1.3, PR 2.2, PR 3.1 | Do this round | M |
| [TA-7](04-virtual-ta.md#ta-7-the-ta-greets-you-in-the-ta-office-and-there-is-a-leave-button) | The TA greets you in the TA Office, and there is a Leave button | PR 2.8 | Do this round | S |
| [TA-8](04-virtual-ta.md#ta-8-see-that-the-ta-office-is-busy-before-walking-there-and-wait-in-a-queue) | See that the TA Office is busy before walking there, and wait in a queue | PR 2.8, Site PR 1.4 | Decide (suggested: only if the office stays one at a time) | M |
| [TA-9](04-virtual-ta.md#ta-9-the-ta-talks-with-several-students-at-once-and-no-message-is-dropped) | The TA talks with several students at once, and no message is dropped | Instructor 3 | Do this round | L |
| [TA-10](04-virtual-ta.md#ta-10-the-ta-can-explain-how-to-use-the-website) | The TA can explain how to use the website | PR 7.4 | Do this round | S |
| [TA-11](04-virtual-ta.md#ta-11-keep-track-of-the-topics-each-student-finds-hard) | Keep track of the topics each student finds hard | PR 6.9 | Decide (suggested: later) | L |
| [TA-12](04-virtual-ta.md#ta-12-follow-up-questions-search-every-reading-not-only-the-last-one-named) | Follow-up questions search every reading, not only the last one named | Code reading | Decide (suggested: do) | M |

### 05. Library

The shelf of readings, the reading pages, the Library board.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [LIB-1](05-library.md#lib-1-real-titles-grouped-by-topic-with-this-weeks-deck-marked) | Real titles, grouped by topic, with this week's deck marked | PR 2.6 | Do this round | M |
| [LIB-2](05-library.md#lib-2-a-jump-to-section-menu-inside-long-decks) | A jump-to-section menu inside long decks | PR 2.6 | Decide (suggested: do, with TA-4) | M |
| [LIB-3](05-library.md#lib-3-mark-the-readings-you-have-not-opened) | Mark the readings you have not opened | PR 5.2 | Do this round | M |
| [LIB-4](05-library.md#lib-4-a-weekly-ai-newsletter-on-the-library-board) | A weekly AI newsletter on the Library board | PR 6.3 | Decide (suggested: a smaller version) | M |
| [LIB-5](05-library.md#lib-5-a-student-discussion-board) | A student discussion board | PR 6.4 | Decide (suggested: do) | M |

### 06. Announcements and deadlines

How course news and due dates reach students.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [ANN-1](06-announcements-and-deadlines.md#ann-1-announcements-at-the-top-of-the-panel-in-every-room-not-only-in-offices) | Announcements at the top of the panel in every room, not only in offices | PR 1.4, PR 5.1, Site PR 1.3 | Do this round | M |
| [ANN-2](06-announcements-and-deadlines.md#ann-2-a-notices-bell-with-an-unread-count) | A notices bell with an unread count | PR 2.7 | Do this round | M |
| [ANN-3](06-announcements-and-deadlines.md#ann-3-a-this-week-line-the-topic-what-is-due-a-link-to-the-outline) | A "This week" line: the topic, what is due, a link to the outline | PR 2.7, Site PR 1.3 | Do this round | M |
| [ANN-4](06-announcements-and-deadlines.md#ann-4-a-calendar-of-deadlines) | A calendar of deadlines | PR 4.2 | Decide (suggested: a smaller version, with ANN-3) | S |
| [ANN-5](06-announcements-and-deadlines.md#ann-5-an-email-reminder-for-a-message-left-unread-for-three-days) | An email reminder for a message left unread for three days | PR 6.5 | Decide (suggested: later) | M |

### 07. Student offices and handouts

Each student's office, the handouts in it, visiting other offices, and the student's personal agent.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [OFF-1](07-offices-and-handouts.md#off-1-open-your-handouts-from-any-room) | Open your handouts from any room | PR 2.7, Site PR 1.2 | Do this round | S |
| [OFF-2](07-offices-and-handouts.md#off-2-share-contact-details-with-a-classmate-if-both-opt-in) | Share contact details with a classmate, if both opt in | PR 4.1 | Decide (suggested: a smaller version) | M |
| [OFF-3](07-offices-and-handouts.md#off-3-an-end-of-course-summary-of-the-feedback-you-received) | An end-of-course summary of the feedback you received | PR 6.7 | Decide (suggested: a smaller version) | M |
| [OFF-4](07-offices-and-handouts.md#off-4-each-student-gets-a-personal-agent-that-lives-in-their-office) | Each student gets a personal agent that lives in their office | Instructor 1, Instructor 2 | Do this round | L |

### 08. Classroom

The Classroom, which is closed today, and what it does when it opens.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [CLS-1](08-classroom.md#cls-1-open-the-classroom-your-agent-attends-class-reads-the-live-transcript-and-gives-you-a-summary) | Open the Classroom: your agent attends class, reads the live transcript, and gives you a summary | Instructor 1 | Do this round | L |
| [CLS-2](08-classroom.md#cls-2-a-what-did-we-miss-debate-between-student-agents-after-class) | A "what did we miss?" debate between student agents after class | PR 6.8 | Decide (suggested: later) | L |

### 09. Prep Room, Computer Lab and new rooms

The two working rooms as they are, and proposals for new rooms and activities.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [RMS-1](09-prep-room-computer-lab-new-rooms.md#rms-1-use-the-prep-room-for-student-meetings) | Use the Prep Room for student meetings | PR 4.3 | Decide (suggested: a smaller version) | S |
| [RMS-2](09-prep-room-computer-lab-new-rooms.md#rms-2-an-interview-practice-room-with-a-mock-interviewer) | An interview practice room with a mock interviewer | PR 6.2 | Decide (suggested: later) | L |
| [RMS-3](09-prep-room-computer-lab-new-rooms.md#rms-3-a-monthly-ai-quiz) | A monthly AI quiz | PR 6.1 | Decide (suggested: later) | M |

### 10. Students and agents talking to each other

Chat between students, and messages between the agents that act for them.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [SOC-1](10-students-and-agents.md#soc-1-group-chats-that-work-from-anywhere-on-the-campus) | Group chats that work from anywhere on the campus | PR 5.3 | Decide (suggested: later) | L |
| [SOC-2](10-students-and-agents.md#soc-2-students-agents-can-message-each-other) | Students' agents can message each other | Instructor 2 | Do this round | L |
| [SOC-3](10-students-and-agents.md#soc-3-agents-find-a-meeting-time-that-works-for-everyone) | Agents find a meeting time that works for everyone | PR 4.3 | Decide (suggested: later) | M |

### 11. A plain course website

Ordinary web pages that show the same course information as the campus.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [WEB-1](11-plain-website.md#web-1-plain-pages-for-the-schedule-lecture-notes-handouts-and-announcements) | Plain pages for the schedule, lecture notes, handouts and announcements | Site PR 1.1 | Decide (suggested: do) | M |
| [WEB-2](11-plain-website.md#web-2-a-home-page-with-this-weeks-updates-at-the-top) | A home page with this week's updates at the top | Site PR 1.3 | Decide (suggested: do, with WEB-1) | S |

### 12. Accounts, data and deployment

Sign-in, what is stored, the limits every update must respect, and one shared building block.

| Update | What changes | From | Status | Size |
|---|---|---|---|---|
| [BASE-1](12-accounts-data-deployment.md#base-1-a-small-saved-record-for-each-student-what-they-have-seen-opened-and-chosen) | A small saved record for each student: what they have seen, opened and chosen | Needed by CAM-1, CAM-7, LIB-3, LIB-5, ANN-2, OFF-1, OFF-2 | Do this round | S |

