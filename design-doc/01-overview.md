# 01. Overview

This section says what the course website is today, who uses it, and what runs behind it. It has no updates of its own. The other sections rely on the words and facts here.

## What the website is

The course website is a virtual campus. You open it in a browser and see a map. You have a small avatar on the map and an office with your name on it. You walk between rooms with the arrow keys or by clicking. A panel beside the map shows what the room you are in has to offer, and a chat box.

It is the course's home for readings, handouts, announcements and questions. An AI teaching assistant, the TA, sits in one of the rooms and answers questions from the course readings.

## Who uses it

| Who | What they are on the campus |
|---|---|
| A student | An avatar with a name label, and one office. Signs in before the page opens. |
| The instructor | Has no avatar. Sees the campus from the TA's position and has a panel of tools: pin a post, upload a reading or a handout, edit the list of repositories, speak as the TA, turn on the lecture microphone. |
| The TA | An AI. It stands in the TA Office and never moves. It answers in the chat when you are in the room with it. |
| A virtual student | An AI that stands in for an office no student has claimed. It answers when you chat in its office. Five of the ten offices can have one. |

Students cannot choose a role. The server decides who is a student and who is the instructor from the sign-in.

## A tour of the campus

The map is 43 tiles wide and 21 tiles tall. It has three bands.

**Top: ten student offices.** Each office belongs to one student. Its sign shows the student's name. Any student can walk into any office. Every office shows the class announcements board. Your own office also lists your handouts.

**Middle: the hall.** The hall connects everything. It has no board.

**Bottom: five rooms.**

| Room | State today | What is there |
|---|---|---|
| Classroom | Closed. It has no door. | Nothing yet. See section 08. |
| Prep Room | Closed. It has no door. | Nothing yet. See section 09. |
| Library | Open | The shelf of course readings, the "up next" lines from the schedule, and the Library board. |
| Computer Lab | Open | A list of project repositories as link cards, and the Computer Lab board. |
| TA Office | Open, one student at a time | The TA. |

**Chat reaches the room you are in.** When you send a message, everyone whose avatar is in the same room sees it. There are no private messages between students and no group chats. The TA answers only in the TA Office, because that is where it stands.

**The side panel changes with the room.** In the hall and the TA Office it shows only a header and the chat. In an office, the Library or the Computer Lab it also shows that room's lists and board.

Code: the map is built in `virtual_space/server/map.ts` (`ROOMS`, `CLASSROOM_OPEN`, `PREP_ROOM_OPEN`). The room logic is in `virtual_space/server/rooms/MainRoom.ts`. The browser side is `virtual_space/client/src/main.ts` and `virtual_space/client/static/index.html`.

## What runs behind it

Two servers run together in one container.

| Server | Folder | What it does |
|---|---|---|
| The campus server | `virtual_space/` | Serves the page, runs the map, moves avatars, carries the chat, keeps the boards, the handouts and the list of repositories. It is the only server a browser can reach. |
| The TA brain | `virtual_ta/` | Holds the course readings and the schedule, finds the passages that match a question, calls the language model, and keeps each student's conversation. It listens only to the campus server. |

When you ask the TA something, the campus server passes your message to the TA brain along with who you are and the latest announcements. The brain searches the readings, builds a prompt, calls the model, and sends back the answer and the titles of the readings it used.

A third small process copies the saved files to storage every couple of minutes, and brings them back when the container starts.

**What is saved and what is not.** Boards, handouts and your answers to them, the repository list, the readings, the schedule and every chat turn are saved to files. Where avatars stand, who is in the TA Office and the chat lines on your screen are kept in memory only. They are gone after a restart or a page reload.

**The site sleeps.** When nobody is connected the container stops. It starts again when the next person opens the page.

Section 12 has the details and the limits that every update must respect.

## Built, but switched off

Some parts exist in the code and cannot be used today. Several updates in this doc turn them back on or replace them, so it helps to know they are there.

- **Four of the TA's five skills.** The TA brain has five skills: coach (answer questions from the readings), classroom (answer from a live lecture transcript), author (draft notes and slides), review (review a pull request) and announce (draft a class post). A setting forces every message to the coach skill. The other four cannot be reached. Code: `virtual_ta/server/router.ts` (`SINGLE_SKILL`, `CLASSROOM_ENABLED`).
- **The Classroom and the Prep Room.** Both are drawn on the map with a construction sign and no door.
- **The lecture transcript.** The instructor can turn on a microphone during class. The speech is turned into text in the browser and saved by the TA brain. Nothing reads it yet.
- **Rooms that change what the TA does.** The TA used to switch skills depending on the room it stood in. Today it never leaves the TA Office and the campus server sends no skill.

The README files in the website repository still describe some of this as working. They also say there are six offices and a role menu. The code has ten offices and no role menu. This doc follows the code. Bringing the README files up to date is the last step in Appendix B.

## Words this doc uses

| Word | Meaning |
|---|---|
| Campus | The map and everything on it. |
| Room | A walled area of the map with a name: an office, the hall, the Library and so on. |
| Office | A student's own room. |
| Slot | One of the ten office places. The instructor gives a slot to a student. |
| Side panel | The column beside the map with the room's lists, the board and the chat. |
| Board | A list of posts pinned by the instructor. There are three: class announcements, the Library board and the Computer Lab board. |
| Announcement | A post on the class announcements board. |
| Reading | A file of course material in the Library: lecture slides, notes or a paper. |
| Handout | A short text the instructor gives out for students to read and rate, section by section. |
| Schedule | The list of class meetings and topics. The code calls it the agenda. |
| The TA | The AI teaching assistant on the campus. |
| TA brain | The server that produces the TA's answers. |
| Virtual student | An AI that stands in an unclaimed office. The code also calls it a stand-in. |
| Personal agent | New in this doc (OFF-4). An AI that belongs to one student, lives in that student's office and acts for them. |
| Student record | New in this doc (BASE-1). A small saved file per student that remembers what they have seen, opened and chosen. |
| Instructor | The person who runs the course. The code calls this role admin. |
| Model | The language model that the TA, the virtual students and the personal agents call to write their replies. |

## The updates at a glance

The updates fall into five groups. The section in brackets has the details.

1. **Make the campus easier to use.** A welcome guide, a "Go to" menu, clear messages when something is closed, loading or broken, a chat box with more room, support for phones and screen readers. (02, 03)
2. **Make the TA a better study partner.** Correct answers about dates and grading, math that renders, longer answers when a question needs one, sources that link to the exact slide, a conversation that is still there after a reload. (04)
3. **Make course news hard to miss.** Announcements in every room, an unread count, a "This week" line, readings grouped by topic with the unread ones marked. (05, 06)
4. **Give every student an agent.** A personal agent that can attend class for you and bring back a summary, and can pass messages to a classmate's agent when you tell it to. The TA talks with several students at once. (04, 07, 08, 10)
5. **New places and activities.** A question board, a meeting room, a plain version of the website, and ideas that wait for a later round. (05, 09, 10, 11)
