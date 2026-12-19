# New-hire onboarding

## Clarifying notes
```
Case:     offer (Greenhouse) → Workday → laptop + accounts → day 1
Volume:   ~150 hires/mo
Who:      HR coord, hiring mgr, IT mgr (approves), HR confirms day 1
Broken:   31% not ready day 1 (no laptop / no access)
Rules:    laptop ≥10d before start · accounts 3d before ·
          access only after bg check · rehire = reactivate
Systems:  Greenhouse, Workday (truth), Okta, vendor (email only)
Never:    access before bg check · duplicate rehire account ·
          personal data exposed
Success:  day-1 ready 69% → 95% · hours per hire ↓ ·
          0 early access · 0 duplicate accounts
```

## Files
- `onboarding workflow v1.drawio`: first attempt (about 30 min)
- `onboarding workflow v2.drawio`: revised: one straight workflow column, colour per actor (code grey, agent orange, person yellow, systems purple), background-check gate, staged Okta accounts with SCIM provisioning, vendor-reply agent, platform band and success metrics
- `onboarding workflow v3.drawio`: adds parallelism and timers: after the Workday step the run forks into a device track and an access track (background check → wait until 3 days before → Okta), each with durable timers (⏱) and dashed timeout paths, then joins before the day-1 readiness check
