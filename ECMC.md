# ECMC brackets: how they work, and why "stacking" them is unfair

*Published 2026-12-24 so every player knows the same thing. Automation Throwdown / GRUNTWERKS does not stack
brackets and has no tool for it.*

## What the Elite Card Master Challenge is

The **Elite Card Master Challenge (ECMC)** is a weekly event for players at **arena rank 11 (SFC) and above**. You
score points by playing its battles, and your rewards depend on your **rank inside your bracket**, not on the
whole server.

## How brackets work

What the game itself tells the client (seen in normal game traffic, nothing hidden):

- The event is **sharded**: players are split into **brackets of up to 100**. Your leaderboard only ever shows your
  own bracket.
- Brackets are **pre-populated**: the game fills them with existing players when they are made, not only with the
  people who have already played.
- **The server places you.** There is no "join a bracket" choice in the game: you are put into one when you first
  play an ECMC battle.
- Accounts below arena rank 11 can't enter at all, so a brand-new account can't take part.

What we observed (small, so treat it as a hint, not a rule): in one read of a past week's event, our two test
accounts were in the **same** 100-player bracket, and none of the other players in it had been idle for 14 days
or more. One read can't show how the game chooses brackets.

## What "stacking" means

Older bots reportedly **stacked** ECMC brackets: they entered a large number of extra accounts close together so
those accounts landed in the same bracket as one player, who then faced mostly accounts that wouldn't really
compete, and finished near the top.

It is technically possible because brackets are small and filled by the server as players enter. It is
**unfair**:

- Every real player who lands in a stacked bracket loses places and rewards they would have earned.
- It needs many accounts kept at arena rank 11 or higher, which is its own breach of the game's rules.

## What we do and don't do

- GRUNTWERKS and the Automation Throwdown apps **do not stack brackets** and contain nothing that creates accounts,
  times entries to steer bracket placement, or fills brackets.
- Our only bracket tool reads the brackets of our own two test accounts (size, our ranks, how many members look
  idle) and never places or affects anyone else.
- We're publishing this so the possibility is known to everyone, rather than being a secret edge for whoever
  knows about it.

If you think a bracket you're in has been stacked (many accounts with near-identical names or scores, all entering
together), report it to the game's support with your bracket's details.
