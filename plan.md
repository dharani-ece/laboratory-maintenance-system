# Laboratory Maintenance System: Project Plan

## 1. Goal

A web application to track laboratory equipment, schedule maintenance, and record and resolve faults.

## 2. Users

| Role | Can do |
|---|---|
| Admin (HOD / lab in-charge) | Manage users, labs and equipment; view all reports |
| Technician | View assigned work; update repair and service records |
| Staff / student | Report faults and check their status |

## 3. Core features

1. Login with role-based access
2. Equipment register: ID, name, lab, serial number, purchase date, warranty, status
3. Preventive maintenance schedule with due and overdue alerts
4. Calibration records and next due date
5. Fault reporting: Open > Assigned > In progress > Resolved > Closed
6. Service history and cost per item
7. Dashboard and exportable reports (CSV)

## 4. Proposed tech stack

- Backend: Python, Flask
- Database: SQLite (move to PostgreSQL if usage grows)
- Frontend: HTML templates with Bootstrap
- Testing: pytest

## 5. Data model

- users (id, name, email, password_hash, role)
- labs (id, name, location, in_charge_id)
- equipment (id, lab_id, name, serial_no, purchase_date, warranty_end, status)
- maintenance_schedules (id, equipment_id, type, frequency_days, next_due)
- fault_reports (id, equipment_id, reported_by, assigned_to, description, priority, status, created_at)
- service_records (id, equipment_id, fault_id, performed_by, work_done, cost, service_date)

## 6. Milestones

| Week | Deliverable |
|---|---|
| 1 | Requirements, database design, project setup |
| 2 | Login, roles, lab and equipment management |
| 3 | Fault reporting and assignment |
| 4 | Maintenance and calibration scheduling, alerts |
| 5 | Dashboard and reports |
| 6 | Testing, fixes, documentation, deployment |

## 7. Success criteria

- Every item of equipment has a record and service history
- Overdue maintenance is visible on the dashboard
- Each fault can be traced from report to closure

## 8. Later enhancements

- QR code labels for equipment
- Email notifications
- Spare parts inventory
