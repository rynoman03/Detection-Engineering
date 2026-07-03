# Detection-Engineering

Detection engineering practice repo focused on Active Directory attack techniques: run an attack with [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team), collect the resulting Windows event logs, and write a [Sigma](https://github.com/SigmaHQ/sigma) rule that reliably catches it.

> [!NOTE]
> This is a lab/practice repo, not a production detection stack. No real environment telemetry, credentials, or IOCs from actual incidents are stored here.

## Approach

For each technique:

1. **Attack** — run the relevant Atomic Red Team test(s) against a lab AD environment.
2. **Collect** — capture the Windows Security/Sysmon event log entries the technique generates.
3. **Detect** — write a Sigma rule against those events.
4. **Evaluate** — note false-positive sources and what legitimate activity could trigger the same rule.

Each technique gets its own write-up in [`techniques/`](techniques/) using the [template](techniques/TEMPLATE.md), and its Sigma rule(s) live in [`rules/`](rules/).

## Layout

| Path | Purpose |
|------|---------|
| `techniques/` | One write-up per attack technique: what was run, what logs it produced, detection logic, and known false-positive tradeoffs. |
| `rules/` | Sigma rules, one file per technique, named to match its write-up. |

## Planned techniques

- [ ] Kerberoasting
- [ ] DCSync
- [ ] Pass-the-Hash

## Requirements

- A lab domain controller + at least one domain-joined Windows host (not production AD).
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) / `Invoke-AtomicRedTeam`.
- Sysmon (recommended) in addition to native Windows Security auditing, so rules aren't limited to what default auditing captures.
