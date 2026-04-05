# Smart Library Request Workflow in ServiceNow

## 📌 Overview
This project automates a library system in ServiceNow where students can request books and librarians manage approvals efficiently.

---

## 👥 Team
- ARIVANANTHAN.A (Team Lead)
- DEVARAJ.M
- ELAKKIYA.S
- RANJANI.C
- SANTHIYA.M

---

## 🎯 Objectives
- Automate book request workflow
- Implement role-based access control
- Track book availability and usage
- Generate reports for insights

---

## 🛠️ Technologies Used
- ServiceNow
- Flow Designer
- ACL (Access Control)
- UI Policies
- Tables & Forms

---

## 🔑 Roles
- **Student**: Request books
- **Librarian**: Manage books and approvals

---

## 🗂️ Tables

### Book Table (u_book)
Fields:
- Title
- Author
- ISBN
- Status (Available, Issued, Lost)

### Borrow Request Table (u_borrow_request)
Fields:
- Requested By
- Book (Reference)
- Request Date
- Status (Requested, Approved, Rejected, Returned)

---

## 🔗 Relationships
- Borrow Request → Book (Reference)
- Related list added in Book form

---

## ⚙️ Features

### ✔️ Reference Qualifier
- Only shows books where **Status = Available**

### ✔️ Flow Designer
- Trigger: When request is Approved
- Action: Update Book → Status = Issued
- Optional: Email notification

### ✔️ UI Policy
- Locks fields after approval to prevent editing

### ✔️ ACL (Access Control)
**Book Table:**
- Librarian: Full access
- Student: Read only

**Borrow Request Table:**
- Student: Create & Read own records
- Librarian: Full control

---

## 📊 Report
**Most Borrowed Books**
- Group by Book
- Count requests
- Show Top 5 books

---

## ✅ Testing
- Students request books
- Librarians approve/reject
- Book status updates correctly
- UI locks after approval
- Reports show accurate data

---

## 🏁 Conclusion
This system improves library management by automating workflows, enforcing access control, and providing useful insights.

---

## 🔗 Demo & GitHub
> Add your demo link here  
> Add your GitHub repository link here
