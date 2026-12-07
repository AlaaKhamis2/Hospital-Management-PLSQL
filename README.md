 Hospital Management & Billing System (Oracle PL/SQL)

A backend database project built with Oracle PL/SQL to handle hospital clinic workflows—from scheduling appointments and issuing prescriptions to calculating insurance-adjusted bills and reporting department revenue.

 Overview

In a typical clinic workflow, manual booking leads to overlapping appointments, and billing requires pulling data from multiple sources (doctor fees, medication costs, and patient insurance). This project moves that business logic directly into the database layer using triggers and packaged PL/SQL routines.

Database Structure

The schema consists of 6 relational tables:

med_departments: Stores hospital departments and their physical locations.
med_doctors: Tracks doctor details, specialties, consultation fees, and active/inactive flags.
med_patients: Holds patient info along with their insurance discount percentage (0–100%).
med_appointments: Links patients to doctors with date/time and status tracking (SCHEDULED, COMPLETED, CANCELLED, NO_SHOW).
med_prescriptions: Stores diagnosis notes, prescribed medications, and medication costs per appointment.
med_invoices: Records itemized bills (consultation fee, medication cost, discount, net amount) and payment status (PAID or UNPAID).

Business Logic & Automation

Triggers
trg_validate_appointment: Runs before inserting or updating an appointment. It blocks past dates, rejects inactive doctors, and enforces a 30-minute buffer between appointments for the same doctor.
trg_process_prescription: Runs before inserting a prescription. It verifies that the appointment is currently SCHEDULED, then automatically updates the appointment status to COMPLETED.

 Package: pkg_hospital_billing
calc_net_amount(p_appointment_id): Function that calculates the final payable amount (consultation_fee + medication_cost - insurance_discount). Designed as a pure function so it can be called inside SQL queries.
generate_invoice(p_appointment_id): Procedure that checks if the appointment is COMPLETED, prevents duplicate invoices for the same visit, and inserts the calculated bill into med_invoices.
print_dept_revenue(): Procedure using an implicit cursor loop (LEFT JOIN across departments, doctors, appointments, and paid invoices) to print total paid invoices and revenue per department.

 Usage

1. Run hospital_management_system.sql in Oracle SQL Developer, Oracle APEX, or Oracle Live SQL.
2. Make sure SERVEROUTPUT is enabled (SET SERVEROUTPUT ON;) before calling pkg_hospital_billing.print_dept_revenue to view the printed report.
