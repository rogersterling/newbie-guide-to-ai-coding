# Lesson 2: Context windows

Time: 5 to 10 minutes

## What you will learn

You will learn why one endless chat gets worse over time, and how separate chats can still work on the same project.

## Say this to Codex

```text
Help me complete Lesson 2. Explain context windows with a concrete example, then guide me through using two chats in this same project.
```

## A context window is a working desk

A context window is the amount of conversation and supporting material the model can actively work with at one time.

Picture a desk. You can do good work when the current plans and a few useful files are spread out in front of you. If every old receipt, note, error message, and unrelated idea stays on the desk forever, it becomes harder to find what matters.

A long chat has the same problem. Old details compete with the current goal. The model may miss a newer decision or follow an instruction that no longer matters.

Starting a fresh chat clears the conversational desk. It does not erase your project files. Chats inside the same project can read the same folder, including notes and decisions saved there.

## When to keep the same chat

Continue the current chat when you are still working toward the same result.

Example:

```text
Build a simple home page for my dog-walking business.
```

These follow-ups belong in the same chat:

```text
Make the headline shorter.
Change the button to green.
The photo is too large on my phone. Fix it.
```

They all refine the same home page.

## When to start a new chat

Start a fresh chat when the outcome changes.

The dog-walking project might have separate chats named:

- Build the home page
- Add a booking request form
- Fix the phone layout
- Write a launch checklist

Each chat stays focused. They all use the same project folder.

A separate personal task, such as planning a vacation or sorting tax documents, belongs in another project because it uses different files and has a different purpose.

## Try it with two chats

In the current course project, use your first chat to say:

```text
Create a short file named LEARNING-NOTES.md. Write the difference between a project and a chat in two plain sentences.
```

After Codex creates the file, start a new chat inside this same project. Say:

```text
Read LEARNING-NOTES.md. Tell me what it says, then add one example of when I should start a new chat. Keep the whole file under six lines.
```

The second chat did not need the first conversation. It used the file both chats share. This is why useful decisions belong in project files instead of living only in a long conversation.

## A good default

Ask yourself one question: “Am I still trying to produce the same result?”

- If yes, continue the chat.
- If the result has changed, open a new chat in the same project.
- If the idea and files have changed, create or open a different project.

## Finish line

Lesson 2 is complete when:

- you can describe a context window as limited working space
- you used two chats in one project
- the second chat successfully read a file created by the first

Ask Codex to verify the exercise and update `PROGRESS.md`.

Official reference: [Projects, chats, and tasks](https://learn.chatgpt.com/docs/projects)
