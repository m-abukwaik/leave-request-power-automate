# Automated Leave Request Approval (Microsoft Forms + Power Automate)

A company-wide, multi-level leave approval system built entirely on Microsoft 365: no SharePoint lists, no shared mailbox for the flow, no extra licenses.

> **The modern sequel:** In 2017 I built a paperless HR system with smart PDFs and JavaScript ([case study](https://github.com/m-abukwaik/hr-eforms-paperless-workflow)). This is the same idea rebuilt with today's cloud tools.

---

## At a glance
| | |
|---|---|
| **Problem** | Leave requests on paper, old apps or email: slow, lost, no tracking |
| **Solution** | One Microsoft Form + one Power Automate flow with 2-stage approval |
| **Approvers found automatically** | Direct manager from **Entra ID**, site manager by **office location** |
| **Approve from** | Outlook email buttons **or** Teams Approvals app |
| **Tracking** | Unique reference number per request + status email at every step |
| **Constraints** | No SharePoint lists, no new shared mailboxes (company policy) |
| **Deployment** | Dedicated Production environment, packaged in a solution, backed up |
| **Investment** | Zero. Existing Microsoft 365 licenses only |

---

## The flow
```mermaid
flowchart TD
    A[Employee submits<br/>Leave Request Form] --> B[Flow gets profile<br/>+ manager from Entra ID]
    B --> C[Pick site manager<br/>by office location]
    C --> D[Email to employee:<br/>Request received · Ref. N]
    D --> E{Direct Manager<br/>Approve / Reject}
    E -- Reject --> R1[Email to employee:<br/>Rejected + comments]
    E -- Approve --> F[Email to employee:<br/>Approved by manager]
    F --> G{Site Manager<br/>Approve / Reject}
    G -- Reject --> R2[Email to employee:<br/>Rejected + comments]
    G -- Approve --> H[Email to HR<br/>with full details]
    H --> I[Email to employee:<br/>Final approval]
```

---

## Build guide

### 1. The form (Microsoft Forms)
**Settings:**
- ✅ Only people in my organization can respond
- ✅ Record name

**Questions (example):**
| Question | Type | Required |
|---|---|---|
| Leave type (Annual, Sick, Emergency, During office hours…) | Choice | ✅ |
| Start date / End date | Date | ✅ |
| Note / reason | Text | |
| Medical report (sick leave) | File upload | Conditional (branching) |

> With "Record name", the flow knows exactly who submitted, with no typing of names or emails.

### 2. Prerequisite: Entra ID profiles
Every employee must have:
- **Manager** set (Entra ID / Microsoft 365 admin center)
- **Office location** set (e.g. `Site A`, `Site B`, `Head Office`)

> If a user has no manager, the flow fails at "Get manager". Check this before launch.

### 3. The flow (Power Automate)
| # | Action | Key settings |
|---|---|---|
| 1 | **When a new response is submitted** | Form = your leave form |
| 2 | **Get response details** | Response Id = from trigger |
| 3 | **Get user profile (V2)** | User = `Responder's Email` |
| 4 | **Get manager (V2)** | User = `Responder's Email` |
| 5 | **Initialize variables** | `SiteManagerEmail`, `HRManagerEmail`, `HRTeamEmails` |
| 6 | **Switch** on `Office location` | Each case sets `SiteManagerEmail` for that site; Default = fallback approver |
| 7 | **Send an email (V2)** → employee | "Request received · Ref. `Response Id`" |
| 8 | **Start and wait for an approval** | Approve/Reject – First to respond · Assigned to = manager `Mail` · Details = name, type, dates, reason |
| 9 | **Condition** | `Outcome` (from step 8) is equal to `Approve` |
| 9a | ↳ No | Email employee: rejected by manager + `Responses Comments` |
| 9b | ↳ Yes | Email employee: approved by manager → **Start and wait for an approval** (Site Manager) |
| 10 | **Condition** | `Outcome` (from the site manager approval) is equal to `Approve` |
| 10a | ↳ No | Email employee: rejected by site manager + comments |
| 10b | ↳ Yes | Email HR (To: HR manager, CC: HR team) with all details → email employee: final approval |

> Each Condition must use the `Outcome` of **its own** approval step. Mixing them up is the most common mistake.

### 4. Reference number
Use the form's **Response Id** as the reference (e.g. `Ref. 10`). It's unique, automatic and easy for users to quote.

### 5. Production deployment
| Step | Why |
|---|---|
| Create a dedicated **Production environment** | Separates business-critical flows from personal / test ones |
| Put the flow in a **Solution** | Easy to move, version and back up |
| Run the flow under a **service / HR account**, not a personal one | Keeps working if someone leaves |
| **Export the solution** (versioned, e.g. `1.0.0.1`) | Backup + rollback |
| Turn off the old test flow | Avoid duplicate emails |

### 6. Launch
- Short, simple announcement email for employees: link + QR code, 4 steps, what happens next
- Note for managers: approvals arrive by **email and Teams**; check Junk the first time
- Paper / email requests no longer accepted from launch date

---

## Lessons from the field
- **Forms trigger not firing after a move / import?** Turn the flow **off and on** again. It re-registers the trigger.
- **Default environments may not support solutions** (no Dataverse). Export as a package, import into the new environment, then add it to a solution.
- **Hard-coded names and emails don't scale.** Pulling the manager from Entra ID and the site from office location means no flow edits when staff change.
- **Non-technical users need the shortest possible instructions.** One link, a QR code, four steps.
- **Privacy:** employees only see the form; approvers only see their own approvals; the flow is visible only to its owners.

---

## Then vs now
| 2017: Smart PDF e-forms | Today: Forms + Power Automate |
|---|---|
| Manager picked from a drop-down | Manager pulled from Entra ID automatically |
| Passwords stored in the PDF | Company sign-in (SSO + MFA) |
| Outlook opened with the PDF attached | Approvals in Outlook and Teams |
| Archive via mailbox rules | Every run logged in Power Automate + email trail |
| Holidays updated in the code yearly | Logic and data separated, editable without code |

---

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
