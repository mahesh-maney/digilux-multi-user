# Multi-User Access: SA Decision Brief

**Date:** 18 Dec 2026 · **Scope:** Backend only (Python Lambdas + APIs). Frontend team consumes the API contract. **Ground rule:** No regression. Existing components are kept running and untouched unless approved below.

**Revision:** v2, 18 Dec 2026. Sub-User permissions, the permission model, scene types and the no-expiry option updated **as per Muzzamil's review**.

## 1. Requirement in brief

- An Owner creates reusable **configurations** (scope + role) per site. Limit is set in env (e.g. 10 per site).
- The Owner invites people by **email** and assigns them a configuration. Each invite **expires**, and invitees accept or reject it.
- Roles: **Owner** (full access) · **Sub-User** (operates devices, and creates, edits or deletes scenes, groups, automations, devices and zones **only as granted by the Owner** in the configuration) · **Guest** (operates devices and runs scenes only).
- Permissions are set **per configuration**. Default presets depend on site type: residential is permissive; hospitality and commercial are restrictive.
- Access is **time-bound**: `maxAccessDays` per configuration, **default 365 days, configurable**. The Owner can extend, shorten or revoke at any time.
- **No-expiry option** (as per Muzzamil's review): a configuration can allow it, and the Owner chooses it per invite. **Sub-Users only** (never Guests), and only when chosen explicitly. Access then ends only on revoke, leave or account deletion. The Owner gets an optional yearly reminder listing members with permanent access.
- **Live reference**: every Owner change reaches all accepted members at once. Members never get a copy.
- On expiry or revoke, the member’s access stops and they see an “access expired” message. The configuration is kept for reuse.
- Owner edits win over Sub-User edits. Every action is recorded in an audit log.

**Permission model** (as per Muzzamil's review)

| Permission | Owner | Sub-User | Guest |
|---|---|---|---|
| Operate devices, run scenes | ✓ | ✓ | ✓ |
| Create / edit / delete scenes | ✓ | Configurable | ✗ |
| Create / edit / delete groups | ✓ | Configurable | ✗ |
| Create / edit / delete automations | ✓ | Configurable (always visible to the Owner) | ✗ |
| Manage devices and zones | ✓ | Configurable | ✗ |
| Edit or delete Protected scenes | ✓ | ✗ | ✗ |
| See and delete all scenes, including Personal ones | ✓ | Own Personal scenes only | ✗ |
| Lock scenes, manage users and configurations | ✓ | ✗ | ✗ |

**Scene types** (as per Muzzamil's review)

| Type | Behaviour | Example |
|---|---|---|
| Personal | Created, edited and deleted by that member. Visible to them and the Owner. Removed when their membership ends. | Reading mode |
| Shared | Visible to all members of the configuration. Edit/delete needs the granted permission. Stays after the creator leaves. | Movie mode, Dinner mode |
| Protected | Members can run it; only the Owner can edit or delete it | Away mode, Holiday mode |

Items a Sub-User creates are added to their configuration's scope automatically. Owner locks and the assigned scope always apply.

## 2. Existing: reuse as-is (no modification)

| Component | Used for |
|----|----|
| Cognito user pool + identity pool | Login and identity |
| API Gateway `ds6nxf8ac5` | New `/v2/access/*` routes added (existing routes untouched) |
| S3 `digilux-metadata-bucket` | Reading and writing the Owner’s live site data |
| `user_device_details`, `digilux_user_data` | Site ownership lookup (read) |
| MQTT topic `iot/device/app/{userId}/update` | Real-time events to the app |
| AES-GCM email encryption helper | Encrypting invitee emails |
| SES (domain `iot.digilux.co.in`, production access) | Invite and expiry emails |
| Existing `/subuser/*` Lambdas, `subuser_role_sqs_worker` + queue | **Kept running, untouched** (cleanup later) |

## 3. Existing: reuse only with modification (decision needed)

| \# | Component | Modification | Implication if modified | Alternative |
|----|----|----|----|----|
| M1 | `subuser_role_data`, `user_subuser_mapping` | Add new attributes for configs and memberships | Old Lambdas would pick up new rows: invites appear in old screens, the old copy flow could accept them, roles become editable from old APIs. **Regression.** | **New tables** (see 4) |
| M2 | Scene / group / zone Lambdas | Add role, scope and expiry checks; write to the Owner’s folder | Changes the live Owner path. Regression risk on core features. | **New member routes on the same data.** Old routes already reject members (site not in their list). |
| M3 | `automation_handler` | Add an ownership check (today it looks up only by `automationId`) | Only cross-user calls are rejected, which is intended. Low risk. | None. Without it, any user can edit or delete any automation by its id. |
| M4 | App role `digilux-iot-core-access` | Remove `AWSLambda_FullAccess` | The app makes no direct Lambda calls (verified). Other clients still to be confirmed. | None. While it stays, every app user holds `lambda:*` on `*`. |
| M5 | POST `updateScene/Group/Zone/Device` (auth = NONE) | Add the Cognito authorizer | The app uses POST only for `updateGroup`. Need to confirm it sends a token. | None. Today these routes are open to anyone. |
| M6 | `CognitoIotPolicy` (`iot:*` on `*`) + `attach_policy` | Scope each user to their own controllers; update the policy when a device is added; backfill ~101 identities | Touches the device-control path for all users. Medium risk; needs staged rollout. | None. Member IoT restrictions **have no effect** while `*` remains. |
| M7 | Existing copy-model sub-users (9 roles) | Migrate to the live model | Data migration plus app changes for existing users | **Keep both models** until a later cleanup |

## 4. New components we introduce

| Type | Name | Purpose |
|----|----|----|
| Table | `access_configuration` | Configuration: role, scope, permission matrix, site-type preset, `maxAccessDays` (default 365, or no expiry), version |
| Table | `access_membership` | Invite and membership lifecycle (PENDING → ACTIVE → EXPIRED / REVOKED …) |
| Table | `access_audit_log` | Who did what, kept 90 days |
| Table | `access_scene_meta` (if D17 = A) | Scene type (Personal / Shared / Protected) and creator; the Owner's scene files stay untouched |
| Lambda | `access_config_handler` | Configuration CRUD, limit check, dry-run preview |
| Lambda | `access_owner_handler` | Invite (bulk), members, revoke, extend, stats |
| Lambda | `access_invitee_handler` | Invitations, accept/reject, shared sites, leave |
| Lambda | `access_member_data_handler` | Members' live read, and create / edit / delete of scenes, groups, automations, devices and zones within granted permissions |
| Lambda | `access_command_handler` | Member device commands: check, then publish to MQTT |
| Lambda | `access_iot_policy_sync` | Per-member IoT policy (listen only) |
| Lambda | `access_expiry_job` + EventBridge schedule | Expire records (skips no-expiry members), send warnings and the yearly permanent-access reminder, remove Personal scenes of ended memberships (interval set in env, default 5 min) |
| Layer | `access_authz` | Shared check of role, permission matrix, scene type, expiry and scope |
| Roles | Owner / Sub-User / Guest | **App roles** stored per person per site. Not IAM roles. |
| IAM | Least-privilege execution role per new Lambda | No wildcard permissions |
| Config | Env settings | `MULTIUSER_V2_ENABLED` (off by default), limits, expiry, `MAX_ACCESS_DAYS` (default 365), `PERMANENT_ACCESS_REMINDER_DAYS` (default 365), Personal-scene limit per member |
| Contract | OpenAPI + Postman + mock server | Frontend handover |

## 5. Not in scope for this feature

- Flutter / app changes (frontend team’s responsibility)
- **Local Wi-Fi (LAN) enforcement**: needs gateway firmware
- Push notifications (FCM/APNs); v1 uses MQTT + email
- Recurring access windows (e.g. Mon–Sat 9–6); planned for v2
- Resort/hotel multi-room model and a Front-desk role
- Alexa / Google Home access for members
- Retiring or cleaning up the old sub-user code
- A separate IAM role per user
- Production rollout and an automated deployment pipeline (manual deploy to the dev account for now)

## 6. Decisions needed from Nitin

**How to answer:** tick A or B for each item. **Option A is our recommendation.** Use Comments for any condition or alternative.

| \# | Decision needed | Option A (recommended) | Option B | Decision | Comments |
|----|----|----|----|----|----|
| D1 | Where to store configurations and memberships (M1) | New tables | Extend `subuser_role_data` / `user_subuser_mapping` | ☐ A ☐ B |  |
| D2 | How members read and update scenes, groups and zones (M2) | New member routes on the same data | Modify the existing scene/group/zone Lambdas | ☐ A ☐ B |  |
| D3 | Ownership check in `automation_handler` (M3) | Add the check | Leave as-is | ☐ A ☐ B |  |
| D4 | `AWSLambda_FullAccess` on the app role (M4) | Remove it | Leave as-is | ☐ A ☐ B |  |
| D5 | 4 POST update routes with no login (M5) | Add the Cognito authorizer (after confirming `updateGroup` sends a token) | Leave them open | ☐ A ☐ B |  |
| D6 | IoT policy `iot:*` on `*` (M6) | Scope **all** users to their own controllers, rolled out in stages | Restrict members only (bypassable while `*` stays) | ☐ A ☐ B |  |
| D7 | Existing copy-model sub-users (M7) | Keep the old and new models side by side | Migrate them to live now | ☐ A ☐ B |  |
| D8 | How roles are implemented | App roles per person per site (DynamoDB) | IAM roles | ☐ A ☐ B |  |
| D9 | How members operate devices | Hybrid: command gateway Lambda + listen-only IoT policy | Per-member IoT policy that allows direct publish | ☐ A ☐ B |  |
| D10 | Members see the state of **all** endpoints on an allowed controller | Accept for v1 | Filter now (needs topic/firmware change) | ☐ A ☐ B |  |
| D11 | About +200 ms per member command through the gateway | Accept | Not acceptable | ☐ A ☐ B |  |
| D12 | Members on the site’s Wi-Fi (local LAN control) | Out of v1; raise with the firmware team | Hold v1 until the firmware fix | ☐ A ☐ B |  |
| D13 | How a Sub-User’s scene edit reaches the controller | Same path as Owner edits today (please confirm: app or cloud?) | New cloud push by our Lambda | ☐ A ☐ B |  |
| D14 | Confirm who else uses the app role and IoT policy (for D4–D6) | We check CloudTrail read-only and report back | Team confirms manually | ☐ A ☐ B |  |
| D15 | Retention of ended memberships (holds invitee emails, PII) | Delete 12 months after they end (env setting) | Keep indefinitely | ☐ A ☐ B |  |
| D16 | Invite spam protection | Max invites per owner per day (env, default 50) | No limit | ☐ A ☐ B |  |
| D17 | Where scene type and creator are stored | New side table `access_scene_meta`; the Owner's scene files stay untouched | Add fields to the Owner's scene JSON in S3 (the existing app must ignore them) | ☐ A ☐ B | |
| D18 | Which items can be Personal | Scenes only in v1 | Scenes, groups and automations | ☐ A ☐ B | |
| D19 | Limit on Personal scenes | Per-member limit in env (default 10), within the controller's capacity (see I3) | No per-member limit | ☐ A ☐ B | |

## 7. Inputs needed

| \# | Input needed | Owner | Needed by | Status |
|----|----|----|----|----|
| I1 | **Question:** Does the app send a login token on `POST updateGroup`? What is the oldest app version still in use? | Frontend team | D5 | Question posted |
| I2 | **Question:** How does an Owner’s scene edit reach the controller today: does the app send it, or the cloud? | Frontend / firmware team | D13, Phase 2 | Question posted |
| I3 | **Question:** How many scenes can one controller store? | Firmware team | D19 | Question posted |

## 8. Key risks

| Risk | Mitigation |
|----|----|
| Guests on the site’s Wi-Fi control devices locally, bypassing the cloud | Frontend sends members via the cloud path; firmware fix raised separately |
| Access tokens last 1 day, so a revoked user still holds a valid token | Membership is checked on every request |
| The dev account also serves live V1 traffic | New code behind a feature flag; read-only regression baseline before every deploy |
