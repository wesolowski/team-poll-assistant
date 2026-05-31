# Football Training Poll Assistant

## Overview

The Football Training Poll Assistant automates weekly training attendance polls for a football team using WhatsApp.

The system provides a trainer approval workflow before publishing a poll to the team group.

---

# Business Goal

Reduce manual work for coaches by automatically preparing and publishing weekly training attendance polls.

The system must:

* Notify coaches before publishing a poll.
* Allow coaches to approve or cancel the poll.
* Automatically publish the poll if no coach responds.
* Create a real WhatsApp poll instead of a normal text message.

---

# Weekly Workflow

## Monday 09:00

The system sends a message to the coaches group.

Example:

```text
⚽ Wednesday Training Poll

The poll is scheduled to be published automatically at 15:00.

Reply with:

YES  -> Publish immediately
NO   -> Cancel this week's poll
```

---

## Coach Approval

### YES

If any coach replies with:

```text
YES
```

The system shall:

* Publish the poll immediately.
* Cancel the scheduled publication at 15:00.
* Mark the poll as published.

---

### NO

If any coach replies with:

```text
NO
```

The system shall:

* Cancel the poll.
* Prevent publication.
* Mark the poll as cancelled.

---

### No Response

If no coach responds before 15:00:

The system shall:

* Automatically publish the poll.
* Mark the poll as published.

---

# WhatsApp Poll

The system must create a native WhatsApp poll.

A normal text message is not sufficient.

## Poll Title

```text
Training Wednesday (<DATE>)
Meeting Point: 19:30
```

Example:

```text
Training Wednesday (2026-06-03)
Meeting Point: 19:30
```

---

## Poll Options

```text
Yes
No
```

---

## Poll Configuration

```text
Allow Multiple Answers: false
```

Each player must only be able to select one answer.

---

# User Roles

## Coaches

Permissions:

* Approve poll publication
* Cancel poll publication

---

## Players

Permissions:

* Vote in polls
* View poll results

---

# System Architecture

```text
Scheduler
    │
    ▼
Coach Approval Service
    │
    ├── YES
    │      ▼
    │  Publish Poll
    │
    ├── NO
    │      ▼
    │  Cancel Poll
    │
    └── Timeout (15:00)
           ▼
      Publish Poll
```

---

# Components

## Scheduler

Responsibilities:

* Schedule coach notification
* Schedule automatic publication
* Handle recurring weekly jobs

---

## Approval Service

Responsibilities:

* Monitor coach responses
* Detect YES responses
* Detect NO responses
* Manage poll state

---

## Poll Service

Responsibilities:

* Calculate training date
* Generate poll title
* Create WhatsApp poll
* Publish poll

---

## State Service

Responsibilities:

* Prevent duplicate polls
* Persist workflow state
* Recover after restart

---

# Configuration

Environment variables:

```env
COACH_GROUP_ID=
TEAM_GROUP_ID=

POLL_DAY=MONDAY

COACH_NOTIFICATION_HOUR=09
AUTO_PUBLISH_HOUR=15

TRAINING_DAY=WEDNESDAY
TRAINING_TIME=19:30

TIMEZONE=Europe/Berlin
```

---

# Persistence

File:

```text
data/state.json
```

Example:

```json
{
  "week": "2026-W23",
  "status": "pending",
  "publishedAt": null,
  "cancelledAt": null
}
```

---

## Available States

```text
pending
approved
cancelled
published
```

---

# Logging

All important events must be logged.

Examples:

```text
[INFO] Weekly workflow started
[INFO] Coach approval requested
[INFO] Coach approved poll
[INFO] Poll published
[INFO] Poll cancelled
[ERROR] Failed to publish poll
```

---

# Technical Requirements

* Linux server support
* Docker support
* Environment-based configuration
* Automatic restart on failure
* Persistent state storage
* Timezone support
* Structured logging

---

# Non-Functional Requirements

* No duplicate poll publication
* Safe recovery after restart
* Poll publication must be idempotent
* Minimal manual interaction
* Support for future extensions

---

# Acceptance Criteria

* Coaches receive a notification every Monday at 09:00.
* Coaches can approve publication using YES.
* Coaches can cancel publication using NO.
* If nobody responds, the poll is automatically published at 15:00.
* A native WhatsApp poll is created.
* The poll contains exactly two options:

  * Yes
  * No
* Multiple answers are disabled.
* Only one poll can be published per week.
* Restarting the service must not create duplicate polls.
* All workflow actions are logged.

---

# Future Enhancements

* Multiple teams support
* Training reminders
* Match attendance polls
* Attendance statistics
* Monthly attendance reports
* Automatic reminders for non-voters
* Telegram integration
* Web dashboard
* Export to Excel
* Coach analytics

```
```
