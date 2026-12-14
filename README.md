<p align="center">
  <!-- Plain <img> with an absolute URL: the HACS/Marketplace README renderer
       doesn't support <picture>/<source>, and relative paths only resolve on
       GitHub. -->
  <img alt="Infinite Campus" src="https://raw.githubusercontent.com/sNNNeaker/ha-infinitecampus/main/custom_components/infinitecampus/brand/logo%402x.png" width="420">
</p>

# Infinite Campus for Home Assistant

Custom Home Assistant integration for the Infinite Campus parent portal.

Fork of [sp32087/ha-infinitecampus](https://github.com/sp32087/ha-infinitecampus) (MIT). Credit for the original integration goes to sp32087.

It creates a device for each student and adds sensors for grades, classes, assignments, missing work, failed assignments, and attendance.

## Install

Infinite Campus is in the HACS community catalog, so you can find it by name; no custom repository is needed.

### Via the Marketplace (Home Assistant 2026.11 and newer)

From 2026.11 HACS is built into Home Assistant as the **Marketplace** (Settings → Marketplace).

1. Search for **Infinite Campus** and download it. Catalog entries install from the release asset, so no GitHub connection is needed, and no restart is needed on first install.
2. Settings → Devices & services → Add integration → **Infinite Campus** (see Setup), or use
   [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=infinitecampus)

Updates show up under Settings → Updates; installing an update needs a restart, which the Marketplace offers via a repair.

### Via HACS (Home Assistant 2026.10 and older)

1. In HACS, search for **Infinite Campus** and download it.
2. Restart Home Assistant.

Fallback: if the search doesn't find it yet (the catalog can take a few hours to update), add `https://github.com/sNNNeaker/ha-infinitecampus` as a custom repository of type **Integration** (HACS ⋮ menu → Custom repositories). A custom entry added earlier keeps working and can be removed without uninstalling.

### Manual

Copy `custom_components/infinitecampus` into your Home Assistant `custom_components` folder, then restart Home Assistant.

## Setup

Add the integration from the Home Assistant UI.

You will enter:

- `Portal URL`
- `Username`
- `Password`

Example:

`https://yourdistrict.infinitecampus.org/campus/nav-wrapper/parent/portal/parent/home?appName=yourdistrict`

If the URL includes `appName=...`, the integration will use it. If not, it will ask for the app name.

If the portal rejects the login (for example after a password change), the integration stops polling and asks for the new password (Settings → Repairs / the integration card) instead of retrying.

## Sensors

Each student gets:

- `Overall Grade`
- `Missing Assignments`
- `Attendance`
- `Attendance Today`
- `Failed Assignments`
- `Assignments`
- `Lunch balance` (see below)
- one sensor per class

The login also gets an `Infinite Campus` account device with `Unread messages` and `Announcements` (see below).

Class sensors include:

- teacher
- period
- room
- absences
- tardies
- `term1_grade` to `term4_grade`
- `final_grade`

## Per-day attendance (this fork)

`Attendance` sensor (state unchanged: total absences) gains attributes:

- `days`: list of per-day entries (`date`, `periods`, `courses`, `codes`, `absent_periods`, `tardy_periods`, `status`, `excused`), newest first, max 200
- `absent_days`, `partial_days`, `tardy_days`: number of days per status

`Attendance Today` sensor (enum: `none`, `tardy`, `partial`, `absent`):

- State is today's day status, `none` if nothing was recorded
- Attributes: `periods`, `courses`, `codes`, `excused`

`Attendance` calendar (one per student):

- One all-day event per day with an absence or tardy, e.g. `Partial absence (excused): P1, P2`
- Description lists courses and attendance codes
- Only past and current days appear; attendance is known after the fact

Day status rules:

- `absent`: a whole-day absence is flagged, both half days (AM and PM) are absent, or all of the student's class periods are marked absent
- `partial`: some periods absent; `tardy`: only tardies
- `excused` is `true`, `false` or `mixed` based on the excuse fields of the absent events (tardy events if none)

## Student photo (this fork)

`Photo` image entity (one per student): the student's picture from the parent portal (`personPicture.jsp`), checked once a day, so a new school photo comes in automatically. Stays unknown if the portal has no photo. Like every image entity, it is only served to logged-in users or with the entity's rotating access token (`entity_picture` attribute), so it can be used as a template `picture` elsewhere.

## Photo source

Each student's `Photo` entity can show another image entity's picture instead of the portal photo, for example one you maintain yourself.

Settings → Devices & services → Infinite Campus → Configure: one form with one field per student, labelled with the device name (students whose device is disabled are not listed). Leave a field empty to keep the portal photo, or pick any `image` entity (for example `image.jane_doe_picture`). The `Photo` entity then serves that entity's picture and follows its changes; the portal photo is not fetched for that student. The `photo_source` attribute of the entity shows the choice. Changing the option reloads the integration.

Chains of sources across integrations are followed; a loop (a source that points back to this entity) is ignored with one warning in the log.

## School day (this fork)

`School day` binary sensor (one per student): on when today is an instructional day in the student's school calendar (`/campus/api/campus/instructionalDays`). Teacher-only days (professional development, comp days) count as no school. Unavailable when the portal returns no calendar.

Attributes:

- `reason`: name of today's calendar event, e.g. `Thanksgiving Break` (none on normal days)
- `next_school_day`: next instructional day after today (`YYYY-MM-DD`)
- `upcoming_school_days`: instructional days from today through the next 13 days
- `first_day`, `last_day`: first and last instructional day of the school year

`School Calendar` calendar (one per student): one all-day event for every weekday without instruction between the first and last day of the school year, named after the portal's day event (`Holiday`, `Fall Break`, …) or `No school`.

The school calendar is fetched once a day.

## Lunch balance, messages and announcements (this fork)

These use portal modules that not every district turns on. If the portal does not offer one (or answers 403, 404, 405 or 501, or an HTML page), that sensor is `unavailable`, never `0`, and nothing else is affected. The log says so at info level, and that module is asked again only after 6 hours. A missing module never triggers re-authentication. If a request merely fails (a timeout or a server error), the last good value is kept until the next update.

`Lunch balance` sensor (one per student, monetary, `USD`):

- State is the balance of the student's food service account (`/campus/resources/prism/portal/foodServiceInfo`). One request per update returns every account on the login; accounts are matched to students by the person IDs listed on the account.
- Siblings who share one account show the same balance; the `shared_account` attribute is `true` then. Do not add those sensors up.
- A student with several accounts shows the sum.
- The account number is not exposed.
- There is no `state_class`: a balance goes up and down, and Home Assistant only allows `total` for monetary sensors, which would produce meaningless long-term statistics. State history is still recorded.

The two sensors below belong to the login, not to a student, so they sit once on an `Infinite Campus` device (not on each student's device):

`Unread messages` sensor: the number of inbox messages the portal marks as new (`/campus/api/portal/process-message`, the whole login's inbox).

- Attributes: `total`, `action_required` (messages flagged as needing action), and for the newest message `latest_subject`, `latest_posted`, `latest_type` (for example `Messenger 2.0 General`) and `latest_student`
- `latest_subject` and `latest_student` are not stored by the recorder; only the counts are.
- Only the message index is read. **Message bodies are never requested**: opening a message in the portal can mark it as read, so this integration never does. Open messages in the portal or its app.
- The student a message is filed under is unreliable for family-wide messages, so messages are not split per student.

`Announcements` sensor: the number of portal announcements (`/campus/resources/portal/userNotice`, requested as JSON).

- Attributes: `latest_text` and `latest_date` of the newest one, when the portal's fields are recognised (title, name, subject, message, body, text or description; start date or date). `latest_text` is plain text cut to 255 characters and is not stored by the recorder.

Endpoint discovery: the inbox and announcement endpoints follow [Tjcav/ha-infinitecampus](https://github.com/Tjcav/ha-infinitecampus) (MIT), whose small fetch logic was reimplemented here, and the endpoint descriptions in [chrischall/infinitecampus-mcp](https://github.com/chrischall/infinitecampus-mcp). Neither project is affiliated with this one. Nothing else of the Tjcav fork (history store, documents, services, message reading) is included.

## Notes

- This uses the Infinite Campus `parents` portal.

## Disclaimer

Not affiliated with Infinite Campus.
