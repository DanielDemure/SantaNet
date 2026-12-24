# SantaNet

**What could the fifth duck learn from the second without ever meeting the first?**

I live in Sweden, have a white beard and apparently need elves. I already have five software agents called Emmet, Bob, Mario, Felix and Manny. Then I discovered [Microduck](https://pollen-robotics.com/microduck/) and started wondering what would happen if I gave them each a body.

We got as far as our first imaginary engineering meeting. Emmet had 7% battery left.

[Read the research protocol](research/protocol.md) · [Open the full-size comic](art/comic.jpg) · [Join the conversation](https://github.com/DanielDemure/SantaNet/issues)

## SantaNet Chronicles · 01 — Low Battery, High Drama

[![Six-panel comic. Emmet argues with Felix, ignores GAIA’s battery warning and powers down mid-sentence. After recharging he returns to a deadpan reply from Felix.](art/comic.jpg)](art/comic.jpg)

[Read the comic transcript](art/transcript.md)

## The experiment behind the joke

Imagine a parcel marked with a star. Emmet knows it belongs in the bay marked with a triangle. Bob sees him walk there. Now move the triangle to the other side of the room and let Emmet leave.

**Does Bob walk to the triangle or to the place where Emmet stood?**

If Bob gets it right, can he pass the rule on to Manny? And if we gradually replace every member of the team with a fresh agent, how long does the rule survive?

![Concept art of five cream Microducks dressed as workshop elves. From left to right, Emmet, Bob, Mario, Felix and Manny.](art/team.jpg)

| Duck | First role |
| --- | --- |
| Emmet | Demonstrates the rule. |
| Bob | Observes, makes a solo choice and then teaches Manny. |
| Mario | Watches from another angle and takes an independent test. |
| Felix | Has no social information, which helps us catch accidental clues. |
| Manny | Learns from Bob without ever seeing Emmet. |

The roles rotate. During training we switch two information sources on and off independently, giving four conditions. A learner can watch a peer, read a shared record, use both or use neither. During the solo test, all outside help disappears.

The [draft protocol](research/protocol.md) explains how we would score physical choices, separate memory from motor errors and test whether a new group inherits anything from the old one.

## Where things stand

**Proposal stage.** The comic is fiction and the pictures are AI-generated illustrations. There are no experimental results yet. This is an independent project. Pollen Robotics and Hugging Face have not endorsed or sponsored it.

The first milestone is a small simulation with a replay showing exactly what each observer could see. The goal is to share the experiment, event logs and negative findings as well as successes.

I’m looking for feedback on the controls and a way to run the physical pilot with **five standard Microducks**. A six-month hardware loan would work. If you have an idea, [open an issue](https://github.com/DanielDemure/SantaNet/issues/new).

**Daniel Demure** · Sweden
