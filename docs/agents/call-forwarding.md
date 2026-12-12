---
title: Call forwarding & transfers
summary: Set the conditions under which an agent hands a call to a human, and understand exactly how the transfer behaves.
tags:
  - agents
  - forwarding
  - conversation-design
  - scenario
  - calls
keywords:
  - call forwarding
  - transfer
  - hand off to human
  - forwarding rules
  - forward trigger
  - escalation
  - if nobody answers
  - urgent alert
  - no answer
help_key: agents.call_forwarding
help_keys:
  - agents.escalation
---

# Call forwarding & transfers

**Call forwarding** lets an agent hand a live call to a person when your conditions
are met. How you configure it depends on the agent's
[conversation design](conversation-design.md):

- In **Questions & forwarding**, you use a flat list of **forwarding rules**.
- In **Questions & conditions**, forwarding is a **forward action on a trigger**.

Both end up doing the same thing at call time.

## Forwarding rules (simple mode)

Enable **Call forwarding** on the agent, then add one or more rules. Each rule is:

> **If** *&lt;condition in plain language&gt;*, transfer to *&lt;phone number&gt;*.

For example: *If the caller has an urgent maintenance issue, transfer to
+44 7700 900123.*

- The number must be in international format (with a country code), e.g.
  `+1 555 123 4567`.
- You can add several rules; the agent transfers on the first one whose condition is
  met in full.

### Switches for forwarding {#forwarding-switches}

- **Enable call forwarding** is the master switch. While it is **off**, the agent
  never transfers, whatever rules you have written. The rules stay saved.
- Each rule also has its own switch. A rule that is **off** is skipped, so you can
  pause one number without deleting the rule.
- Turn forwarding on only when the numbers are real people who will pick up. A
  transfer ends the agent's part of the call.

## Forward triggers (Questions & conditions)

In [scenario mode](conversation-design.md#questions-conditions-scenario), add a
trigger, give it a **condition**, and enable the **Forward** action with a number.
You can combine **say** and **ask** on the same trigger — the agent will say your
line and collect any extra questions, then connect the caller.

!!! info "Forwarding ends the agent's part of the call"
    When a trigger forwards, the agent does **not** go back to finish standard intake
    afterwards. The moment a forward condition applies, the agent connects the caller
    — it won't keep asking the remaining questions first.

## If nobody answers (escalation) {#escalation}

By default a transfer is a one-way hand-off: if the number is busy or nobody picks
up, the caller cannot be brought back to the agent. The **If nobody answers** card
(under the forwarding rules) changes that. It appears only while **Enable call forwarding**
is on, and it covers the transfer to a forwarding-rule number. A **Forward** action on a
conditional-instructions trigger does not use it. It is **off by default**, and
while it is off transfers behave exactly as described above.

With it **on**, the agent stays on the line with the caller while the number rings,
and you choose what happens if nobody accepts. The steps run in this order:

1. **Other numbers.** The forwarding number rings first, then up to two extra
   numbers you list, one after another. A person must **press 1** to accept (so
   voicemail and call diverts do not count as an answer). The agent tells the caller
   it is trying another number between attempts.
2. **Urgent email and text.** If no number accepts, an email to up to 5 addresses and a
   text to up to 3 numbers go out straight away. They carry only what was captured:
   the caller's number from the network, plus any name or reason the caller gave, each
   tagged **(unverified)** unless the caller confirmed it. The normal call summary
   email still follows when the call ends.
3. **Alert call** {#alert-call}. Optionally the system phones one number and reads a
   short spoken summary; press 1 to acknowledge.
4. **The agent takes a message.** Always the last step and never switched off. The
   caller is told the person could not be reached, that the team has been alerted, and
   is asked for their details.

If the caller hangs up while numbers are ringing, the email, text and alert call still
go out (with the caller's number only).

### When to use it

Use it for lines where a missed hand-off costs you, such as an emergency maintenance
or on-call number. Leave it off for numbers that are always staffed.

### Limits

- Extra numbers, text numbers and the alert-call number must be **mobile or landline
  numbers in the UK or Israel**. Premium-rate, special-rate and foreign numbers are
  refused when you save.
- A per-operator daily limit applies to the chain's extra calls, texts and alert calls;
  once it is reached the chain skips straight to the next step and the call detail shows
  it as held back.
- At most 5 urgent alerts (email, text and alert call together) per agent per hour;
  further ones in that hour are held back and shown as such on the call.
- Phone calls only. Web and embed calls keep the one-way transfer.
- Agents built as a decision tree, and CallCat Direct agents, are not affected.

### What it costs

Each step is measured and added to the call's cost, which super-admins see in the
call's cost breakdown:

| Step | Charged as |
| --- | --- |
| Extra number ringing and talking | Outbound phone minutes, every started minute |
| Urgent text | Per text segment sent |
| Urgent email | Per email sent |
| Alert call | Outbound phone minutes, every started minute |

The rates are set by CallCat (super-admin setting) and depend on the destination
country. The agent taking a message costs nothing extra.

### Who sees it

Operators and client users who can edit the agent see and change the card. The call
detail page shows a timeline of what the chain did on that call (masked numbers,
outcome, time). Super-admins also see the cost of each step.

## How a transfer behaves

When the agent decides to transfer:

1. It says one short, natural line first — *"Sure, let me connect you now, one
   moment please."* — so the caller always hears the hand-off.
2. It connects the caller in the **same turn** (it never promises a transfer and then
   forgets to do it, and it never announces the transfer twice).
3. A transfer is **not** treated as the end of the call — the agent doesn't say
   goodbye or sign off; it just connects.

### Caller asks for a human, but no condition matches

If a caller simply asks to speak to someone without meeting a specific forwarding
condition, the agent does **not** transfer. Instead it explains that it's the AI
assistant handling the line, assures the caller their details will reach the right
person, and continues collecting information.

!!! tip "Make conditions explicit"
    Transfers only happen on conditions you define. If you want "asks for a manager"
    to forward, add that as an explicit condition.

## Channel differences

- **Phone (PSTN) calls** are transferred by dialing the configured number.
- **Web and test calls** signal the browser to hand off — no outbound phone call is
  placed from the server.

## Verifying it works

Place a [test call](index.md#creating-an-agent) and trigger your condition out loud.
You should hear the agent's connecting line, after which the transfer is signalled.
Test calls won't dial a real phone, so this confirms the *decision*, not the dialing.

