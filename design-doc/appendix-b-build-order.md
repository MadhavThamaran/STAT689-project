# Appendix B: build order

The order in which the coding agent builds the updates. An update comes after everything it depends on. Inside a step, the updates are built from top to bottom.

## Rules for the build

1. Build one update at a time, as one change that can be reviewed on its own. Name the update id in the change.
2. An update is done when every check under its "How we check it" passes, and the checks of updates built earlier still pass.
3. Build only updates whose status is Do this round. An update marked Decide waits until the review of its section has settled it.
4. When an update changes how the website works for students, change the site guide file in the same piece of work (TA-10 says where it is). The welcome guide and the TA both read it.
5. Follow the ten rules in section 12 in every update.
6. Where a section says "Not verified", check it in the code or on the running site before building on it, and correct the section if it was wrong.

## Step 1. Foundations

Three things that many later updates stand on: the student record, the course dates, and one way to show loading and failure.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| BASE-1 | A small saved record for each student: what they have seen, opened and chosen | S | Do this round | none |
| ANN-3 | A "This week" line: the topic, what is due, a link to the outline | M | Do this round | none |
| PAN-3 | Clear loading and failure messages, with a Retry button | S | Do this round | none |

## Step 2. Finding your way

Small changes to the map and the panel. None needs the TA brain.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| CAM-3 | A click that cannot be walked to says why | S | Do this round | none |
| CAM-5 | Closed rooms say why they are closed and when they open | S | Do this round | CAM-3 |
| CAM-4 | Tell virtual students, classmates and yourself apart on the map; virtual students greet you | S | Do this round | none |
| CAM-6 | Name labels never cover a room sign | S | Do this round | none |
| CAM-2 | A "Go to" menu that takes you to a room | S | Do this round | none |
| CAM-1 | A welcome guide on the first visit, and a Help button | S | Do this round | BASE-1 |
| PAN-1 | Collapse the room panel, or switch between Chat and Room tabs | M | Do this round | none |
| PAN-2 | Show the current room next to the chat box | S | Do this round | none |
| PAN-4 | A warning before the idle disconnect | S | Do this round | none |
| PAN-6 | Labels and live regions for screen readers | S | Do this round | CAM-2 |

## Step 3. Course news

Announcements, handouts and the bell.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| ANN-1 | Announcements at the top of the panel in every room, not only in offices | M | Do this round | none |
| OFF-1 | Open your handouts from any room | S | Do this round | PAN-3 |
| ANN-2 | A notices bell with an unread count | M | Do this round | BASE-1, ANN-1, OFF-1 |

## Step 4. The TA's answers

How answers look, what the TA knows about dates and the website, and the conversation that comes back.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| TA-2 | Math, Markdown and code render in the chat | M | Do this round | none |
| TA-5 | Chat history comes back after a reload | M | Do this round | TA-2 |
| TA-3 | A long answer opens as a full page | M | Do this round | TA-2, TA-5 |
| TA-6 | A "My conversations" page with Markdown export | M | Do this round | TA-5 |
| TA-1 | Correct answers about dates, deadlines and grading | M | Do this round | ANN-3 |
| TA-10 | The TA can explain how to use the website | S | Do this round | CAM-1 |

## Step 5. The Library and sources

Grouped readings, addresses inside readings, and citations that link to them. TA-12 changes the same functions as TA-4, so the two are built together.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| LIB-1 | Real titles, grouped by topic, with this week's deck marked | M | Do this round | ANN-3 |
| LIB-2 | A jump-to-section menu inside long decks | M | Decide (suggested: do, with TA-4) | none |
| TA-4 | Citations link to the exact slide or passage | L | Do this round | LIB-2 |
| TA-12 | Follow-up questions search every reading, not only the last one named | M | Decide (suggested: do) | none |
| LIB-3 | Mark the readings you have not opened | M | Do this round | BASE-1 |

## Step 6. The TA Office

Several students at once. TA-8 is built only if the office stays one student at a time.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| TA-9 | The TA talks with several students at once, and no message is dropped | L | Do this round | none |
| TA-7 | The TA greets you in the TA Office, and there is a Leave button | S | Do this round | TA-9, ANN-3 |
| TA-8 | See that the TA Office is busy before walking there, and wait in a queue | M | Decide (suggested: only if the office stays one at a time) | TA-9, CAM-2 |

## Step 7. Agents

A personal agent for each student, then the two things it does for you.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| OFF-4 | Each student gets a personal agent that lives in their office | L | Do this round | BASE-1 |
| CLS-1 | Open the Classroom: your agent attends class, reads the live transcript, and gives you a summary | L | Do this round | OFF-4, BASE-1, CAM-5 |
| SOC-2 | Students' agents can message each other | L | Do this round | OFF-4 |

## Step 8. Updates that wait for a decision

Each of these is built only after its status is changed to Do this round. They do not depend on each other, except where the table says so.

| Update | What changes | Size | Status | Depends on |
|---|---|---|---|---|
| ANN-4 | A calendar of deadlines | S | Decide (suggested: a smaller version, with ANN-3) | ANN-3 |
| PAN-5 | A layout that works on phones | M | Decide (suggested: a smaller version) | CAM-2 |
| CAM-7 | Students choose how their avatar looks | M | Decide (suggested: a smaller version) | BASE-1, CAM-4 |
| LIB-4 | A weekly AI newsletter on the Library board | M | Decide (suggested: a smaller version) | ANN-1 |
| LIB-5 | A student discussion board | M | Decide (suggested: do) | BASE-1, ANN-2 |
| RMS-1 | Use the Prep Room for student meetings | S | Decide (suggested: a smaller version) | none |
| OFF-2 | Share contact details with a classmate, if both opt in | M | Decide (suggested: a smaller version) | BASE-1 |
| OFF-3 | An end-of-course summary of the feedback you received | M | Decide (suggested: a smaller version) | TA-6, LIB-3 |
| WEB-1 | Plain pages for the schedule, lecture notes, handouts and announcements | M | Decide (suggested: do) | none |
| WEB-2 | A home page with this week's updates at the top | S | Decide (suggested: do, with WEB-1) | WEB-1, ANN-3 |

## Step 9. Finish

1. Bring the README files in the website repository up to date with what was built. Today they describe six offices, a role menu and rooms that change the TA's skill, none of which is in the code.
2. Read the site guide file once more against the finished website.
3. Run every check in the doc one last time on the deployed site, with two test students and the instructor.

## Left for a later round

These are suggested for later. Each section says why and what the update would need.

| Update | What changes | Size | Depends on |
|---|---|---|---|
| TA-11 | Keep track of the topics each student finds hard | L | TA-4, TA-5 |
| ANN-5 | An email reminder for a message left unread for three days | M | ANN-2, OFF-4 |
| CLS-2 | A "what did we miss?" debate between student agents after class | L | OFF-4, CLS-1, SOC-2 |
| RMS-2 | An interview practice room with a mock interviewer | L | OFF-4, TA-9 |
| RMS-3 | A monthly AI quiz | M | none |
| SOC-1 | Group chats that work from anywhere on the campus | L | BASE-1, PAN-1 |
| SOC-3 | Agents find a meeting time that works for everyone | M | OFF-4, SOC-2 |
