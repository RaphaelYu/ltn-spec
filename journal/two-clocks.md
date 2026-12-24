# Two requests, one reply

By Ruifei Yu

At the library desk, two requests are marked finished. A single confirmation leaves at second five. Which request still needs a confirmation?

Here is the promise in the Library requests example from Tramelume Draft 31.

“When a request ends in acceptance, its librarian must send a confirmation for that request within five seconds.”

Call the requests A and B. The same librarian handles both. A is accepted at second zero, B at second one. On a scrap of paper, write 5 beside A and 6 beside B. Each acceptance starts its own clock.

Now read the outgoing message. It names A. The librarian sent it exactly five seconds after A was accepted, which counts as on time. B has a second left. Counting outgoing messages alone would have lost the most useful piece of information on the slip.

At second six, the librarian can still send B’s confirmation on time. Now look at the complete log of outgoing messages through second seven. It shows no confirmation for B. The deadline has passed. Both requests still say “finished.”

Rewind to second five. Keep the send time the same. Change only the request named in the confirmation from A to B. At second six, the librarian has sent B’s confirmation on time and A’s is already overdue.

The next time a dashboard says “finished,” ask what finished. A request can reach its last state while the librarian still owes a confirmation.

[Read the library example →](https://encrelume.org/examples/library.ltn) · [Explore timed duties](https://encrelume.org/spec#G57)

---

[Entry 03 on Encrelume](https://encrelume.org/post-two-clocks) · [Journal index](README.md)
