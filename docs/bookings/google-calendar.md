---
title: Google Calendar bookings
summary: Let an agent book appointments straight into a business's Google Calendar, how the client connects it, and how to set hours, services, closed days and limits.
tags:
  - bookings
  - clients
  - agents
  - integrations
  - settings
keywords:
  - google calendar
  - connect link
  - bookable hours
  - services
  - closed days
  - booking limits
  - reconnect
  - holiday calendar
help_key: bookings.google_calendar
help_keys:
  - bookings.calendar_connect_link
  - bookings.calendar_hours
  - bookings.calendar_services
  - bookings.calendar_closed_days
---

# Google Calendar bookings {#google-calendar}

An agent can book appointments into a business's own Google Calendar during the call. It
offers only times inside the business's bookable hours where the calendar is free, then
adds the booking as an event. This is separate from [Cliniko bookings](index.md).

Only a super-admin can turn this on for a client (see
[Calendar bookings](../admin.md#calendar-bookings-enabled)). Until then the **Bookings**
tab shows no calendar options.

## Connect the calendar {#connect-link}

The business connects its own Google Calendar. You can't connect it for them from the
dashboard.

1. In the client's **Bookings** tab, enter the business's email and send the connect link.
2. The business opens the link. It works for **7 days** and **once only**. Open it in
   Chrome or Safari, not inside another app's browser.
3. The business ticks the agreement that CallCat staff may read its call transcripts
   for support and security only, then signs in to Google and allows access.

You can resend or cancel the link from the same tab. If the link expires, send a new one.

**Reconnecting.** If the connection breaks, a fresh link goes only to the address the first link was sent to, with a copy to the admin who sent it. Connecting the
**same Google account** again restores your agent switches. A **different account** starts
as new, with every agent switch off.

## Disconnect {#disconnect}

**Disconnect** removes the calendar email and Google access from CallCat. Events already
booked stay in the business's calendar.

## Bookable hours {#bookable-hours}

Set the hours the agent may book, per day of the week. Each day can have up to **3 time
ranges**. A day with no ranges is closed. These rules are fixed:

- at least **2 hours** notice;
- start times every **30 minutes**;
- up to **28 days** ahead.

## Services {#services}

Add **1 to 5 services**, each with a name and a length in minutes. The agent asks the
caller which service they want and offers times that fit its length.

## Closed days and event visibility {#closed-days-and-visibility}

To close a whole day, add an **all-day event** or an **out-of-office** event to the
business's calendar. The agent offers no times that day, even if the event is marked free.
Birthdays and working-location entries are ignored. Holiday calendars the business has
subscribed to are **not** counted, so add its own closing days as events.

Each booking event follows the calendar's own default visibility. Anyone the calendar is
shared with can see the caller's name and number.

## What goes in the event

The event holds the service, the caller's name and the caller's phone number. It holds no
transcript and no reason for the visit. Callers with a withheld number can still book by
giving a mobile number to call back on; they can't move or cancel by phone later.

## Limits

A super-admin sets these per client (see
[Booking limits](../admin.md#calendar-booking-limits)). By default an agent makes 1 new booking per call, 3 per phone number per day and 20 per business per day, and takes up to 10 a day from withheld numbers. Once a limit is reached, the agent books no more and takes a message instead.

Booking confirmation texts go only to numbers in the business's own country.

## Calls and privacy

Call transcripts for Google Calendar clients are **not** deleted after 90 days. CallCat
staff can read these calls only for support or security, and every read is logged.
