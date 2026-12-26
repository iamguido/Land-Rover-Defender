# Defender MY2026 — JLR catalog discovery

Status: read-only experiment. These are DID identifiers published by the [JLR Data Hub diagnostic catalog](https://developer.jlr.com/catalog?category=diagnostics) under PCM and TCM, not decoded physical parameters. The catalog is for a general range of JLR vehicles and does not establish support on this Defender. The addressing 7E0/7E8 (engine), 7E1/7E9 (transmission) follows the existing signalset. The original 322 commands are preserved without changes. UDS service 22 only; no session changes, diagnostic security access, code clearing, configuration writes or actuator control.

## Candidate groups

| Module | Request/response | DIDs |
| --- | --- | --- |
| PCM | 7E0 / 7E8 | 0302, 0303, 0305, 0306, 0308, 0501, 0502, 0503, 0505, 0506, 0507, 0508, 0601, 0602, 0603, 0604, 0605, 0606, 4801, 4802, 4803, 4804, 4805, 4806 |
| TCM | 7E1 / 7E9 | 1E01, 1E02, 1E03, 1E04, 1E05, 1E06, 1E07, 1E08, 1F01, 1F02, 1F03, 1F04, 1F05, 1F06, 1F07, 1F08 |

Each command is restricted to model year 2026, has debug enabled and requests one read every 120 seconds. The first response data byte is an unsigned raw scalar, 0–255; response frames must be retained for later assessment. No pressure, temperature or other physical meaning is attributed before validation. F6xx and F8xx identifiers were excluded to avoid standard/identification duplicates. The other four PCM identifiers from the candidate catalog groups already in the fork (0301, 0304, 0307, 0504) are not duplicated.

## Test plan

1. Stationary vehicle, P with parking brake engaged, normal electrical supply. Test a small group first and see whether supported positive or negative responses arrive. Stop if communications degrade.
2. Keep the existing validated parameters and compare new bytes with known reference signals and, where possible, independent workshop diagnostic readings. Use response source, payload byte length and repeated observations to establish meaning and scale.
3. Only after a stable stationary read-only session, collect a normal driving log. Do not monitor or change the scanner while driving and do not deliberately provoke mechanical stress. A dashboard is not a substitute for the vehicle's safety warnings.
4. Do not include an unverified candidate in the official OBDb contribution. Eliminate standard OBD-II equivalents and existing signals. Only publish validated, genuinely new definitions.
5. The branch is intentionally separate from main. Pelican's repository-source setting takes the repository owner, not a branch; activation requires a later explicit decision to make this experimental signalset available from the source it loads.

Source: JLR Data Hub Diagnostics catalog, viewed 2026-12-26. OBDb source data is CC BY-SA 4.0; the existing attribution/notice is retained.
