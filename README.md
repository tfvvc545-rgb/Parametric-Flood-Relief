# Parametric-Flood-Relief

Parametric-Flood-Relief is a pair of Clarity smart contracts designed to support community disaster relief using river gauge and radar rainfall data. The system separates concerns into two on-chain components:

- hydrology-oracle: Maintains configurable hydrologic thresholds and records event observations submitted by an approved operator. It deterministically computes when a “flood event” has occurred based on simple rules over water-level and precipitation inputs.
- community-payout-pool: Holds relief funds and allows verified recipients to claim fixed payouts during active event windows. Payouts are bounded by pool liquidity and by per-address limits to avoid abuse.

Note: By design there are no cross-contract calls between these two contracts. They can be deployed independently; off-chain orchestration (indexer, bots, or UI) can relay event status from hydrology-oracle to community-payout-pool.

## Design goals

- Simplicity first: minimal state, explicit rules, deterministic outcome.
- Safety: caps, pausability, and role-guarded administrative actions.
- Transparency: on-chain parameters and emissions for event lifecycle.

## Components

### hydrology-oracle

Purpose: Encode the parametric trigger logic for flood events.

Core features:
- Admin-managed thresholds for river level (e.g., meters) and rainfall (e.g., mm over lookback windows).
- Single authorized operator to submit observations (water-level, rainfall, timestamp).
- Pure, on-chain rule: event = water-level >= L_threshold OR (rain_mm >= R_threshold AND water-level >= L_minor).
- Event lifecycle: open when trigger condition flips to true; close when a configurable cool-down period passes with no new triggers.
- Public read functions for current thresholds, last observation, and status.

Security/controls:
- Only admin may set thresholds or operator.
- Operator submissions limited by min reporting interval to avoid spam.
- Emits events for parameter changes and status transitions (via print).

### community-payout-pool

Purpose: Custody funds and distribute fixed payouts to eligible addresses during an active event window.

Core features:
- Deposit STX into the pool (anyone can deposit).
- Admin configures: per-claim payout amount, max claims per address, and claim window bounds.
- Address allowlist to gate eligibility.
- Claim function enforces window, allowlist, per-address cap, and pool solvency.
- Admin can pause/unpause claims.

Security/controls:
- No external calls; sends STX directly to claimant address.
- Admin role for parameter updates and pausing.
- Supply and accounting transparency via read-only getters.

## Project layout

- Clarinet.toml: Project configuration
- settings/: Network configurations
- contracts/: Clarity contracts (added on the development branch)
- tests/: Contract tests (added as needed)
- package.json: Scripts (e.g., `npm run check`)

## Development

1) Install prerequisites: Clarinet, Git, and GitHub CLI.
2) Clone the repository and install Node dependencies if needed: `npm install`.
3) Write or edit contracts under `contracts/`.
4) Validate syntax and checks: `npm run check`.

## Governance and roles

- Deployer is the initial admin for both contracts.
- Admin may transfer admin rights to a new principal.
- Only the designated operator may submit hydrologic observations.

## Limitations and assumptions

- The oracle does not fetch data; an off-chain agent must submit observations.
- No cross-contract calls: the payout pool trusts an off-chain coordinator to open/close windows in sync with real events.
- Units are abstract (e.g., mm, meters); the UI must ensure consistent units.

## License

MIT