# STANDARD OPERATING PROCEDURE (SOP)

## IQAC APPROVAL PORTAL - EVENT REQUEST MANAGEMENT SYSTEM

---

### DOCUMENT CONTROL

| **Field** | **Details** |
|-----------|------------|
| **Document ID** | SOP-IQAC-001 |
| **Version** | 1.0 |
| **Effective Date** | February 23, 2026 |
| **Department** | Internal Quality Assurance Cell (IQAC) |
| **Prepared By** | IT Department |
| **Reviewed By** | IQAC Coordinator |
| **Approved By** | Principal |
| **Next Review Date** | February 23, 2027 |

---

## 1. PURPOSE

This Standard Operating Procedure (SOP) provides comprehensive guidelines for the operation and management of the IQAC Approval Portal - an event request management system designed to streamline the approval workflow for institutional events across multiple hierarchical levels.

The purpose of this system is to:
- Standardize the event approval process
- Maintain transparent documentation of all approvals
- Enable efficient tracking of event requests
- Ensure accountability at each approval level
- Prevent duplicate event submissions

---

## 2. SCOPE

This SOP applies to:
- All faculty members (Staff) submitting event requests
- Heads of Departments (HODs) from all departments
- IQAC Coordinators
- Higher authorities (Principal, Director, AO, CEO)
- System Administrators

**Supported Departments:**
AI&DS, CSE, ECE, IT, MECH, AI&ML, CYS, R&A, CSBS, S&H

---

## 3. DEFINITIONS AND ABBREVIATIONS

| **Term** | **Definition** |
|----------|----------------|
| **IQAC** | Internal Quality Assurance Cell |
| **HOD** | Head of Department |
| **AO** | Administrative Officer |
| **CEO** | Chief Executive Officer |
| **Reference Number** | Unique 8-character alphanumeric identifier assigned by IQAC |
| **Workflow Roles** | Sequential approval chain (Principal, Director, AO, CEO) |
| **Recreation** | Process of sending request back to staff for modifications |
| **Auto-escalation** | Automatic forwarding of request when no action is taken within timeout period |
| **MERN Stack** | MongoDB, Express.js, React.js, Node.js |
| **AWS S3** | Amazon Web Services Simple Storage Service |

---

## 4. SYSTEM ROLES AND RESPONSIBILITIES

### 4.1 ADMIN
**Responsibilities:**
- Create, update, and delete staff accounts
- Add and manage HOD accounts (one per department)
- Create and manage role-based accounts (IQAC, Principal, Director, AO, CEO)
- Reset passwords for all users
- View all requests across departments
- Delete individual or all requests
- Monitor system-wide activity

**Access Level:** Full system access

---

### 4.2 STAFF (Faculty Members)
**Responsibilities:**
- Submit event requests with required documentation
- Upload event reports in PDF format (max 10MB)
- Edit and resubmit requests when recreation is requested
- Track request status in real-time
- Download approval reports after completion

**Access Level:** Limited to own requests

**Key Actions:**
- Create new event requests
- View request status
- Edit requests marked for recreation
- Download approval letters

---

### 4.3 HEAD OF DEPARTMENT (HOD)
**Responsibilities:**
- Review event requests from their department only
- Approve or request recreation with comments
- Ensure departmental events align with institutional goals
- Provide timely approval/feedback

**Access Level:** Department-specific requests

**Key Actions:**
- Approve requests (forwards to IQAC)
- Request recreation with mandatory comments
- View approval history
- Filter requests by event name

**Note:** HODs can only view and act on requests from their assigned department.

---

### 4.4 IQAC COORDINATOR
**Responsibilities:**
- Assign unique 8-character alphanumeric reference numbers
- Configure approval workflow by selecting higher authorities
- Approve or request recreation with comments
- Ensure reference number uniqueness
- Generate approval reports for completed requests

**Access Level:** All requests that have reached IQAC

**Key Actions:**
- Assign reference numbers (e.g., IQAC2026, AB123456)
- Select workflow roles (Principal, Director, AO, CEO)
- Approve requests (forwards to selected workflow)
- Request recreation with mandatory comments
- View all approval history

**Critical Rule:** Workflow cannot be modified for resubmitted requests.

---

### 4.5 HIGHER AUTHORITIES (Principal, Director, AO, CEO)
**Responsibilities:**
- Review requests assigned in workflow sequence
- Approve or request recreation with comments
- Provide final authorization for institutional events
- Ensure compliance with institutional policies

**Access Level:** Requests in their assigned workflow

**Key Actions:**
- Approve requests (forwards to next role in sequence)
- Request recreation with mandatory comments
- View complete approval timeline
- Filter by department and event name
- View all previous remarks

**Sequential Flow:** Principal → Director → AO → CEO (based on IQAC selection)

---

## 5. SYSTEM WORKFLOW PROCEDURE

### 5.1 EVENT REQUEST SUBMISSION (Staff)

**Step 1: Login**
- Navigate to the portal login page
- Select role: "STAFF"
- Enter registered name and password
- Click "Login"

**Step 2: Create New Request**
- Click "Create New Request" button
- Fill in required fields:
  - Event Name (must be unique)
  - Event Date
  - Purpose/Description
  - Upload Event Report (PDF only, max 10MB)
- Click "Submit Request"

**Step 3: Duplicate Detection**
- System automatically checks for similar event names
- If duplicate detected within department, request is rejected
- Modify event name if similarity threshold exceeded (70%)

**Step 4: Track Status**
- View request status on dashboard
- Check current approval stage
- View workflow timeline
- Download approval letter when completed

**Validation Rules:**
- Event name must be unique for the staff member
- Event names 90% similar to existing departmental events are blocked
- Event names 70% similar with 60% similar purposes are blocked
- PDF reports are mandatory
- File size must not exceed 10MB

---

### 5.2 HOD APPROVAL PROCESS

**Step 1: Login**
- Select role: "HOD"
- Select department from dropdown
- Enter password
- Click "Login"

**Step 2: View Pending Requests**
- Dashboard displays all pending requests from HOD's department
- Use event name filter if needed
- Review request details, event report, and purpose

**Step 3: Take Action**
- **Option A: Approve**
  - Click "Approve" button
  - Add comments (optional)
  - Confirm action
  - Request automatically forwards to IQAC
  
- **Option B: Request Recreation**
  - Click "Recreate" button
  - Add mandatory comments explaining required changes
  - Confirm action
  - Request returns to staff for modifications

**Step 4: Auto-escalation**
- If no action taken within timeout period (1 minute in testing, configurable)
- Request automatically escalates to IQAC
- HOD marked as "No Response"
- HOD gets locked from taking action until staff resubmits

**Timeline:** Review and approve within designated timeframe to avoid auto-escalation.

---

### 5.3 IQAC APPROVAL PROCESS

**Step 1: Login**
- Select role: "IQAC"
- Enter password
- Click "Login"

**Step 2: Review Request**
- Dashboard shows all requests that have passed HOD approval
- Review request details, department, event information
- Check uploaded event report

**Step 3: Assign Reference Number**
- Enter unique 8-character alphanumeric code (e.g., IQAC2026)
- System validates uniqueness in real-time
- Warning shown if reference number already exists
- All reference numbers converted to uppercase automatically

**Step 4: Configure Workflow**
- Select approval roles from available options:
  - ☐ PRINCIPAL
  - ☐ DIRECTOR
  - ☐ AO
  - ☐ CEO
- Select at least one role (mandatory)
- Roles will be processed in hierarchical order regardless of selection order

**Important:** For resubmitted requests, workflow is locked and cannot be changed.

**Step 5: Take Action**
- **Option A: Approve**
  - Verify reference number uniqueness
  - Ensure workflow roles selected
  - Add comments (optional)
  - Click "Approve"
  - Request forwards to first role in workflow
  
- **Option B: Request Recreation**
  - Click "Recreate" button
  - Add mandatory comments
  - Confirm action
  - Request returns to staff

**Step 6: Auto-escalation**
- If no action taken within timeout period
- Request automatically escalates to first workflow role
- IQAC marked as "No Response"
- IQAC gets locked from taking action until staff resubmits

**Reference Number Rules:**
- Exactly 8 characters
- Alphanumeric only (A-Z, 0-9)
- Must be unique across all requests
- Automatically converted to uppercase

---

### 5.4 HIGHER AUTHORITY APPROVAL PROCESS

**Step 1: Login**
- Select role: PRINCIPAL / DIRECTOR / AO / CEO
- Enter password
- Click "Login"

**Step 2: View Assigned Requests**
- Dashboard shows requests in assigned workflow
- Use filters for department or event name
- Review request details and approval history

**Step 3: Review Previous Approvals**
- View complete approval timeline
- Read comments from previous approvers
- Check reference number and workflow status

**Step 4: Take Action**
- **Option A: Approve**
  - Click "Approve" button
  - Add comments (optional)
  - Confirm action
  - If last role in workflow: Request marked as "Completed"
  - If not last role: Forwards to next role in sequence
  
- **Option B: Request Recreation**
  - Click "Recreate" button
  - Add mandatory comments explaining changes needed
  - Confirm action
  - Request returns to staff for modifications

**Step 5: Auto-escalation**
- If no action taken within timeout period
- Request automatically escalates to next role in workflow
- Current role marked as "No Response"
- Role gets locked from taking action until staff resubmits
- **Exception:** If last role in workflow, request STAYS with that role (no auto-completion)

**Approval Flow Sequence:**
Principal → Director → AO → CEO (based on IQAC's workflow selection)

---

### 5.5 RECREATION AND RESUBMISSION PROCESS

**When Request is Recreated:**

**Step 1: Staff Receives Recreation Notice**
- Request status shows "Waiting for Staff to Edit"
- Recreation comments visible from authority
- Request appears on staff dashboard

**Step 2: Staff Edits Request**
- Click "Edit Request" button
- Modify purpose/description based on comments
- Upload new event report if needed
- Event name and date cannot be changed
- Click "Resubmit"

**Step 3: Resubmission Flow**
- Request goes back to HOD for review
- After HOD approval, goes to IQAC
- After IQAC approval, returns directly to the authority who requested recreation
- Workflow configuration remains locked (cannot be changed)
- Request continues through remaining workflow roles

**Step 4: Authority Reviews Recreation**
- Authority can see request was resubmitted
- Previous recreation comments visible
- Can approve or recreate again if needed

**Key Rules:**
- Staff can only edit purpose and report file
- Event name and date are locked
- Workflow cannot be modified during resubmission
- Request resumes from the recreating authority

---

## 6. AUTO-ESCALATION MECHANISM

### 6.1 Purpose
Automatic escalation ensures timely processing of requests when approvers do not respond within designated timeframe.

### 6.2 Timeout Configuration
- **Current Setting:** 1 minute (for testing)
- **Production Recommendation:** 24-48 hours per role
- Configurable in backend server settings (AUTO_ESCALATION_TIMEOUT)

### 6.3 Escalation Rules

**For HOD:**
- Timeout starts when request reaches HOD
- If no action: Escalates to IQAC
- HOD marked as "No Response"
- HOD locked from taking action

**For IQAC:**
- Timeout starts when request reaches IQAC
- If no action: Escalates to first workflow role
- IQAC marked as "No Response"
- IQAC locked from taking action

**For Workflow Roles (Principal, Director, AO, CEO):**
- Timeout starts when request reaches the role
- If not last role: Escalates to next role in sequence
- If last role: Request STAYS with that role (no auto-completion)
- Role marked as "No Response"
- Role locked from taking action

**For Resubmissions:**
- Locked roles can take action again when request returns via recreation
- Lock is removed for the recreating authority only

### 6.4 Monitoring Auto-escalation
- Background job runs every 10 seconds
- Checks all pending requests
- Calculates time elapsed since currentRoleStartTime
- Performs escalation if timeout exceeded
- Logs all escalation activities

---

## 7. REFERENCE NUMBER SYSTEM

### 7.1 Format Requirements
- **Length:** Exactly 8 characters
- **Characters:** Alphanumeric only (A-Z, 0-9)
- **Case:** Automatically converted to uppercase
- **Examples:** IQAC2026, AB123456, KIT00001

### 7.2 Uniqueness Validation
- Real-time checking during IQAC approval
- Warning displayed if duplicate detected
- Database-level uniqueness constraint
- Cannot approve with duplicate reference number

### 7.3 Assignment Process
1. IQAC enters reference number in approval form
2. System validates format (8 alphanumeric characters)
3. System checks uniqueness across all requests
4. If unique: Approval proceeds
5. If duplicate: Error shown, must use different number

### 7.4 Best Practices
- Use consistent naming convention (e.g., DEPT+YEAR+SEQ)
- Maintain manual log of assigned numbers
- Check for duplicates before approving
- Use department codes for easy tracking

---

## 8. APPROVAL REPORT GENERATION

### 8.1 When Reports are Generated
- Only available when request status is "Completed"
- All workflow approvals must be obtained
- Reference number must be assigned

### 8.2 Report Contents
- Institution details and logos
- Event name, date, and department
- Purpose/description of event
- Reference number
- Complete approval timeline
- All approver names and roles
- Approval dates and timestamps
- Comments from each approver
- Recreation history (if applicable)

### 8.3 Accessing Reports
**Staff:**
- View completed requests
- Click "Generate Approval Report"
- Report opens in new tab
- Can download as PDF

**IQAC:**
- Same access as staff
- Can generate reports for any completed request

**Higher Authorities:**
- Can view reports for requests in their workflow

### 8.4 Report Format
- Professional letterhead with institution logos
- Structured chronological approval flow
- Digital timestamps
- Sequential approval status indicators
- Complete audit trail

---

## 9. SYSTEM ADMINISTRATION

### 9.1 Staff Account Management

**Creating Staff Account:**
1. Admin login
2. Navigate to "Manage Staff"
3. Click "Add New Staff"
4. Fill in details:
   - Name
   - Email (unique)
   - Department (from dropdown)
   - Password
5. Click "Create Staff"
6. Password is hashed before storage

**Updating Staff:**
1. Click "Edit" button on staff row
2. Modify name or email
3. Password changes require separate reset function
4. Click "Update"

**Deleting Staff:**
1. Click "Delete" button
2. Confirm deletion
3. Staff account removed from system

### 9.2 HOD Account Management

**Creating HOD Account:**
1. Admin login
2. Navigate to "Manage HODs"
3. Select department from list
4. If HOD exists, update; if not, create new
5. Enter HOD details:
   - Name
   - Password
6. Click "Assign HOD"
7. One HOD per department (enforced)

**Updating HOD:**
1. Select department
2. Modify HOD name if needed
3. Click "Update"

**Resetting HOD Password:**
1. Navigate to Admin Dashboard
2. Find HOD in department list
3. Click "Reset Password"
4. Enter new password
5. Confirm reset

**Removing HOD:**
1. Navigate to "Manage HODs"
2. Click "Delete" on department row
3. Confirm removal
4. Department no longer has assigned HOD

### 9.3 Role Account Management (IQAC, Principal, Director, AO, CEO)

**Creating Role Account:**
1. Admin login
2. Navigate to Admin Dashboard
3. Find role section (IQAC, Principal, etc.)
4. Click "Create [Role]"
5. Enter name and password
6. Click "Save"
7. One account per role (enforced)

**Resetting Role Password:**
1. Find role in Admin Dashboard
2. Click "Reset Password"
3. Enter new password
4. Confirm reset

### 9.4 Request Management (Admin)

**Viewing All Requests:**
- Navigate to "All Requests"
- Filter by department or event name
- View complete request details

**Deleting Individual Request:**
1. Find request in list
2. Click "Delete" button
3. Confirm deletion
4. Request permanently removed

**Deleting All Requests:**
1. Navigate to "All Requests"
2. Click "Delete All Requests"
3. Confirm action (warning displayed)
4. All requests permanently removed

**Warning:** Deletions are permanent and cannot be undone.

---

## 10. SECURITY AND ACCESS CONTROL

### 10.1 Authentication
- Role-based login system
- Password-based authentication
- Passwords hashed using bcrypt (10 salt rounds)
- No plaintext password storage

### 10.2 Authorization
- Each role has specific access permissions
- Staff can only view own requests
- HODs limited to department requests
- Higher authorities see workflow-assigned requests only
- Admin has full system access

### 10.3 Data Security
- HTTPS recommended for production
- Secure file storage using AWS S3
- Presigned URLs for temporary file access (15-minute expiry)
- Session-based user authentication
- CORS configured for frontend-backend communication

### 10.4 File Upload Security
- PDF files only
- Maximum file size: 10MB
- File type validation on server
- Virus scanning recommended for production
- Secure temporary file handling

---

## 11. TROUBLESHOOTING GUIDE

### 11.1 Common Issues and Solutions

**Issue: Cannot Submit Request**
- **Possible Causes:**
  - Duplicate event name detected
  - File size exceeds 10MB
  - File format not PDF
  - Missing required fields
- **Solution:**
  - Use unique event name
  - Compress PDF or reduce size
  - Convert file to PDF format
  - Fill all mandatory fields

**Issue: Reference Number Already Exists**
- **Cause:** Duplicate reference number
- **Solution:** IQAC must choose different 8-character code

**Issue: Cannot Edit Resubmitted Request**
- **Cause:** Request not marked for recreation
- **Solution:** Wait for approver to request recreation before editing

**Issue: Request Stuck in Approval**
- **Possible Causes:**
  - Approver not taking action
  - Auto-escalation disabled
  - Network connectivity issues
- **Solution:**
  - Contact approver directly
  - Check auto-escalation settings
  - Verify server status

**Issue: Cannot Login**
- **Possible Causes:**
  - Incorrect password
  - Account not created
  - Wrong department selected (for HOD)
- **Solution:**
  - Verify credentials
  - Contact admin for account creation
  - Select correct department

**Issue: Approval Report Not Generating**
- **Cause:** Request not completed
- **Solution:** Ensure all workflow approvals obtained before generating report

---

## 12. SYSTEM MAINTENANCE

### 12.1 Regular Maintenance Tasks

**Daily:**
- Monitor auto-escalation logs
- Check for system errors
- Verify file upload functionality

**Weekly:**
- Review pending requests
- Check database backup status
- Monitor storage usage (AWS S3)

**Monthly:**
- Review user accounts
- Audit approval workflows
- Update reference number logs
- Performance optimization

**Quarterly:**
- Security audit
- Update dependencies
- Review and update SOP if needed

### 12.2 Backup Procedures
- Database backup: Daily automated
- File backup (S3): Automatic versioning
- Configuration backup: Weekly
- Retention period: 90 days minimum

### 12.3 Performance Monitoring
- Response time tracking
- Database query optimization
- File upload/download speeds
- User concurrency levels

---

## 13. TECHNICAL SPECIFICATIONS

### 13.1 System Architecture
- **Frontend:** React.js
- **Backend:** Node.js with Express.js
- **Database:** MongoDB
- **File Storage:** AWS S3
- **Technology Stack:** MERN (MongoDB, Express, React, Node)

### 13.2 Server Requirements
- Node.js version 14 or higher
- MongoDB 4.4 or higher
- Minimum 2GB RAM
- 50GB storage (excluding S3)

### 13.3 Environment Variables Required
```
MONGO_URI=<MongoDB connection string>
PORT=<Server port, default 5000>
AWS_ACCESS_KEY_ID=<AWS access key>
AWS_SECRET_ACCESS_KEY=<AWS secret key>
AWS_REGION=<AWS region>
AWS_BUCKET_NAME=<S3 bucket name>
```

### 13.4 API Endpoints Summary
- Authentication: `/api/auth/login`
- Requests: `/api/requests` (GET, POST)
- Staff Management: `/api/admin/create-staff`
- HOD Management: `/api/admin/create-hod`
- Role Management: `/api/admin/:role/create`
- Request Actions: `/api/requests/:id/action`

---

## 14. BEST PRACTICES

### 14.1 For Staff
✓ Use descriptive, unique event names
✓ Provide detailed purpose descriptions
✓ Upload high-quality PDF reports
✓ Respond promptly to recreation requests
✓ Track request status regularly

### 14.2 For HODs
✓ Review requests within 24 hours
✓ Provide clear, constructive comments
✓ Ensure departmental alignment
✓ Use filters to manage workload efficiently

### 14.3 For IQAC
✓ Maintain reference number log
✓ Use consistent naming convention
✓ Select appropriate workflow roles
✓ Review request thoroughly before approval
✓ Provide detailed comments for recreations

### 14.4 For Higher Authorities
✓ Review complete approval history
✓ Provide timely feedback
✓ Use clear, actionable recreation comments
✓ Track pending requests regularly

### 14.5 For Administrators
✓ Regular database backups
✓ Monitor system logs
✓ Keep user accounts updated
✓ Perform security audits
✓ Document system changes

---

## 15. COMPLIANCE AND QUALITY ASSURANCE

### 15.1 Quality Standards
- All requests reviewed by minimum 3 authorities (HOD, IQAC, +1 workflow role)
- Reference numbers unique and traceable
- Complete audit trail maintained
- Document retention as per institutional policy

### 15.2 Audit Trail
- All actions logged with timestamps
- User identification for each action
- Approval comments preserved
- Recreation history maintained
- No-response escalations recorded

### 15.3 Data Retention
- Active requests: Indefinite
- Completed requests: Minimum 5 years
- Approval reports: Permanent archive
- User activity logs: 1 year

---

## 16. TRAINING REQUIREMENTS

### 16.1 User Training
**Staff Members:**
- System navigation (30 minutes)
- Request submission process (1 hour)
- Tracking and report generation (30 minutes)

**HODs:**
- Dashboard overview (30 minutes)
- Approval/recreation process (1 hour)
- Auto-escalation awareness (30 minutes)

**IQAC:**
- Reference number management (1 hour)
- Workflow configuration (1 hour)
- Report generation (30 minutes)

**Higher Authorities:**
- System overview (30 minutes)
- Approval process (1 hour)
- Recreation workflow (30 minutes)

**Administrators:**
- Complete system training (4 hours)
- User management (2 hours)
- Troubleshooting (2 hours)

### 16.2 Training Materials
- User manuals for each role
- Video tutorials (recommended)
- Quick reference guides
- FAQ document

---

## 17. SUPPORT AND CONTACT

### 17.1 Technical Support
- **Email:** [iqac-support@institution.edu]
- **Phone:** [Support Phone Number]
- **Hours:** Monday-Friday, 9:00 AM - 5:00 PM

### 17.2 Administrative Support
- **IQAC Office:** [Office Location]
- **Email:** [iqac@institution.edu]
- **Phone:** [IQAC Phone Number]

### 17.3 Escalation Matrix
1. **Level 1:** User attempts self-troubleshooting
2. **Level 2:** Contact IT Support
3. **Level 3:** Contact System Administrator
4. **Level 4:** Contact IQAC Coordinator
5. **Level 5:** Contact Principal's Office

---

## 18. REVISION HISTORY

| **Version** | **Date** | **Changes Made** | **Approved By** |
|-------------|----------|------------------|-----------------|
| 1.0 | February 23, 2026 | Initial SOP Creation | Principal |
|  |  |  |  |
|  |  |  |  |

---

## 19. APPENDICES

### Appendix A: Workflow Diagram
```
STAFF (Create Request)
    ↓
HOD (Approve/Recreate)
    ↓
IQAC (Assign Ref No, Select Workflow, Approve/Recreate)
    ↓
PRINCIPAL (if selected) → Approve/Recreate
    ↓
DIRECTOR (if selected) → Approve/Recreate
    ↓
AO (if selected) → Approve/Recreate
    ↓
CEO (if selected) → Approve/Recreate
    ↓
COMPLETED (Generate Approval Report)

Recreation Path: Returns to STAFF → HOD → IQAC → Recreating Authority
```

### Appendix B: Quick Reference - Timeout Settings
- Auto-escalation timeout: 1 minute (testing) / 24-48 hours (production)
- File presigned URL expiry: 15 minutes
- Session timeout: As per institution policy

### Appendix C: Department Codes
| **Code** | **Department Name** |
|----------|---------------------|
| AI&DS | Artificial Intelligence & Data Science |
| CSE | Computer Science & Engineering |
| ECE | Electronics & Communication Engineering |
| IT | Information Technology |
| MECH | Mechanical Engineering |
| AI&ML | Artificial Intelligence & Machine Learning |
| CYS | Cyber Security |
| R&A | Research & Analysis |
| CSBS | Computer Science & Business Systems |
| S&H | Science & Humanities |

### Appendix D: System Validation Rules
- Event name similarity threshold: 70%
- Purpose similarity threshold: 60%
- Reference number format: ^[A-Z0-9]{8}$
- File size limit: 10MB
- Allowed file type: PDF only

---

## 20. ACKNOWLEDGMENT

I acknowledge that I have read and understood this Standard Operating Procedure for the IQAC Approval Portal and agree to follow the guidelines outlined herein.

**Name:** _______________________________

**Role:** _______________________________

**Department:** _______________________________

**Signature:** _______________________________

**Date:** _______________________________

---

**END OF DOCUMENT**

---

*For questions or clarifications regarding this SOP, please contact the IQAC office or IT Support.*
