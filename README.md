# Sharp Clear Writing Skill

A Codex skill that helps turn rough prose into writing that is clearer, tighter, and easier to read.

I built this as a small experiment: take notes from three writing books, distill the overlapping principles, and turn them into a reusable editing method for Codex. The goal is not to make writing sound generic. The goal is to preserve the writer's meaning and voice while removing the friction that makes readers quit.

## What It Does

The skill activates when you ask Codex to write, rewrite, sharpen, simplify, edit, critique, or improve prose.

It focuses on six moves:

- Find the real point.
- Diagnose the reader's burden.
- Improve structure before polishing sentences.
- Cut clutter.
- Sharpen language.
- Strengthen the ending.

## Why I Made It

Most writing advice is easy to admire and hard to apply in the moment.

I wanted a practical version I could reuse: not a summary of writing principles, but a working editing habit. The skill turns a few durable ideas into a repeatable workflow Codex can apply to emails, posts, essays, memos, product writing, personal stories, and drafts that need to be clearer.

## Source Inspiration

The knowledge base was distilled from:

- Steven Pressfield, `Nobody Wants to Read Your Sh*t`
- William Zinsser, `On Writing Well`
- Matthew Dicks, `Storyworthy`

The repo does not include the books or raw extracted text. It includes my synthesized reference notes and the Codex skill built from them.

## How To Use

Install or copy the skill folder into your Codex skills directory:

```bash
~/.codex/skills/sharp-clear-writing
```

Then ask Codex something like:

```text
Use $sharp-clear-writing to rewrite this draft so it is sharper, simpler, clearer, and more reader-focused.
```

Or:

```text
Use $sharp-clear-writing to critique this draft. Be direct and identify the highest-leverage fixes first.
```

## Files

- `SKILL.md`: the Codex skill instructions.
- `references/writing-knowledge-base.md`: the supporting writing method and checklist.

## Design Principle

The skill follows one simple standard:

> The draft has one clear point, respects the reader's time, opens with a reason to care, uses simple language, cuts repeated or defensive material, preserves a real human voice, moves with visible structure, and ends by making the takeaway unmistakable.

## Status

This is my first GitHub showcase for a personal Codex skill. I expect to keep improving it as I use it on real drafts.
