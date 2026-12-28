# Outputs of the Steps

Each model step of the list curator returns one JSON object with exactly the outputs of its row. All of them are required.

| Step | Outputs |
|---|---|
| propose | `seedUrls`, `outputSchema`, `plan`, `listName`, `instructions` |
| collect | `candidateMembers`, `dispatchedRuns`, `failures`, `listName` |
| create | `listId`, `memberCount`, `accountsCreated`, `contactsCreated`, `failures`, `summary` |

## create

```json
{
  "listId": "<crm_list_create.id>",
  "memberCount": 10,
  "accountsCreated": 0,
  "contactsCreated": 0,
  "failures": [
    {"rowIndex": 2, "stage": "crm-list-member-add", "error": "<reason>"}
  ],
  "summary": "Added 10 of 11 members to the list. 1 could not be added."
}
```

- `memberCount` is the number of different members that were ACTUALLY added, not the number of approved rows. Two rows with the same `objectId` are one member.
- `accountsCreated` and `contactsCreated` count the CRM records that the approved rows name as newly created; `0` when the rows do not say.
- When the list could not be created, `listId` is `""`, `memberCount` is `0`, `failures` has the one entry of the stage `crm-list-create`, and `summary` says that no member was added.

## Failure entries

An entry has `stage` and `error`, and `rowIndex` or `accountId` where the table says so. No other field is kept.

| stage | Step | rowIndex | accountId | When |
|---|---|---|---|---|
| `validate` | collect | — | — | `targetMemberType` is not supported |
| `web-scrape` | collect | — | — | the scrape failed, waited for an approval or gave no item |
| `company-discovery` | collect | present | — | no account for this row |
| `contact-discovery` | collect | present | present | no contacts for this account |
| `crm-list-create` | create | — | — | the list could not be created |
| `crm-list-member-add` | create | present | — | this member could not be added |

`error` is one sentence that the person can read.

A rejection in a review is no failure entry: the flow ends the run by itself.
