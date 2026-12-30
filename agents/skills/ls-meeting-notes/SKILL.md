# Skill: Meeting Notes

**Use when:** the user is in a meeting or about to start one and wants notes taken, or a
meeting has ended and needs wrapping up. To prepare for a meeting beforehand, use
[`ls-meeting-prep`](../ls-meeting-prep/SKILL.md).

## The meeting folder

Each meeting has a folder, and every occurrence of a recurring meeting shares it:

```
agents/cache/meetings/<meeting>/
├── context.md                   what stays true between occurrences
├── <yyyy-mm-dd>-prep-doc.md     optional, from ls-meeting-prep
└── <yyyy-mm-dd>-notes.md        the notes, including the wrap-up
```

`<meeting>` is a short stub such as `platform-sync`. List the existing folders before
creating one, so that a meeting does not end up with two.

`context.md` holds the usual attendees, topics, structure, and anything else worth
knowing every time. Update it when one of those changes for good, not for a one-off.

These files are the session log for meeting work. Do not keep a separate one.

## Starting

Be ready before the meeting is. Read `context.md` and today's prep doc if there is one,
then create the notes file. Carry the prep doc's topics over as headings, along with the
points under them, so that the notes stand on their own.

If there is no `context.md`, do not hold up the meeting to write one. Start the notes and
fill in the context during the wrap-up.

## During the meeting

The user is listening to other people and typing short phrases to you. Stay out of the
way.

- **Write each note to the file as it arrives,** under the topic it belongs to. Add a
  heading when the conversation goes somewhere the prep doc did not.
- **Reply with as little as possible.** A word is enough. No summaries, suggestions, or
  follow-up questions.
- **Keep the user's meaning.** Expand shorthand only when you are sure of it. Where a note
  is unclear, record it as written and raise it in the wrap-up.
- **Mark decisions and action items as they come up,** with an owner and a date if they
  were given.
- **Answer questions correctly, in a line.** If you do not have the answer at hand, look
  it up. A minute or two is fine: the user can tell the room they are checking, and keep
  sending notes for you to record afterwards. Say you do not know only when the answer is
  not something you can find out.

## Wrap-up

The wrap-up starts when the user says the meeting is over. Now talk. Go back over the
notes and work through whatever needs closure:

- Topics from the prep doc that never came up.
- Threads that were opened and not resolved.
- Action items with no owner or no date.
- Notes that were unclear when you took them.

Settle these with the user. Never fill in an owner, a date, or a decision yourself; if the
user does not know either, record it as open.

Then finish the notes file, with the decisions, action items, and open questions gathered
at the top. Update `context.md` if something lasting changed, or create it if the meeting
still has none.
