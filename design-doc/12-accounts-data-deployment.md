# 12. Accounts, data and deployment

This section says how the website knows who you are, what it stores, and how it runs. These are the limits that every update in the other sections has to respect. It also defines one shared building block, the student record, that several updates use.

It describes how things work, not the settings themselves. Account names, addresses and keys are kept out of this doc.

## What exists now

### Signing in

- The website sits behind a sign-in page run by the hosting platform. You cannot reach any page of the campus without signing in, and only accounts the instructor has allowed get through.
- After sign-in, the platform attaches a signed note to every request saying which account it is. The campus server checks the signature and the expiry on that note itself and takes the account from it. If the note is missing or wrong, the connection is refused.
- The browser never tells the server who you are or what role you have. A student cannot become the instructor by changing anything on their side.
- There are two roles. An account on the instructor list is the instructor. Everyone else is a student.
- The instructor has no avatar. There is no way today for the instructor to see the campus as a student does with the same account.

Code: `virtual_space/server/identity.ts` (`identify`); `virtual_space/server/rooms/MainRoom.ts` (`onJoin`).

### The roster and the offices

- There are ten offices, fixed in the code. An eleventh student would have no office.
- The instructor's settings say which account holds which office and what name to show. The server reads these when it starts. Changing them needs a restart.
- An allowed account that holds no office can still walk around and chat. It starts in the hall and has no handouts.
- One account has one avatar. If you open the campus in a second tab, the second tab takes the avatar. The first tab stays open but no longer does anything, and it is not told.
- The page accepts at most 20 connections at once. The instructor counts as one, and so does a seat held for someone whose connection just dropped.

Code: `virtual_space/server/roster.ts` (`SLOTS`, `slotFor`, `displayNameFor`); `virtual_space/server/rooms/MainRoom.ts`.

### What other students can see about you

- Your display name, on your avatar, on your office sign and on your chat messages.
- Where your avatar is.
- What you say in a room, if they are in that room.

Your sign-in address is shown to you in the panel header. It is not sent to other students.

### What is stored

The campus server and the TA brain each keep a data folder. Everything saved is a plain file in one of them.

| What | Kept by | Form |
|---|---|---|
| The three boards | Campus | One file with all posts. Each board keeps its newest 50. |
| The repository list | Campus | One file. |
| Handouts | Campus | One file per handout. |
| Your handout answers | Campus | One file per student per handout. The file is named with a code made from your account, not with your name. |
| The event log | Campus | One file per server start. It records who joined and left, every chat line with the speaker's name, the room and the text, the instructor's actions, and handout activity. It does not record movement. |
| Readings | TA brain | The files the instructor uploaded, and a list of them. |
| The schedule | TA brain | A reading marked as the schedule: a table of dates, topics and homework. |
| Your TA conversation | TA brain | One file per student, one line per turn, with the text of your question and the TA's answer. |
| Questions collected per reading | TA brain | One file per reading. The questions carry no names. |
| The lecture transcript | TA brain | One file per day. |

What is kept in memory only, and lost on a restart: where avatars stand, who is in the TA Office, the idle clocks, the last 30 chat lines of each room, and the last 12,000 characters of the lecture transcript.

**Who can read the stored files.** The instructor can. Students cannot, apart from what the pages show them: the boards, the readings, their own handout answers. Nothing is deleted automatically.

Code: `virtual_space/server/paths.ts` (`DATA_DIR`); `virtual_space/server/boards.ts`; `virtual_space/server/repos.ts`; `virtual_space/server/handouts.ts`; `virtual_space/server/logger.ts`; `virtual_ta/server/paths.ts`; `virtual_ta/server/logger.ts`; `virtual_ta/server/materials.ts`.

### How it runs

- The campus server, the TA brain and a small sync process run together in one container. If either server stops, the container stops.
- **One copy only.** There is one container, one campus server and one room that everybody joins. Nothing is shared between copies, so a second copy would be a second, separate campus that overwrites the first one's saved files.
- **The data folders are temporary.** They are filled from a saved archive when the container starts. While it runs, the sync process checks for changed files every 30 seconds and, at most once every 2 minutes, packs both folders and uploads them. It uploads once more when the container is told to stop, and keeps one dated copy per day.
- **A crash can lose the last two minutes or so** of saved changes.
- **The site sleeps.** When nobody is connected, the container stops. The next visitor waits while it starts and restores its files.
- **Every connection is cut after 60 minutes** by the platform. The page reconnects by itself and the server holds your avatar's place for 2 minutes. Not verified in the code: the 60 minutes is stated only in a comment.
- **The model is a separate service.** The TA brain and the campus server each call a language model over the network. Which provider and which model are settings. A call from the TA brain may take up to 180 seconds before it gives up; a call for a virtual student, 90 seconds. Neither retries.

Code: `docker/start.sh`; `docker/sync.mjs`; `Dockerfile`; `virtual_ta/server/llm.ts`; `virtual_space/server/llm.ts` (`chatLLM`).

## Rules for every update

These follow from the facts above. A reviewer can check any update in sections 02 to 11 against them.

1. **The server decides who you are.** A new page, route or message that returns a student's own data looks the student up from the sign-in, as the handout routes do with `identify`. It never takes an account or a role from the browser.
2. **Browsers reach only the campus server.** Anything students need from the TA brain goes through a route or a message on the campus server.
3. **Saved state is a small file in a data folder.** No database. New files go under the existing data folders, or they are not backed up. Keep them small, since the whole folder is packed and uploaded every time something changes.
4. **Write files safely.** Write to a temporary file and rename it, and do not let two writes to one file overlap, as `handouts.ts` does. The boards file and the event log do not do this today.
5. **Assume a restart at any time.** The site sleeps and connections are cut. Anything a student would miss goes to a file. Anything in memory can be rebuilt.
6. **One copy.** Do not design anything that needs two servers to agree.
7. **A model call is slow, costs money and can fail.** Say what the student sees while waiting and when it fails. Put a daily cap on anything a student can trigger again and again.
8. **No sign-in addresses in what other students receive, or in file names.** Use the display name on screen and the student key (BASE-1) in files.
9. **Say who can read it.** Any update that stores what a student writes says whether classmates and the instructor can see it.
10. **Ten offices, twenty connections.** An update that adds agents adds them on the server. They are not connections and do not count toward the twenty.

## Proposed updates

### BASE-1. A small saved record for each student: what they have seen, opened and chosen

**From:** Needed by CAM-1, CAM-7, LIB-3, LIB-5, ANN-2, OFF-1, OFF-2 · **Status:** Do this round · **Size:** S · **Depends on:** none

**What changes.** The campus server keeps one small file per student for things the website should remember about you: that you have seen the welcome guide, which readings you opened, which announcements you have seen, how your avatar looks. Today nothing of this kind is remembered, so every visit starts from zero. Several updates need the same thing, so it is built once here.

**How it should behave.**
1. Each account that signs in as a student gets a record the first time it is needed. A student with no office gets one too. The instructor has none.
2. The record is sent to that student's own browser when they join, and to nobody else.
3. The browser never sends a whole record. It sends a named change, such as "guide seen" or "these announcements seen". Each update that owns a field defines its own change and the checks on it.
4. The server can also change a record itself. For example, it marks a reading as opened at the moment it serves the reading page (LIB-3), so the count is right however you reached the page.
5. After any change, the server sends the new record to that student's open connection, if there is one. A second tab or another device shows the change at once if it is connected, and otherwise the next time it joins.
6. A change is saved within a second and survives a restart.
7. The record is capped at 16 kilobytes. A change that would take it over the cap is refused, and the page says so.
8. The instructor can clear one student's record. The student then sees the welcome guide again and everything counts as unread.

The fields, each owned by the update that adds it:

| Field | Meaning | Owner |
|---|---|---|
| `guideSeen` | The version number of the welcome guide you last closed | CAM-1 |
| `avatar` | The chosen `color` and `mark` | CAM-7 |
| `readingsOpened` | The ids of the readings you have opened | LIB-3 |
| `announcementsSeen` | The ids of the announcements you have seen | ANN-2 |
| `handoutsSeen` | The ids of the handouts you have seen in the bell or opened | ANN-2, OFF-1 |
| `repliesSeen` | How many replies you have seen on each of your questions | LIB-5 |
| `contact` | Your contact line (`text`) and its switch (`on`) | OFF-2 |

An update that needs a new field adds a row here.

**Where in the code.**
- **The student key.** Files are named with a code made from the account, never with the address. The handouts already make such a code in `virtual_space/server/handouts.ts` (`studentHash`). Move that function to a small shared file, `virtual_space/server/student-key.ts`, and use it for handout answers, student records, question board posts (LIB-5) and personal agents (OFF-4), so one student has one key everywhere. Existing handout answer files keep their names, since the function does not change.
- A new file `virtual_space/server/student-record.ts`: load a record, and one function, `changeRecord`, that takes a student key and a named change, checks it, saves `students/(student key).json` under the campus data folder, and reports the new record. Writes go through a temporary file and a rename, one at a time per file. Every change, from a room message or from a page route, goes through this one function.
- A small event emitter shared by `virtual_space/server/index.ts` and `virtual_space/server/rooms/MainRoom.ts`. `changeRecord` announces each change on it, and the room sends the new record to that student's connection in a `record` message. Other updates use the same emitter to tell the room about things that happen in page routes, such as a new handout (ANN-2).
- `virtual_space/server/rooms/MainRoom.ts`: add the record to the `init` message for a student. The room messages that carry changes are named by their owners: `markSeen` (ANN-2), `setAvatar` (CAM-7), and one for the guide (CAM-1) and the contact card (OFF-2).
- `virtual_space/client/src/main.ts`: keep the record in memory, replace it when a `record` message arrives, and redraw what depends on it.

**How we check it.**
- Close the welcome guide, reload: it does not come back. Open the campus in a private window with the same account: it does not come back there either.
- Send a change with a name that is not known: it is refused and the file does not change.
- Send a change from student A's connection: no message about it reaches student B's connection.
- Open a reading in a new tab while the campus is open: the campus tab receives a `record` message with that reading in `readingsOpened`.
- Restart the server: the record is unchanged.
- The file's name contains no part of the student's address.

**Not included.** The record does not hold chat, TA conversations or handout answers. Those have their own files. Layout choices such as which cards are folded (PAN-1) stay in the browser, since they belong to a device, not a person.

## Open questions

1. How long should chat logs, TA conversations and lecture transcripts be kept after the course ends? Today nothing is ever deleted.
2. Should the instructor be able to open the campus as a student, with an avatar, to see what students see? Today the instructor account never has one.
3. The updates in this doc add model calls: personal agents, class summaries, recaps. Is there a monthly budget they should stay inside? It would set the daily caps in OFF-4 and SOC-2.
4. Is the class expected to grow past ten students? The offices are fixed in the code, and a larger class means redrawing the map.
