Send them the first window, not this one: [github.com/{user}]({page:main})

## And if the agent changes the payment after your yes?

One line stops that, `it_is_for_this_payment`:

```python
{needs-a-yes:pay}
```

Take it out of a copy, run the same tests on both, and this is what you get:

| | Tests that pass | Tests that fail |
| --- | --- | --- |
| With the line | {needs-a-yes:with-passed} | {needs-a-yes:with-failed} |
| Without it | {needs-a-yes:without-passed} | {needs-a-yes:without-failed} |

Without that line the program still asks you. But it also pays what the agent changes after your yes, and it takes a yes that the agent made up. [See the program and try it yourself.](https://github.com/{user}/needs-a-yes#readme)

## What this does not prove

- That it works with a real bank or a real agent. It has never met either.
- That you are safe if the agent has another way in, for example to your keyboard or your bank.
- That the invoice is real. The window only compares it with what you said yes to before.
- That you read it. A yes without looking is still a yes.
- That there is no other trick. The tests cover the ones we found and could stop.

Pym Paper, the payment and the bank accounts are made up.
