# DIALMK release notes

> Magic Keys: locks that depend on who, where and when, for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI). Magic Keys 1.00 is Copyright
> 1995-1997 by Micro Magic.

Newest first.

## v2.0.1 (2026-12-25) Magic Keys for The Major BBS v10

> The first version for v10. Same tags and same locks as 1.00, new code

New

- Runs on The Major BBS v10. It loads by itself: no menu page to add.
- No activation code, no demo and no trial period.
- `/MK` lists every key, its tag and what it sees about you.
- `/MKTEST lock [User-ID]` tries a lock on anybody who is online and shows
  every step, so you see why it opens or stays shut.
- `/MKDBG` writes every check to `DIALMK\DIALMK.LOG`, without a special
  diagnostics DLL. It stops by itself at 1 MB.
- A lock with a mistake in it is reported in the audit trail, once per start.
- Connection speed key: `_B9600` is 9600 or faster.
- Setup keeps the tags and prime times of an existing DIALMK.MSG.

Fixed since the 1999 build

- That build let nearly everybody through nearly every lock, because its demo
  switch had stayed on. Every check is now a real one, on every channel.
- A user with no usable birthday passed every age lock. Now they pass none.
  The same goes for a birthday in a wrong century (an age over 99).
- A key could look at the wrong user when the BBS asked about somebody other
  than the user whose turn it was.
- Channel groups 10 to 16 are A to G, as the manual always said.
- A long or mistyped lock could overwrite memory.
- Anybody could use `/MKDBG`. The commands now need the SYSOP key.

Different from 1.00: check these if you used it before

- Page keys stay shut for users who are not on a menu page, such as users of
  the Worldgroup client. Set NOPAGE to YES for the old behavior.
- Prime time blocks 2 to 5 start out empty and shut. In 1.00 they were open
  all week until you set them.
- The time key's tag is `_TOD`. The old manual said `_T`, which never worked.
- A NOT lock stays shut when the thing it asks about can't be known or is
  mistyped.
