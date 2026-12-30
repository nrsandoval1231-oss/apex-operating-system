# apex-operating-system builder guide

When stuck, uncertain, or recovering from context loss, reread the canonical PRD (or the governing mission or specification if no PRD exists), confirm the intended outcome and acceptance criteria, then continue within the approved scope.

## What this is

Carry a pool project from initial opportunity through construction and closeout with one durable identity.

## Read first

[README.md](README.md) · [STATE.md](STATE.md) · [MISSION.md](MISSION.md) · [MEMORY.md](MEMORY.md)

[STATUS.md](STATUS.md) · [PRD FINAL.md](PRD%20FINAL.md) · [README.md](docs/prd/README.md) · [HANDOFF.md](docs/HANDOFF.md) · [prd.md](apps/website/docs/prd.md) · [cinematic-homepage-vision.md](apps/website/docs/cinematic-homepage-vision.md) · [prd-pool-spa-plan-takeoff.md](apps/designer/prd-pool-spa-plan-takeoff.md)

## Product rules

Trace the same identifier through design, ordering and proposals. Keep closed project history read-only.

## Verify

From the repository root, follow the [setup instructions](README.md), then run `bash scripts/ci.sh`. Use disposable fixtures and report any missing prerequisites.

## Safety

- Production deploys need the owner's go-ahead.
- Tests never touch production or retained data.
- No secrets, credentials or customer data in Git or logs.
- Paid providers stay within their configured spend caps.
- No destructive data actions or history rewrites without the owner's go-ahead.

## Working practice

Finish the authorized outcome and measure the simplest baseline first. If results stall, revisit assumptions and retain failed evidence. Keep independent checks separate and update [status](STATE.md), [mission](MISSION.md) and [lessons](MEMORY.md) when their evidence changes.
