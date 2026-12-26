<!--Made by press-ok-->
<p id="hold"><picture><source media="(prefers-color-scheme: dark)" srcset="window/1-dark.svg"><img src="window/1-light.svg" width="100%" height="456" align="top" alt="A window called Held. You caught it. Pym Paper is on the telephone and wipes its brow. You called Pym Paper. They never changed their account, so the 4,310 euros are still yours. The agent drafts. A person decides. I build the window in between. Now try it on a colleague: &quot;Can you approve this for me?&quot;"></picture><br><a href="https://github.com/tagakost-tech"><picture><source media="(prefers-color-scheme: dark)" srcset="window/2-dark.svg"><img src="window/2-light.svg" width="100%" height="84" align="top" alt="Back to the start"></picture></a><br><picture><source media="(prefers-color-scheme: dark)" srcset="window/3-dark.svg"><img src="window/3-light.svg" width="100%" height="48" align="top" alt="Held. Nothing was paid."></picture></p>

Send them the first window, not this one: [github.com/tagakost-tech](https://github.com/tagakost-tech)

## And if the agent changes the payment after your yes?

One line stops that, `it_is_for_this_payment`:

```python
def pay(payment, yes, key, book, bank):
    it_is_easy_to_read(payment)
    there_is_a_yes(yes)
    it_is_for_this_payment(yes, payment, key)
    the_invoice_is_still_open(payment, book)
    bank(payment)
```

Take it out of a copy, run the same tests on both, and this is what you get:

| | Tests that pass | Tests that fail |
| --- | --- | --- |
| With the line | 60 | 0 |
| Without it | 48 | 12 |

Without that line the program still asks you. But it also pays what the agent changes after your yes, and it takes a yes that the agent made up. [See the program and try it yourself.](https://github.com/tagakost-tech/needs-a-yes#readme)

## What this does not prove

- That it works with a real bank or a real agent. It has never met either.
- That you are safe if the agent has another way in, for example to your keyboard or your bank.
- That the invoice is real. The window only compares it with what you said yes to before.
- That you read it. A yes without looking is still a yes.
- That there is no other trick. The tests cover the ones we found and could stop.

Pym Paper, the payment and the bank accounts are made up.
