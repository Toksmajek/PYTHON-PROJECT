# Bash course progress through Module 10

Saved December 1, 2026 from our course conversation.

This record preserves the checks and explanations available in the chat for Modules 4–10. The original full lesson worksheets and Modules 1–3 were not located. These notes are a study summary, not a copy of missing worksheets.

## M04 — Viewing files and redirecting output

Check: Which symbol adds text, > or >>? Does cat change the file?

- `>>` appends command output to the end of a file.
- `>` writes output to a file, replacing its existing contents.
- `cat notes.txt` reads and displays the file. By itself, it does not change the file.
- Redirection can save cat's output into another file.

Example:
```bash
echo "First lesson" > notes.txt
echo "Second lesson" >> notes.txt
cat notes.txt
```

Your answer correctly identified >> as appending. Correction: cat by itself displays contents without editing them.

## M05 — Copying and moving

Check: You want an extra copy while keeping the original. Choose cp or mv?

Your answer: cp. Correct.

```bash
cp notes.txt notes-backup.txt
```

cp copies. mv moves or renames. Use cp -r to copy a directory and its contents.

## M06 — Filename capitalization

Check: If cat Notes.txt fails but ls shows notes.txt, what is likely wrong?

Your answer correctly identified the capital N. In a case-sensitive filesystem, Notes.txt and notes.txt are different names. This example concerns filesystem behavior. Python identifiers are also case-sensitive, but Python is not what determines this shell filename lookup.

```bash
cat notes.txt
```

Checkpoint recorded: finished Module 6, resume at Module 7.

## M07 — Searching and pipes

Check: Does grep repair the problem it finds? What does the pipe do?

Correction: grep searches for matching text and displays matching lines. It does not repair the problems described by those lines.

Your pipe explanation was correct. A pipe sends one command's standard output into another command's standard input.

```bash
cat app.log | grep "ERROR"
```

cat outputs the log. The pipe passes that text to grep. grep displays lines containing ERROR. Finding a database error does not fix the database.

Equivalent direct search:
```bash
grep "ERROR" app.log
```

## M08 — Permissions

Check: Does chmod 600 encrypt a file? Should every Permission denied error be answered with sudo?

Your answers were correct.

- chmod 600 gives the owner read and write permissions, with no permissions for group or others.
- It does not encrypt the contents.
- Check ownership, permissions, and whether you should have access before using sudo.
- Use sudo when the authorized task actually requires administrator privileges.

Example:
```bash
ls -l notes.txt
chmod 600 notes.txt
```

The digits represent owner, group, and others. Read = 4, write = 2, execute = 1. Thus 6 = read + write.

## M09 — Interrupting a command

Check: When sleep 30 is waiting, which shortcut returns you to the prompt before 30 seconds?

Your answer: Ctrl + C. Correct.

```bash
sleep 30
```

Press Ctrl + C to interrupt this foreground command and return to the prompt.

## M10 — Disk space and RAM

Check: Which tool checks filesystem space, and which checks RAM? Is du -sh a memory report?

Your answers were correct.

| Command | What it reports |
|---|---|
| df -h | Used and available space on filesystems |
| df -h ~ | Space on the filesystem containing your home directory |
| free -h | RAM and swap usage on Linux |
| du -sh | Total disk usage of the current directory and its contents |
| du -sh folder | Total disk usage of the named folder and its contents |

-h displays human-readable units. For du, -s requests a summary.

These examples target a Linux/Bash learning environment. free may be unavailable in Git Bash on Windows.

## Progress

- Modules 4–6 checks reviewed from earlier messages.
- Module 7 grep misconception corrected.
- Modules 8, 9, and 10 checks answered correctly.
- Next checkpoint: Module 11. Its title and lesson content need to be taken from the course outline.
- User requested saving the lessons and exercises to GitHub after Chapter 10.
