# Jira story updates (29 Dec 2026)

Replace the whole description in Jira with the text under each story.

| Story | Jira | Action |
|---|---|---|
| US-22 Accept or Decline Ownership | E19989-392 | Update |
| US-25 Upload the ODPS File | E19989-395 | Update |
| US-26 Upload ODCS Files | E19989-396 | Update |
| US-28 Run Validation | E19989-398 | Update |
| US-33 View Accepted Status | E19989-403 | Update |
| US-50 Choose the Proposed Owner by Employee Search | New | Create |
| US-51 View Accepted Products on the Data Products Page | New | Create |

---

# [US-22] - Accept or Decline Ownership

## Description

As the proposed accountable owner of an approved request, I want to accept or decline ownership, so that a product ID is created only when I agree to own the product.

## Functional requirements

- The "Waiting for your acceptance" card lists approved requests where the user is the proposed owner: approved request, requester, approved by, approved on, action.
- The owner can open the request read-only.
- **Accept:** product PRD-#### is created as Draft, linked to the request and its decision rationale. The owner lands in the product workspace.
- **Decline:** a reason is mandatory. No product is created. The request goes back to Submitted, unassigned. The earlier decision stays in the history, marked "Previous decision". Governance and the requester are notified.
- **New owner after a decline:** a reviewer assigns the request to themselves and uses the existing clarification step to ask the requester for a new owner. The reviewer can't choose the owner. Once the request is approved again, the new owner must accept or decline.
- **No response:** the owner gets a reminder 3 days before the limit. After 14 days (configurable), it's treated as a decline with the reason "No response from owner".
- **System error on Accept:** no product is created, the request stays on the card, and the owner sees "Something went wrong. Please try again."
- No product ID exists before the owner accepts.

## Acceptance criteria

- The card shows only approved requests where the user is the proposed owner.
- Accept creates exactly one product in Draft and shows the confirmation message.
- Decline cannot be completed without a reason.
- After decline the request is Submitted and unassigned, and no product exists.
- After a decline, the previous decision is still visible in the history.
- After re-approval, the request appears only on the new owner's card.
- After 14 days without a response, the request is Submitted and unassigned, and the reason is recorded.
- If Accept fails, no product exists, and trying again creates only one.

---

# [US-25] - Upload the ODPS File

## Description

As an owner or delegate, I want to upload the ODPS product descriptor, so that the output ports are read from it.

## Functional requirements

- Step 1 of Upload artifacts. Only YAML files with `kind: DataProduct` are accepted.
- Output ports (name and technology: Snowflake table, Databricks view, Kafka topic, REST API) are read from the file.
- A file with no output ports is rejected.
- A scan result (Passed or Failed) is shown. In this release, the scan is a basic safety check: the file is within the size limit (configurable) and can be read safely.
- A Failed scan asks the user to replace the file, and blocks submission (see US-28).
- Upload adds an "ODPS uploaded" history entry.

## Acceptance criteria

- A valid ODPS is added and its ports appear.
- A wrong file kind, non-YAML file or no-port file is rejected with the message in the reference table.
- A file that is too large or can't be read safely shows Failed and asks the user to replace it.
- Only the owner and active delegates can upload.

---

# [US-26] - Upload ODCS Files

## Description

As an owner or delegate, I want to add data contracts for the output ports, so that every port is covered.

## Functional requirements

- Step 2 of Upload artifacts, unlocked after the ODPS is uploaded.
- Option **one ODCS per port** (recommended) or **one consolidated ODCS** (only when there are 2 or more ports).
- Changing the option removes the uploaded ODCS files after confirmation.
- Only YAML files with `kind: DataContract` are accepted.
- Each file shows a scan result (Passed or Failed), using the same safety check as US-25. A Failed scan asks the user to replace the file.
- Step 3: Continue to Validation unlocks when every port has a contract.

## Acceptance criteria

- Each port shows its contract once uploaded.
- Changing the option shows the confirmation pop-up and removes the ODCS files.
- A file that fails the scan shows Failed and asks the user to replace it.
- Validation stays locked until every port has a contract.

---

# [US-28] - Run Validation

## Description

As an owner or delegate, I want to run validation and see the results, so that I can fix problems before submitting. In this release, only the Bitol standards are supported: ODPS (Open Data Product Standard) for the product file and ODCS (Open Data Contract Standard) for the data contracts.

## Functional requirements

- The Validation tab is locked until every port has a contract.
- Validation runs on demand. Each check shows Passed, Failed or Warning:

| Check | Result |
|---|---|
| Files present | One ODPS and at least one ODCS |
| File format | Bitol YAML files; ODPS is `kind: DataProduct`; ODCS is `kind: DataContract` |
| File integrity | Checksum present |
| Security scan | Every file passed the scan. If not: "[file name] failed the security scan. Replace the file and validate again." |
| Standard and version | `apiVersion` is Bitol ODPS 1.x (now v1.1.0) and Bitol ODCS 3.x (now v3.2.0) |
| Minimum profile: ODPS | id, name, version, status, domain, description.purpose, team.name, at least one team.members entry (username, role), outputPorts (name, type, contractId), customProperties subdomain and node |
| Minimum profile: ODCS | id, version, status, description.purpose, schema (name, physicalType, description), and for every field: name, logicalType, physicalType, classification, description. `primaryKey: true` only on key fields |
| Release version | Warning if version is below 1.0.0 |
| ODPS-ODCS binding | Every output port has a contract; its `contractId` matches the `id` in the ODCS; no ODCS covers only some ports |

- Errors and warnings are listed per file and per issue.
- Errors block Submit. Warnings do not.
- The result is stale after any file change.
- Running validation adds a "Validation run" history entry (Passed or number of errors).

## Acceptance criteria

- Each check shows the right result for the uploaded files.
- A file that follows any other standard shows Failed: "[file name] is not a Bitol ODPS or ODCS file."
- A file with a wrong version or missing required fields shows Failed with a clear message.
- A file that failed the security scan shows Failed, and the package can't be submitted.
- A `contractId` that doesn't match any uploaded ODCS shows Failed.
- A pre-release version shows Warning and does not block Submit.
- Submissions stays locked while errors exist.

---

# [US-33] - View Accepted Status

## Description

As an owner or delegate, I want to see that my package was accepted, so that I know the product is discoverable and what it does not allow.

## Functional requirements

- Accepted is final. The Accepted banner is shown.
- Discovery shows Eligible (non-consumption).
- The product appears on the Data Products page, view only (see US-51).
- Nobody can consume the data. Certification and access approval are separate processes.
- Next actions shows "None. Discoverable (non-consumption)".

## Acceptance criteria

- The banner text matches the reference table.
- The package decision and rationale are visible on Submissions.
- The accepted product can be found on the Data Products page.
- No submit or upload action is offered after acceptance.

---

# [US-50] - Choose the Proposed Owner by Employee Search

## Description

As a requester, I want to pick the proposed owner from an employee search, so that the right person is asked to accept ownership.

## Functional requirements

- On the candidate request form, "Proposed accountable owner" changes from free text to an employee search by name or email.
- The person's name, email and login are saved with the request.
- Any active CIBC employee can be chosen.
- The field is optional. If it's blank, the requester is the proposed owner.
- Governance reviewers can see the owner but can't change it.
- For existing requests with a typed name, the requester picks the person the next time they edit. If an existing request is approved first, the reviewer asks the requester to pick one.

## Acceptance criteria

- Typed text that doesn't match an employee can't be saved as the owner.
- After approval, the request appears on the "Waiting for your acceptance" card of the chosen person only.
- If the field is blank, it appears on the requester's card.

---

# [US-51] - View Accepted Products on the Data Products Page

## Description

As a marketplace user, I want to find accepted data products, so that I know what exists and who owns it, even before I can use it.

## Functional requirements

- Data Products in the left menu is available to every role.
- Only products with an Accepted package are listed, with a "Design" badge.
- Users can search by name, domain or owner.
- Opening a product shows its details from the ODPS and ODCS files, view only.
- Request access is disabled, with the text "Available after certification."
- Connection details are never shown.

## Acceptance criteria

- An accepted product appears in the list. Products in any other status don't.
- Search returns matching products, or "No products match your search."
- Nobody can edit the product or request access from this page.
