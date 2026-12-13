---
title: Set up appointment reminders
summary: Onboarding checklist for a clinic starting phone reminders, from turning off Cliniko's own reminders to the shadow week and the first real calls.
tags:
  - reminders
  - bookings
  - integrations
  - agents
keywords:
  - checklist
  - onboarding
  - cliniko reminders
  - shadow week
  - neutral name
  - uk number
  - go live
---

# Set up appointment reminders

Work through this list in order. Allow about three weeks from start to the first real
patient calls, most of it waiting in the shadow week.

You need:

- [Cliniko bookings](../bookings/setup.md) already working for the client;
- a super-admin to switch **Reminders** on for your operator;
- an **operator admin** login on callcat.ai;
- someone who can change **Cliniko's reminder settings**.

## 1. Tell your patients {#tell-patients}

Add the [privacy notice wording](privacy-notice.md) to your privacy notice, website and
booking confirmations. The panel will ask you to tick a box saying this is done.

## 2. Turn off Cliniko's own reminders {#turn-off-cliniko}

Patients should get one reminder, not two. By default a CallCat call **replaces**
Cliniko's reminder.

1. In Cliniko, open the reminder settings for each appointment type you want the agent to
   call about.
2. Turn off the email and text reminders for **those** appointment types.
3. Leave Cliniko's reminders on for appointment types you do not want called.

Check the panel afterwards. It shows how many upcoming appointments Cliniko is still set
to remind.

## 3. Choose the phone number {#uk-number}

In the UK the reminder agent needs a **geographic number or an 03 number**. The panel
refuses 07, 08 and 09 numbers. Patients are told to call this number to stop the calls,
so it has to cost the same as a normal call.

## 4. Decide the spoken name {#neutral-name}

The agent opens every call with "an automated call from" followed by a name. Whoever
picks up hears it before anything else, even if it is not the patient.

- For most clinics, use the **clinic name**.
- For clinics where the name alone says something private, such as **sexual health,
  mental health or fertility**, use a **neutral trading name** that does not describe what
  you do.

With a neutral name, make a **separate reminder agent and number** for reminders. It
greets people with the neutral name until they are checked, so a patient who calls back
does not reveal anything either.

## 5. Choose who is not called {#exclusions}

- Set the youngest age to call (16 by default). Children's appointments are skipped.
- List any appointment types or practitioners that should never get a call.
- Group appointments are never called.

## 6. Set the rules {#settings}

Open the client's **Bookings** tab and set:

- the reminder agent;
- calling hours and quiet days;
- how patients are checked (date of birth is the default);
- what the agent may offer: confirm and cancel;
- the voicemail message;
- the daily call cap.

Leave the other switches at their defaults. Each has a **?** button with an explanation;
the full list is on the [reminders page](index.md).

## 7. The shadow week {#shadow-week}

New clients start in shadow mode: no calls are placed.

1. Leave shadow mode on for about a week.
2. Each day, look at the reminders the panel would have made. Check the appointments,
   the times and that no excluded appointment types appear.
3. Fix anything that looks wrong and check again.

## 8. Calls to your staff {#staff-calls}

Ask CallCat to limit calls to a short list of staff phones. Create test appointments for
staff, take the calls, try confirming, cancelling, wrong person and "don't call me
again", and check the daily email.

## 9. Real patients {#go-live}

When the staff calls went well, turn shadow mode off and start with real patients. For
the first few days read the daily email each morning and listen for any patient
complaints.

If you need to stop at any point, switch the client's reminders off. Calls stop at once,
including calls waiting to be placed.
