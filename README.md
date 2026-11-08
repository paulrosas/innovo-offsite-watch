# innovo-offsite-watch (X-OFFSITE)

An **outside-the-building** uptime check on `central.innovoauto.com`.

Every server Innovo hosts — Central, Mattermost, OpenObserve — runs on one Proxmox host at the
office, and the Mac's `crm-probe-watchdog` sits in the same room on the same power. So nothing we
host can report the **whole building** losing power or WAN.

This repo's GitHub Actions workflow runs on GitHub's servers (off-site), checks
`https://central.innovoauto.com/` every ~10 minutes with 3 retries, and on a confirmed outage
**texts Paul via Quo/OpenPhone** (also off-site). It is a backstop for a site-wide outage, separate
from `crm-probe-watchdog`, which covers deb1-alone failures.

- Alert channel is **off-site on purpose** (SMS, never Mattermost — Mattermost is at the office).
- De-duped to ~one text per clock-hour during a sustained outage.
- A monthly keep-alive commit prevents GitHub from disabling the schedule for 60-day inactivity.
- Secret `QUO_API_KEY` (OpenPhone API key) is set in repo settings; the `from` id `PNBGhzvmeu` is the
  Innovo main line's OpenPhone phoneNumberId (not a secret).

Built for Innovo Auto Detailing, 2026-11-07.
