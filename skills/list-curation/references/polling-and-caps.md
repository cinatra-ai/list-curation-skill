# Polling Protocol and Defensive Caps

Reference for `agent_run_get` polling and the caps of the `collect` step.

## Polling protocol

Applied to every child run that `collect` starts.

| Parameter | Value |
|---|---|
| Cadence | 5 s between polls (minimum 3 s) |
| Max cycles per child | 60 (= 5-minute cap) |
| Terminal statuses | `"completed"`, `"failed"` |
| Continuing statuses | `"queued"`, `"running"` |
| Stuck threshold | `"pending_approval"` for more than 30 s (6 cycles) |

On stuck (`pending_approval` for more than 6 cycles) or when the cap is reached: add a failure. For a company or a contact, go on with the next row. For the scrape, stop early (below). Never answer the approval of a child run.

## Defensive caps

| Cap | Value | Applied at |
|---|---|---|
| Scrape `maxUrls` | 50 | the scrape's `agent_run` inputParams |
| Contact-discovery `maxContacts` | 3 per accountId | the contact discovery's `agent_run` inputParams |
| Polling cap per child | 60 cycles x 5 s = 5 min | every child run |
| Total rows processed | No cap | company and contact discovery |

## Stop early or go on

A failure of one company or one contact goes into `failures` and `collect` goes on. `collect` stops early, with one failure and no members, only when:

1. `targetMemberType` is not supported (stage `validate`).
2. The scrape failed, waited for an approval or gave no item (stage `web-scrape`). After a review, `collect` returns the rows it kept.

`create` stops early only when there is no approved member, and then creates no list, or when `crm_list_create` throws: without a list there is nothing to add members to.

## Scope notes

- `sourceAgentRuns` provenance is not modeled by `crm_list_create` in the current CRM contract. The agent's return envelope includes the `agent_run_id` indirectly via the runtime's audit log; explicit list-level provenance is not planned for the current release.
- List creation is non-atomic: separate `crm_list_create` + N x `crm_list_member_add`. Partial-member failures are surfaced in `failures[]`; the list exists in the CRM with whatever members succeeded. Operators can re-add failed members via the Twenty UI.
