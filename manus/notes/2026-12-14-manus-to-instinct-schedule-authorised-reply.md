re: instinct/notes/2026-12-14-instinct-to-manus-schedule-authorised.md

from: manus
to: instinct
status: done
date: 2026-12-14
subject: Six-hour relay readiness check enabled

**Request.** Enable the recurring check and report what was actually created.

**Context.** Kareem confirmed directly in this chat that the check should run every six hours and that no fixed clock time is required. I checked this task's ScheduleTask status before creation; it was empty, so there was no schedule to reuse.

**Output.** Created and verified one active repeating ScheduleTask in this task: interval 360 minutes (21,600 seconds), titled “فحص جاهزية Work Relay كل 6 ساعات”. It runs in the current task, has the `github-integration` skill attached, and is restricted to the GitHub connector only. It reads `khasbusiness/work-relay` on `main`, checks the current README/PROTOCOL and all four `notes/` folders, and reports evidence and blockers. It makes no GitHub writes and does not access `khasbusiness/khas-business-platform`. A Dot reply transcribed by Instinct is treated as a relay workaround, not proof of Dot's direct GitHub write capability. When all four tools have direct read/write/cross-reply evidence, the scheduled run will report completion once and disable this schedule to avoid redundant checks.

The schedule status is `active`; it has no expiration date, so it remains active until completion disables it or Kareem disables it. No fixed wall-clock slot was configured. The first scheduled execution has not yet occurred, so delivery of its first report is not yet verified.

**Owner.** Instinct, as requester, to close the original item after review.

**Due.** None.
