# Laboratory Maintenance System: Project Plan

## 1. Goal

A web application for one laboratory where an AI agent triages equipment faults. The agent suggests; the lab in-charge decides.

## 2. Version 1 scope

In scope:

1. Equipment list for one lab
2. Fault reports
3. AI agent that triages each new fault
4. Lab in-charge approval

Login with roles is included only so that approval is limited to the lab in-charge.

## 3. Users

| Role | Can do |
|---|---|
| Lab in-charge | Manage the equipment list and technicians; approve, edit or reject suggestions; close faults |
| Technician | View approved work; record the repair done |
| Staff / student | Report faults and check their status |

## 4. AI agent

**Trigger:** a new fault report is saved.

**Steps:**

1. Read the fault report and the equipment record.
2. Check the service history of that equipment.
3. Check the warranty end date against today's date.
4. Set the priority.
5. Suggest the repair.
6. Suggest a technician.
7. Save the suggestion with reasons and wait for approval.

**Tools the agent can call (all read-only):**

| Tool | Returns |
|---|---|
| `get_equipment(equipment_id)` | Name, serial number, warranty end, status |
| `get_service_history(equipment_id)` | Past faults and repairs |
| `check_warranty(equipment_id)` | In or out of warranty, days left |
| `list_technicians()` | Skills and number of open jobs |

**Output:** priority, suggested repair, suggested technician, warranty status, reason.

**Priority rules:**

| Priority | When |
|---|---|
| High | Safety risk (shock, smoke, burning smell), or a scheduled lab class cannot run |
| Medium | Equipment unusable or repeating fault, but the class can continue |
| Low | Minor fault; equipment still usable |

**Limits:**

- The agent cannot assign work, change equipment status or close a fault.
- If the equipment is under warranty, it suggests vendor service and advises against opening the unit.
- If there is no service history, it says so and does not invent one.
- If the agent fails or times out, the fault stays open for manual assignment.

## 5. Approval

The lab in-charge sees the suggestion beside the fault report and can:

- **Approve:** the fault is assigned to the suggested technician.
- **Edit and approve:** change priority, repair or technician first.
- **Reject:** give a reason and assign manually.

Status flow: Open > Awaiting approval > Assigned > In progress > Resolved > Closed

## 6. Tech stack

- Backend: Python, Flask
- Database: SQLite
- Frontend: HTML templates with Bootstrap
- Agent: an LLM API with tool calling; the API key is read from an environment variable and never committed
- Testing: pytest

## 7. Data model

- users (id, name, email, password_hash, role, skills)
- equipment (id, name, serial_no, purchase_date, warranty_end, status)
- fault_reports (id, equipment_id, reported_by, assigned_to, description, priority, status, created_at)
- agent_suggestions (id, fault_id, priority, suggested_repair, technician_id, reason, decision, decided_by, decided_at, reject_reason)
- service_records (id, equipment_id, fault_id, performed_by, work_done, service_date)

Past repairs, if the lab has them on paper, are entered once into service_records.

## 8. Milestones

| Week | Deliverable |
|---|---|
| 1 | Database, login and roles, equipment list with sample data |
| 2 | Fault reporting, status flow, service records |
| 3 | Agent with its four tools and saved suggestions |
| 4 | Approval screen, testing with sample faults, documentation |

## 9. Success criteria

- Every new fault gets a suggestion, or is clearly marked for manual assignment
- No work is assigned without the lab in-charge's decision
- Each suggestion shows the warranty status and the history it used
- On 20 sample faults, the in-charge approves at least 15 without changing priority or technician
- Each fault can be traced from report to closure

## 10. Later (not in Version 1)

- Calibration records and due dates
- Cost tracking
- Reports, dashboard and CSV export
- Preventive maintenance schedule and alerts
- More than one lab
- QR codes, email notifications, spare parts inventory
