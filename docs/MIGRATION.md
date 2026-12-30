# Migration plan: token-registry (EC2) to token-broker (Vercel)

## Why
- The EC2 `token-registry` mints GitHub App installation tokens for the TODO-or-not action. Its `/token` endpoint has no authentication, so anyone can mint tokens for any installation of the App.
- Its scheduled healthcheck lives in a private repo whose Actions billing is blocked, so it fails at startup. The EC2 box costs money to keep running.
- The replacement is `apps/token-broker` in the Creek Street Digital monorepo, served at `token.creekstreet.digital`. It requires a GitHub Actions OIDC token, verifies that the App is installed on the calling repo, and mints a token scoped to that repo only.

## Trust model
- Installing the App on a repo is the authorization. There is no owner allowlist, so self-service installs work as they do today.
- The App's own permissions cap what any token can do.
- Consumers trust the broker, which holds the App key. The broker is a single small file, documented in its README. It is not public yet.

## Current state
| Piece | Location | Status |
|---|---|---|
| Legacy minter | EC2, `Start-Out/token-registry` (private) | Running; healthcheck failing (Actions billing) |
| Broker | `creekstreetdigital/apps/token-broker` on `feat/token-broker` | Typechecks; rejection paths smoke-tested; not deployed |
| Action | `todo-or-not/action.yml` | Supports `token_broker_url`; falls back to legacy when empty; uncommitted |

## Target state
- Broker deployed on Vercel at `https://token.creekstreet.digital/api/v1/todoon`, Root Directory `apps/token-broker`.
- Action's `token_broker_url` defaults to that URL. Legacy path removed.
- EC2 stopped, `token-registry` archived, old App key deleted.

## Phases

### Phase 0: Prepare the broker (CSD)
1. Review `feat/token-broker`, then merge to `main`.
2. Create the Vercel project with Root Directory `apps/token-broker`.
3. Set `TODOON_APP_ID` and `TODOON_APP_PRIVATE_KEY`.
4. Attach the domain `token.creekstreet.digital`.
5. Deploy. Confirm GET returns 405 and an unauthenticated POST returns 401.
6. Run one real call with an OIDC token from a test workflow in a repo where the App is installed.

**Exit:** the domain serves the broker, and a real OIDC call returns a token scoped to that repo.

### Phase 1: Ship broker support in the action (todo-or-not)
1. Commit the `action.yml` change, including the `python_version` fix for #444, on a branch. Keep `token_broker_url` default empty for now.
2. Release a new minor version.
3. Document `token_broker_url` and `permissions: id-token: write` in the README.

**Exit:** the release is published and tagged.

### Phase 2: Pilot
1. Migrate the pilot consumer: `creekstreetdigital/creekstreetdigital` (`.github/workflows/ci.yml`), which already uses the action and has the App installed. It is pinned to `v0.14.11`, which predates `token_broker_url`, so point it at the 0.15.0 release (or a branch ref) for the pilot. It needs:
   - `permissions: id-token: write` in its workflow
   - `token_broker_url: https://token.creekstreet.digital/api/v1/todoon` on the action
2. For each, verify that issues are created, the token is scoped to that repo, and the deprecation warning is gone.
3. Check one full scheduled run.

**Exit:** the pilot repo passes a full run through the broker.

### Phase 3: Announce and sunset
1. Present this plan to StartOut, with the cutover date.
2. Cutover date: 1 March 2027. The window runs from the announcement until then.
3. Consumers keep working on the legacy path during the window, with a deprecation warning in their logs.

**Exit:** all known consumers have migrated, or have agreed to the cutover date.

### Phase 4: Cutover
1. Set the action's `token_broker_url` default to `https://token.creekstreet.digital/api/v1/todoon`. The input stays, so self-hosted brokers can override it.
2. Release a major version that removes the legacy steps. From then on, consumers that haven't added `id-token: write` fail with a clear error.
3. Update the README.

**Exit:** the major version is published, and the pilot repo still passes.

**Note on who breaks:** existing users on a floating major tag (such as `@v3`) break when the new major is published, unless they've already added the permission. Users pinned to an older exact tag or commit keep the legacy action until EC2 is stopped in Phase 5.

### Phase 5: Decommission
1. Stop the EC2 instance. Keep a snapshot for a few weeks.
2. Archive `Start-Out/token-registry`.
3. Generate a new App private key, store it only in Vercel, and delete the old key from the App settings.
4. Confirm nothing references `todoon-auth.trentonyo.com`.
5. Repoint `todoon-auth.trentonyo.com` at a small responder that returns `410 Gone` with a JSON body, for example `{"error": "token service retired; see https://github.com/<org>/todo-or-not/blob/main/docs/MIGRATION.md"}`. Don't redirect it to the new broker: legacy callers send no OIDC token, so they'd get a 401 from the new endpoint. Keep the 410 responder up for at least several months, since forgotten workflows will still call it.

**Exit:** EC2 terminated, the old key revoked, no legacy references remain, and the old hostname returns 410 with a pointer to this doc.

## Rollback
- Before Phase 4: a consumer clears `token_broker_url` to return to the legacy path. EC2 stays up until Phase 5.
- After Phase 4: pin the previous major version of the action. EC2 must still be up for this to work.

## Risks
- **The EC2 endpoint is open until cutover.** That could be weeks. Decide whether to accept it or rotate the key early.
- **Consumers forget `id-token: write`.** The action errors with a clear message, but their run still fails.
- **Vercel is a new dependency.** An outage takes the action down. The legacy path is gone after Phase 4.
- **Unknown consumers.** Anyone outside the group only finds out when their run fails. See "Finding consumers" below.
- **Closed-source broker.** Consumers trust code they can't read. The README describes its two checks.

## Open decisions
1. Rotate the App key now, or at Phase 5. Rotating now means updating the key in Vercel at the same time.
2. Moving TODO-or-not into the CSD org. Optional. It saves no minutes because the repo is public.

## Decided
- Cutover date: 1 March 2027 (62 days from 29 Dec 2026).
- No owner allowlist. Installation is the authorization.
- Broker stays in the CSD monorepo for now. No separate public repo.
- Rotate the App key at Phase 5.
- Old hostname: keep EC2 on it until Phase 5, then return 410 Gone with a pointer to this doc. No redirect to the new broker.

## Finding consumers
- **Public repos on GitHub:**
  ```
  gh search code 'Start-Out/todo-or-not' --extension yml --json repository,path --limit 100
  ```
  Check the `uses:` line in each result to see which tag it pins.
- **Dependents page:** `https://github.com/Start-Out/todo-or-not/network/dependents`. Not complete for Actions usage, so use it as a second source.
- **Private repos, including the day-job org:** neither method can see them. Search that org directly with `gh search code 'Start-Out/todo-or-not' --owner <org> --extension yml`, or ask the owners.
- Forks and vendored copies won't appear in either search. Ask the group directly.

### Results (searched 2026-12-26)
Code search for `Start-Out/todo-or-not` in workflow files found:

| Repo | Visibility | How it uses TODO-or-not | Affected by cutover? |
|---|---|---|---|
| `creekstreetdigital/creekstreetdigital` `.github/workflows/ci.yml` | Private (CSD) | `uses: Start-Out/todo-or-not@v0.14.11` | Yes. Pinned to an exact tag, so it stays on the legacy path until EC2 stops, then breaks. Migrate in Phase 2. |
| `mindquilt/nextgen` `.github/workflows/integrate.yml` | Private | `pip install todo-or-not==0.14.11`, then runs `todoon --print` | No. Uses the CLI directly, not the action. The CLI doesn't change in this migration. |

Also matched but not consumers: `junaid-mohammad/Todo-Or-Not-Todo`, `kingavatar/TodoBackend`, and `MattiasNyqvist/todo-one`. Their matches are unrelated text, not TODO-or-not usage.

Dependents page entries checked: `alphavector/all` (last pushed 2024-10-22) and `Lyn4ever29/pipy_server` (last pushed 2024-08-30; its description is a Chinese-language "local PyPI mirror server" project). Neither has any reference to TODO-or-not in code search, so the dependents page is listing them through package metadata rather than the action. Neither is affected by the cutover.

Correction: the day-job repo (`mindquilt/nextgen`) runs the CLI directly via pip and does not use the action, so the cutover does not affect it. The only action consumer found in the monorepo is `creekstreetdigital/creekstreetdigital`, which is the pilot in Phase 2.

Not covered by these searches: forks and anything outside the default branch. The dependents page has been checked by hand (see above).

## Messaging

### Deprecation notice (Phase 3)
> TODO-or-not is moving its GitHub authentication to a new token broker. The old token service will be shut down on [date]. If your workflows use the TODO-or-not action, please update them before then:
>
> 1. Add `id-token: write` to your workflow's `permissions`.
> 2. Your GitHub App installation doesn't change, so nothing needs reinstalling.
>
> ```yaml
> permissions:
>   contents: read
>   issues: write
>   id-token: write
> ```
>
> Until 1 March 2027, the action keeps working on the old path and logs a deprecation warning. After that, workflows without `id-token: write` fail with a clear error. Questions? [contact].

### Cutover release notes (Phase 4)
> Breaking change: TODO-or-not now authenticates through `token.creekstreet.digital`. Workflows must add `permissions: id-token: write`. The `python_version` default is now `"3.11"`. If you pin an older version of the action, nothing changes for you until you upgrade.
