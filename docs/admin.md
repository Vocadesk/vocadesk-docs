---
title: Administration & roles
summary: What admins and super-admins can do — roles, operator approval, plan pricing, impersonation, and restricted features.
tags:
  - administration
  - settings
  - team
  - billing
keywords:
  - roles
  - admin
  - super admin
  - permissions
  - operator approval
  - plan pricing
  - impersonation
  - restricted features
help_key: admin.overview
help_keys:
  - admin.hebrew_enabled
  - admin.order_taking_enabled
  - admin.decision_tree_enabled
  - admin.bookings_enabled
  - admin.calendar_bookings_enabled
  - admin.direct_calendar_bookings_enabled
  - admin.calendar_booking_limits
  - admin.calendar_change_proof
---

# Administration & roles

callcat.ai has three roles. Most people are `user`s; `admin` and `super_admin` unlock
progressively more.

## Roles

| Role | Can do |
|---|---|
| `user` | Day-to-day work — manage [clients](clients.md), [agents](agents/index.md), and review [calls](calls.md). |
| `admin` | Everything a user can, plus operator-level administration of your workspace. |
| `super_admin` | Platform-wide administration across operators (see below). |

Assign roles when you [invite teammates](settings.md#team-roles).

## Super-admin capabilities

Super-admins administer the platform itself, not just one workspace:

- **Approve new operators.** When a business signs up, a super-admin reviews and
  activates the operator — and sets its billing **currency** at that point (see
  [Billing → Multi-currency](billing.md)).
- **Tune plan pricing.** Super-admins maintain a per-operator **plan catalog** —
  adding, renaming, reordering, and retuning the plans (base fee, included minutes,
  per-minute, overage, and forwarding rates) an operator's clients can be put on. This
  is the editable layer on top of the default plan templates.
- **Impersonate an operator.** To support or troubleshoot, a super-admin can view a
  specific operator's workspace as if inside it, scoped to that operator's data.
- **Free-week packages.** From the operator row's menu, set how many
  [free weeks](billing.md#free-weeks) an operator may give its clients (default 5) and
  the cap per week (platform default 10 in the operator's currency), see the weeks
  already given, and void one early.

!!! note "Currency is set at approval"
    An operator's billing currency is chosen when it's approved, before any billing
    exists. Everything defaults to GBP. See [Billing](billing.md).

## Operator feature switches {#operator-switches}

Four features are off for every new operator. A super-admin turns each one on per
operator, in the **Super Admin dashboard** (one switch per operator in the table).
Regular users and admins cannot change them. Turning a switch off later hides the
feature again but does not delete anything already built.

### Hebrew {#hebrew-enabled}

Lets the operator pick **Hebrew agent personas** and use the dashboard in Hebrew.
Hebrew agents that already exist keep working whether the switch is on or off. The
same switch is on the operator's own Settings page, visible to super-admins only.

### Order taking {#order-taking-enabled}

Shows the **Catalog / product info** and **Order taking** cards in the agent page for
that operator. See [Catalog & order taking](agents/catalog-and-orders.md). Without
this switch an operator cannot add a menu or let an agent take orders.

### Decision tree {#decision-tree-enabled}

Adds the **Decision tree** mode to the
[conversation design](agents/conversation-design.md#decision-tree-advanced) switcher
for every agent of that operator. Use it for fully scripted calls.

### Bookings {#bookings-enabled}

Shows the **Bookings** tab on every [client](clients.md) of that operator, where an admin
connects Cliniko and lets agents move and cancel appointments by phone. See
[Appointment bookings](bookings/index.md). While the switch is off, operator admins don't see
the tab at all (super-admins still do, with a banner, but can't connect or save
settings). The switch is checked on every booking request, so turning it off stops
bookings for that operator's agents straight away, even mid-call. Nothing is deleted:
turn it back on and the connection and settings are as they were.

### Calendar bookings {#calendar-bookings-enabled}

Lets agents of one client book into the client's Google Calendar. Super-admins only. Turn it on
in the clients table. The client's **Bookings** tab then lets an admin send the client a
connect link. See [Google Calendar bookings](bookings/google-calendar.md). Turning it off
stops new bookings straight away, even mid-call. The connection and settings are kept.

### Calendar bookings for Direct businesses {#direct-calendar-bookings-enabled}

The same switch for each CallCat Direct business, in the Direct businesses list. Direct
owners connect their calendar themselves in the Direct app.

### Booking limits {#calendar-booking-limits}

Caps on how many bookings agents of a client can make. Open **Limits** next to the switch.
Whole numbers only:

| Limit | Allowed | Default |
|---|---|---|
| New bookings per call | 1 to 5 | 1 |
| New bookings per number per day | 1 to 20 | 3 |
| New bookings per day for the whole business | 1 to 200 | 20 |
| New bookings per day from withheld numbers | 0 to 50 | 10 |

The last one needs a connected calendar, and its default applies once the calendar is connected. Only values you change are saved.

### Change from another number {#calendar-change-proof}

Decides whether a caller can change or cancel a calendar booking from a phone number other than the one the booking was made with. Super-admins only. It shows in the clients table and the Direct businesses list once calendar bookings are on, and is **Off** by default.

- **Off**: the caller can only change a booking from the number it was booked with.
- **Number + name**: the caller gives the number the booking was made from and the name on the booking, and the agent reads both back for confirmation. If they match, the change goes ahead and the confirmation text is sent to the booked number, not to the number the caller is on.

If either detail doesn't match, the agent gives the same answer whichever one was wrong.

## Restricted features

A few capabilities are limited to super-admins:

- The **Decision tree** [conversation design](agents/conversation-design.md#decision-tree-advanced)
  mode.
- Certain restricted **personas / voices** (for example native Hebrew voices) in the
  [voice picker](agents/voices.md).

Regular users won't see these options; that's expected.

## Related

- Invite your team and set roles → [Settings](settings.md#team-roles)
- Pricing your clients are billed on → [Billing](billing.md)
