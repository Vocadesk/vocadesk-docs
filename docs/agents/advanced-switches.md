---
title: Advanced agent switches (super-admin)
summary: Per-agent super-admin switches that change how the agent collects and speaks back spelled details and the next question.
tags:
  - agents
  - configuration
  - dictation
  - admin
keywords:
  - dictation mode
  - spelling
  - email spelling
  - runtime asks next question
  - postcode lookup
  - find address by postcode
  - super admin
  - advanced
help_key: agents.advanced_switches
help_keys:
  - agents.derive_email_spelling
  - agents.tuned_spelling
  - agents.dictation_mode
  - agents.runtime_next_question
  - agents.postcode_lookup
---

# Advanced agent switches (super-admin)

These switches sit in the **Advanced (super admin)** card of the agent page. Only a
`super_admin` can see or change them. They are per agent, so you can try one on a
single agent. The first three are **on** by default; the others are **off**.

## Reuse confirmed spellings in the email {#derive-email-spelling}

When the caller's email contains their name or company and they did not spell that
part, the agent uses the spelling they already confirmed instead of what it heard. A
spelling the caller spells out for the email always wins. This never invents anything:
it only reuses a spelling the caller confirmed on the same call.

Turn it **off** to make the agent use only what it heard for the email.

## Tuned spelling-accuracy rules {#tuned-spelling}

Adds stricter rules so the agent does not blend a spelled name with the version it
heard first. Example: it hears "Visaka", the caller spells V-I-S-O-C-K-A, and the agent
must store "Visocka", not a mix. It also switches on a small extra check of spelled
values by a fast AI model, so each captured spelling costs one small extra model call.

Turn it **off** to go back to the plain rules for this agent.

## Dictation mode {#dictation-mode}

When a caller spells an email, name, company, address or postcode, the system itself
collects the letters across turns, reads the result back, and takes the yes or no. The
AI model no longer decides when a spelling is finished or asks the caller to spell it
again.

Turn it **off** to hand that job back to the model.

## Runtime asks the next question {#runtime-next-question}

After the agent records a caller's answer, the runtime itself says a short **"Thanks."**
and then the agent's next configured question, instead of making a second AI call to
write it.

- **Cheaper and faster:** one AI call less per answered question, roughly one to two
  seconds sooner.
- **Fixed wording:** the acknowledgement is always the same short phrase.
- **Safe fallback:** anything unusual (the caller asks something, changes an earlier
  answer, interrupts) still goes to the AI as before.
- **Off by default.** Super-admin only. Turn it on for one agent, make a test call,
  and compare how it sounds before using it more widely.

## Find the address from the postcode {#postcode-lookup}

For a UK English agent that has an address question. Instead of taking the whole address
by voice (the hardest thing to spell down a phone line), the agent asks for the
**postcode** (spelled and read back and confirmed exactly as before) and then the **house
number or name**. It looks the address up and reads it back, for example *"Is that 5
Brockley Road, London, SE4 2AB?"*.

- **Only a yes keeps it.** The address is recorded only when the caller says a plain yes
  to what they heard. A no, a "maybe", no match, two possible matches (for example a house
  and a basement flat with the same number), a slow lookup (over 1.5 seconds) or any
  error goes straight back to the usual address question. Nothing is ever guessed or
  picked for the caller.
- **The postcode is kept as well.** The summary and the summary email show the postcode
  the caller confirmed and the address found from it. If the agent has no postcode
  question, one is added automatically just before the address question while the switch
  is on.
- **English (UK) agents only.** It does nothing on a Hebrew agent, or on an agent with no
  address question.
- **Cost:** each real lookup costs one Ideal Postcodes lookup, about 4.5p (the 200-lookup
  pay-as-you-go pack; larger packs are cheaper). It appears as its own line,
  "Address lookups (postcode)", in the call price the super-admin sees. A postcode that
  does not exist, a failed or timed-out lookup, and the test postcode are not charged.
- **Who sees it:** the switch is super-admin only, **off** by default, and applies to one
  agent at a time.

### Trying it on staging

1. Open the agent, Advanced (super admin), and turn on **Find the address from the
   postcode**. The agent needs an address question.
2. Make a test call. When asked for the postcode, say **I D 1, 1 Q D** (the lookup
   service's own test postcode; the staging system answers it from built-in test data, so
   no key or credit is needed).
3. When asked for the house number or name, say **6** (or **8**). The agent reads back
   *"Is that 6 Barons Court Road, London, ID1 1QD?"*. Say yes: the address and the
   postcode are in the call summary. Say no: the agent asks for the address as usual and
   nothing found is kept.
4. Say **2** or **4** instead: two delivery points share that number, so the agent does
   not guess and asks for the address as usual.
5. Any other postcode on staging has no test data, so the agent asks for the address as
   usual until the real key is installed.

## Related

- Spelled values in a call → [Configuring an agent](configuration.md#intake-questions)
