# RS NPC EMS — Dr. Graves

RS NPC EMS is a standalone FiveM emergency medical responder built around Dr. Graves, an infected NPC medic who can answer `/medic` calls when configured EMS staffing conditions allow it.

The resource uses deterministic Lua logic and standard GTA/FiveM NPC tasking. Dr. Graves drives an ambulance to the patient, approaches the scene, evaluates the configured injury state, performs treatment animations, heals or revives through the active medical provider, charges the configured treatment fee, and leaves the scene after the rescue.

## Main features

- Autonomous NPC ambulance response
- Injured, laststand and dead-player support
- Scripted examination, CPR-style treatment, healing and revive flow
- 124 bundled prerecorded dialogue clips
- 8 distinct voice personas
- One persona remains consistent for the full rescue session
- Dialogue timing follows real local audio playback
- Optional subtitles and facial talking animation
- Configurable EMS availability threshold
- Server-authoritative treatment eligibility and billing
- Cash/bank payment priority
- Payment settlement journal and administrative recovery commands
- Stuck-route recovery and patient-side relocation safeguards
- Return-to-ambulance and cinematic departure flow
- Qbox, QBCore and ESX compatibility paths
- Standalone/native fallbacks where practical
- No required external bridge resource

## Player command

```text
/medic
```

Healthy players are rejected by default. The resource can be configured for down-only use, or to accept wounded conscious players as well.

## Diagnostics

Client F8:

```text
npcemsdiag
```

This prints the current rescue stage, responder/ambulance distances, routing recovery state and animation diagnostics. It is read-only and does not affect billing or treatment.

Server console payment review commands:

```text
npcemssettlements
npcemssettle <review-id> refund
npcemssettle <review-id> complete
```

Review the original character's medical and payment history before settling an ambiguous transaction.

## Framework compatibility

`Config.Framework = 'auto'` detects the active framework at runtime.

Supported integration paths:

- Qbox: `qbx_core` with `qbx_medical`
- QBCore: `qb-core` with `qb-ambulancejob`
- ESX Legacy: `es_extended` with `esx_ambulancejob`
- Standalone/native fallback where no supported medical provider is available

Framework, payment, notification, progress, death-state and medical-provider handling are included under `bridge/`. No external `rs_bridge` dependency is required.

## EMS availability

By default, Dr. Graves responds only when the number of configured on-duty EMS players is at or below the threshold in `Config.EMS.MaxOnlineForNPCEMS`.

Configure job names and availability rules in `config.lua`.

## Medical flow

A normal rescue follows this sequence:

1. Player requests `/medic`.
2. Server validates patient condition, EMS availability, cooldown and funds.
3. Server creates Dr. Graves and the ambulance for the rescue session.
4. The responder drives toward a reachable road position near the patient.
5. Dr. Graves approaches the patient on foot.
6. The server revalidates the responder and patient before billing.
7. Dr. Graves performs the examination and treatment sequence.
8. The configured medical provider heals or revives the player.
9. The server confirms the medical result.
10. Dr. Graves returns to the ambulance and leaves the scene.

The resource includes bounded recovery logic for stalled routes, inaccessible patient locations, interrupted animations and cleanup failures.

## Voice personas

The package includes 124 local OGG dialogue clips organized across 8 prerecorded voice personas and multiple rescue categories.

One persona is selected when the rescue begins and remains locked for dispatch, arrival, diagnosis, treatment, recovery and departure so the speaker stays consistent throughout the encounter.

Audio is played locally through the bundled NUI. No external voice service or runtime speech service is required.

`Config.Audio` controls:

- Persona selection
- Volume
- Subtitles
- Lip/facial movement
- Dialogue timing safeguards

## Payment safety

Treatment billing is server-authoritative. The configured account priority is checked only when treatment is ready to begin.

A resource KVP settlement journal records payment intent, confirmed charges, refunds and ambiguous outcomes. Pending cases can be reviewed with the server-console settlement commands above.

## Responder safety and routing

The server tracks the original responder and ambulance network identities for each rescue session. Treatment is authorized only after the expected responder, routing bucket, patient and proximity conditions pass validation.

The ambulance includes configurable stuck detection and route retries. If the scene cannot be reached normally, the same responder can be relocated near the patient under the configured safeguards rather than creating a second rescue session.

After successful treatment, Dr. Graves returns to the ambulance and drives away when possible. Cleanup timeouts prevent abandoned entities from remaining indefinitely.

## Configuration

Primary settings are in `config.lua`, including:

- Framework selection
- `/medic` command
- Treatment price
- Payment priority
- Cooldown
- EMS jobs and staffing threshold
- Doctor and ambulance models
- Ambulance plate
- Spawn radius and driving behavior
- Route recovery
- Treatment animations and timing
- Departure behavior
- Voice persona behavior
- Subtitles and volume
- Debug mode

## Installation

1. Extract the folder as `rs-npcems`.
2. Ensure OneSync is enabled.
3. Start your framework and medical resource first.
4. Start `progressbar` first when used. A native progress fallback is included.
5. Add:

```cfg
ensure rs-npcems
```

6. Restart the resource or server after configuration changes.

## Version

Current release: `0.1.16`

This release renames the resource to `rs-npcems` and standardizes NPC EMS / voice-persona terminology throughout the package while preserving the existing rescue gameplay and bundled audio.
