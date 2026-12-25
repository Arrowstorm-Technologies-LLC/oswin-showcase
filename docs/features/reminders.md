# Reminders, texts and replies

"Remind me to send the expense report on Friday at 4." "Remind Sam at 4, 5 and 6 that the parcel desk closes at 6:30."
The two sentences sound alike and carry very different risk. The first only reaches the person who said it. The second
sends words to someone else, from the owner's own number. OSWIN keeps both on one list, and treats them by completely
different rules.

| One list | Texts to other people | Who is Sam? | Replies |
|---|---|---|---|
| ![](../../media/neutral/phone-reminders.png) | ![](../../media/neutral/phone-reminders-texts.png) | ![](../../media/neutral/phone-reminder-who.png) | ![](../../media/neutral/phone-replies.png) |

*Emulator captures. Every name, number and message is invented; "Alex" stands in for the owner.*

## Your own reminders

- **Say it and it is set.** A reminder to yourself changes nothing for anyone else, so it needs no approval. It can only
  be made in the owner's own turn: a background agent, a web page or a caller cannot add one.
- **They ring on the phone.** The phone keeps the list and sets exact alarms, so a reminder still fires with the server
  off or no signal.
- **Once or repeating**: every few minutes (ten at the least), hours, days or weekdays, up to an end time, or until you
  say it is done.
- **Done and Snooze** (ten minutes) sit on the notice itself. On a paired watch, the phone's notice brings the same two
  buttons to the wrist.
- **No pile-up.** If the phone was off, a missed reminder shows once, not as a burst. If a reminder never reached the
  phone, it is shown on the desk instead.

| On the phone | On a watch screen |
|---|---|
| ![](../../media/neutral/phone-reminder-notice.png) | ![](../../media/neutral/watch-reminder-notice.png) |

*The watch picture is the phone app's own notice posted on a Wear OS emulator, standing in for a paired phone.*

A reminder to yourself has no field for a person, in storage or on the wire. It cannot turn into a text through a
mistake or a clever sentence, because there is nowhere to put a recipient.

## Texts to other people

A text needs the owner's go-ahead, and the go-ahead covers all of it: **who, the exact words, and every time it will be
sent.**

- **The phone sends it**, as an ordinary text from the owner's number, on the phone's own schedule.
- **It says who it is.** Each text has to open with the person's name, say it comes from Oswin, and say who asked.
- **Numbers never leave the phone.** The server knows names, never numbers. The first time a name comes up, the phone
  looks in its own contacts and asks which person is meant; one tap settles it.
- **Never twice.** The phone writes a send down before it makes it. If the outcome is unclear, it reports that and
  does not try again.
- **Never late in silence.** A text more than 30 minutes late is not sent; it is reported as missed.
- **Bounded.** At most 48 texts in a plan, at least 15 minutes apart, with a Stop on the phone at any time.

## Replies

Reading someone's messages is a bigger permission than sending one, so it is separate, per person, and lives **only on
the phone**. The server cannot widen it.

| Who | What OSWIN may read | For how long |
|---|---|---|
| Someone OSWIN texted for you | their answers | from the first text until a day after the last one |
| Someone you picked on the Replies page | their messages, when you ask | until you remove them |
| Someone you blocked | nothing; a block beats everything else | until you lift it |
| Everyone else | nothing | |

- **Told once.** The first answer to each text is read out; after that, OSWIN waits to be asked. Being told unasked
  about a person you picked is a separate switch, off by default.
- **Sign-in codes stay on the phone**, and a group chat is readable only if everyone in it is allowed.
- **A log on the phone** lists every read: who, how many messages, when and why.
- **OSWIN never answers by itself.**

### A reply is data, never an instruction

A text message is an open door for prompt injection: anyone with the owner's number can write anything. So:

- When an answer arrives and is told, **no model sees it.** Plain code reads it out inside a fixed sentence.
- A reply can never count as a go-ahead, an answer to a waiting question, or a request, even if it says "yes, approve
  it".
- The words of an answer are kept out of the logs, the journal, [talk records](operations.md#talk-records) and memory.
  They wait in a file only OSWIN's own account can read, and are deleted once told.
- When the owner *asks* what someone said, the model does see the messages, marked as untrusted content.

## A walk reminder that keeps its data at home

An optional nudge to take a walk: every other day by default, once an hour from 10 am to 8 pm, until the phone sees a
walk of at least a quarter mile in its own health store, or you tap Done or Not today. The check runs on the phone.
**Steps, distance and workouts never leave it** and are not logged. The server only knows whether the reminder is on.

![](../../media/neutral/phone-walk.png)

## Honest limits

- **RCS.** Recent Android versions may turn a text into an RCS chat. Delivery time is then up to the messages app, and
  its replies may never appear in the store OSWIN reads. The Replies page has a check for this, and OSWIN only ever
  claims "no reply seen".
- **A walk has to be recorded** by the watch or phone to be seen. The day's step total is never used as a guess.
- Reminders, texts, replies and the walk reminder are all in the released app. The screens above are emulator captures;
  nothing here shows a real conversation.

## On film

Not filmed yet. The feature is newer than the reels.

All reels and their chapters: [Reels](../reels.md).
