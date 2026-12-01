# How to review the design doc

Your job in this step: find the parts of the design doc that came from your suggestions, check them, and propose changes as a pull request. You may also change any other part of the doc. This page takes you through it, from finding your parts to opening the pull request, with a section on working with an AI agent.

Read the [README](README.md) first. It explains how the doc is organized and what the labels mean.

## 1. Find your number

The design doc never uses names. It cites each suggestion by pull request number and item number.

1. Open the **Pull requests** tab of `jadexq/STAT689-project` and click **Closed**. Your suggestions pull request is there, merged.
2. The number after its title, such as `#2`, is your number.
3. Your suggestions are numbered in the order you wrote them. With number 2, your first suggestion is `PR 2.1`, your second is `PR 2.2`, and so on.

If your pull request went to `STAT689-website`, your label is `Site PR 1`, and your suggestions are `Site PR 1.1`, `Site PR 1.2`, and so on.

## 2. Find your updates

1. Open [Appendix A](appendix-a-suggestion-map.md). The first table has one row for each suggestion.
2. Find the rows that start with your number.
3. The column "Answered by" lists the updates that came from that suggestion. An update has a short name such as `TA-5`. Click it to jump to it.

One suggestion can lead to several updates, and one update can come from several classmates' suggestions. That is normal.

Inside a section, your suggestion appears in two places: in a bullet under "What students reported", and in the "From:" line under the update's title.

Some updates came from no student. They come from the instructor's list or from reading the code: [TA-9](04-virtual-ta.md#ta-9-the-ta-talks-with-several-students-at-once-and-no-message-is-dropped), [OFF-4](07-offices-and-handouts.md#off-4-each-student-gets-a-personal-agent-that-lives-in-their-office), [CLS-1](08-classroom.md#cls-1-open-the-classroom-your-agent-attends-class-reads-the-live-transcript-and-gives-you-a-summary), [SOC-2](10-students-and-agents.md#soc-2-students-agents-can-message-each-other), [TA-12](04-virtual-ta.md#ta-12-follow-up-questions-search-every-reading-not-only-the-last-one-named) and [BASE-1](12-accounts-data-deployment.md#base-1-a-small-saved-record-for-each-student-what-they-have-seen-opened-and-chosen). They are the largest changes in the doc, and anyone is welcome to review them.

## 3. What to check

For each update that came from your suggestion, go through these questions.

1. **Is the problem described correctly?** Read the bullet under "What students reported" that cites you. If it misses what you meant, fix it.
2. **Would the update fix your problem?** Read "What changes" and "How it should behave". If it solves a different problem from yours, say what is missing.
3. **Is it clear enough to build?** A coding agent builds from this text. Each numbered step should be specific enough that two people would build the same thing. Look for vague steps, such as "shows a helpful message", and make them exact.
4. **Is a case missing?** Think of what a real student does: reloads the page, loses the connection, opens two tabs, uses a phone, types nothing, types too much.
5. **Would the checks catch a mistake?** Each update has a list under "How we check it". If something could be built wrong and still pass, add a check.
6. **If the status is Decide, make the call.** Read the options. Change the status to `Do this round` or `Not this round`, keep the option you chose, and add one sentence that says why. You may disagree with what the draft suggests.
7. **Answer the open questions.** Each section ends with a list. For a question about one of your updates, write your answer into the update and delete the question. If only the instructor can answer it, such as a budget or a fact about the live site, leave it and add "for the instructor".

**You can change other parts too.** If you see something wrong or unclear in an update that is not yours, or in "What exists now", fix it. When you correct a statement about how the website works today, say in your pull request how you know: the file in `jadexq/STAT689-website` you read, or what you saw on the site.

**If an update needs no change,** leave it as it is and say so in your pull request, for example: "Checked, no change: TA-5, TA-6."

**If you want to propose a new update,** add it after the last update of the section it belongs to. Give it the next free number in that section, your label in the "From:" line, and the status `Decide`.

## 4. What a good change looks like

Small and exact. For example:

- Add a missing case as a new numbered step.
- Replace a vague step with the exact words shown on screen, the limit, or the order.
- Add a check to "How we check it".
- Correct the description of your problem.
- Change a status and give the reason.

A change that rewrites a whole section, or changes its style, is hard to read and likely to clash with a classmate's change. Classmates may be editing the same file, sometimes the same update.

## 5. Rules for the files

- **Edit only the section files,** `01-overview.md` to `12-accounts-data-deployment.md`.
- **Do not edit** `README.md`, `appendix-a-suggestion-map.md` or `appendix-b-build-order.md`. A script builds them from the section files after your change is merged.
- **Keep each update's title and the line under it in the same form:**
  `**From:** PR 1.2, PR 2.5 · **Status:** Do this round · **Size:** M · **Depends on:** none`
  Change the values if you need to. Do not change the form. The script reads this line.
- **A status is one of three:** `Do this round`, `Decide (suggested: ...)`, `Not this round`.
- **No names.** Do not write a classmate's name, a GitHub username or an email address. Cite suggestions by label, such as `PR 2.3`.
- **Write the way the doc is written:** short, plain sentences, the point first.
- **Do not write about security problems here.** If you find a way the website could be misused, do not put it in the doc or in a pull request, because both are public. Email the instructor.

## 6. Send your change

There are two ways. Use the first for a few sentences. Use the second for larger changes, or if you work with an AI agent.

### A. In the browser

1. In `jadexq/STAT689-project`, open the section file you want to change.
2. Click the pencil icon at the top right of the file.
3. Make your change.
4. Click **Commit changes**, write a short message, then click **Propose changes**.
5. Click **Create pull request**.

GitHub puts your change on a new branch in your fork. You do not need to sync anything first. Each file you edit this way becomes its own pull request.

### B. On your computer

1. Open your fork of `STAT689-project` on GitHub and click **Sync fork**. Your fork is from before the design doc was added.
2. Clone your fork.
3. Make a new branch. Do not work on `main`.
4. Edit the section files.
5. Look at the difference before you commit. Every changed line should be one you meant to change.
6. Commit, and push the branch to your fork.
7. On GitHub, click **Compare & pull request**. Check the line at the top: the base repository is `jadexq/STAT689-project` and the base branch is `main`.

```bash
git clone https://github.com/YOUR-USERNAME/STAT689-project.git
cd STAT689-project
git switch -c review-ta-5
# edit files in design-doc/
git diff
git add design-doc
git commit -m "Review TA-5 and TA-6"
git push -u origin review-ta-5
```

### The pull request

- **Title:** the updates you changed, for example "Review TA-5 and TA-6".
- **Description:** what you changed and why, one line per change. Then the updates you checked and left alone.
- **Size:** one pull request per section file is the easiest to merge. One pull request for all your changes is also fine.

If your change clashes with a classmate's, the two are sorted out in the pull request before either is merged. You may be asked a question there.

## 7. Working with an AI agent

An AI agent is welcome in this step. It is there to assist you. It does not do the review for you. The review is yours.

### What stays with you

- **Whether the doc describes your problem the way you meant it.** You wrote the suggestion. Only you know.
- **Whether the update would fix it for you.**
- **Every decision:** the status of a `Decide` update, and the answer to an open question.
- **What goes into the pull request.** You read the diff, and you are its author.

### What the agent is good for

- Finding the updates that came from your suggestions, and giving you a short summary of each.
- Checking what the doc says against the website's code in `jadexq/STAT689-website`.
- Pointing out vague steps, missing cases and weak checks, for you to accept or reject.
- Turning what you decided into exact wording, in the form the doc uses.
- The git steps: the branch, the commit, the pull request.

### Tell the agent who you are

The agent does not know which suggestions are yours. The doc has no names in it, so it cannot work this out by itself. Tell it at the start:

- **Your pull request number,** such as `#2`. If you do not remember it, give the agent your GitHub username and let it look the number up among the closed pull requests of `jadexq/STAT689-project`.
- **If your pull request went to `STAT689-website`,** tell it your label is `Site PR 1`.
- **Where the files are:** your clone of your fork of `STAT689-project`, and a clone of `jadexq/STAT689-website` so it can read the code.
- **To read this file first.**

Your username is for the agent only. It must not be written into the doc.

A first message could look like this:

```text
I am reviewing the design doc in this repository, and you are assisting me.
Read design-doc/instructions.md first and follow section 7.
My pull request number is #__ .   (or: My GitHub username is __ . Find my pull request number.)
The website's code is in ../STAT689-website .
Start by listing the updates that came from my suggestions, with two lines on each. Do not edit anything yet.
```

### A way to work

1. **The agent finds your updates.** It reads this file, the README and Appendix A, and lists the updates that came from your suggestions.
2. **You read them and say what you think.** What is right, what is wrong, what is missing, and your choice for each update marked `Decide`.
3. **The agent adds what it found.** Unclear steps, missing cases, statements that do not match the code. You say which of these you accept.
4. **The agent makes the edits you agreed on,** and no others.
5. **You read the whole diff.** If it touched a line you did not ask about, undo it. If it states something about the website that you cannot confirm, take it out.
6. **You open the pull request.** The agent may draft the description. You check that it says what you changed and why.

### Rules to give the agent

Left alone, an AI agent tends to do the whole review itself and to rewrite the whole file. Your pull request would then hold the agent's opinions, not yours, with hundreds of changed lines that clash with every classmate who touched the same file. Paste these rules at the start:

```text
You are assisting me with the review of a design document for a website. I do the review. Follow these rules.

Your role
1. If I have not told you my pull request number or my GitHub username, ask me before anything else. You need it to find my suggestions in design-doc/appendix-a-suggestion-map.md.
2. Do not decide for me. Do not change a Status or answer an open question unless I have told you my decision.
3. Tell me what you found first, and wait. Edit a file only after I say which changes to make.
4. Do not commit, push or open a pull request until I have seen the diff and said yes.

Editing
5. Change only the updates I name. Leave every other line of the file exactly as it is.
6. Make the smallest edit that does the job. Do not rewrite, reorder, re-wrap or restyle text that is not wrong.
7. Do not edit README.md, appendix-a-suggestion-map.md or appendix-b-build-order.md.
8. Keep each update's heading and the line under it (From, Status, Size, Depends on) in the same form. Change only the values.
9. A status is one of: "Do this round", "Decide (suggested: ...)", "Not this round".

Content
10. Never write a person's name, a GitHub username or an email address in the doc. Cite suggestions by label, such as PR 2.3, Site PR 1.3 or Instructor 1.
11. Write short, plain sentences with the point first. No em dashes. No filler words.
12. A statement about how the website works today must be true of the code in jadexq/STAT689-website. If you cannot check it, start it with "Not verified:" or leave it out.
13. Each step under "How it should behave" must be specific enough to test. Each update keeps a "How we check it" list.
14. Do not describe security weaknesses.

When you finish
15. Show me the diff, and list each change in one line with its reason.
```

## 8. Before you open the pull request

- [ ] I found every update that came from my suggestions and read it.
- [ ] Each change is small, and I can say why I made it.
- [ ] I did not edit the README or the two appendices.
- [ ] The line under each update's title still has the same form.
- [ ] There are no names, usernames or email addresses in my change.
- [ ] The decisions in my change are mine, not an AI agent's.
- [ ] I read the whole diff, including what an AI agent wrote.
- [ ] My description lists what I changed, and what I checked and left alone.
