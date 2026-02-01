# 🎨 Frontend UI Guide - Visual & Data Flow Documentation

This guide shows **exactly what pages look like** and **what data flows between user interface and backend**.

---

## 📱 Page 1: LOGIN PAGE

### What the User Sees (UI Layout)
```
┌─────────────────────────────────────────────┐
│                                             │
│              Teklesawiros                   │
│          Student Management System          │
│                                             │
├─────────────────────────────────────────────┤
│                                             │
│        🔐 ADMIN LOGIN                       │
│                                             │
│   ┌─────────────────────────────────────┐   │
│   │ Username                            │   │
│   │ [_____________________]             │   │
│   └─────────────────────────────────────┘   │
│                                             │
│   ┌─────────────────────────────────────┐   │
│   │ Password                            │   │
│   │ [_____________________]             │   │
│   └─────────────────────────────────────┘   │
│                                             │
│   ┌─────────────────────────────────────┐   │
│   │         [  LOGIN  ]                 │   │
│   └─────────────────────────────────────┘   │
│                                             │
└─────────────────────────────────────────────┘
```

### Step 1: User Enters Credentials
```
User Types:
- Username: admin
- Password: password123
```

### Step 2: User Clicks LOGIN Button
The **frontend sends this** to backend:

```json
{
  "username": "admin",
  "password": "password123"
}
```

**Backend receives** above JSON and processes it.

### Step 3: Backend Checks Credentials
Backend does:
1. Find user with username "admin"
2. Verify password matches
3. Create session/token
4. Send back response

### Step 4: Backend Sends Response Back

**Success Response (200 OK):**
```json
{
  "message": "Login successful",
  "username": "admin"
}
```

**What this means:**
- ✅ Login worked!
- Admin is now logged in
- Frontend stores this info and shows next page

**Failure Response (401 Unauthorized):**
```json
{
  "message": "Invalid credentials"
}
```

**What this means:**
- ❌ Username or password wrong
- Show error message to user
- Stay on login page

---

## 📱 Page 2: DASHBOARD (After Login)

### What the User Sees
```
┌────────────────────────────────────────────────────────┐
│ Teklesawiros Student Management   [Logout] [👤 Profile]│
├────────────────────────────────────────────────────────┤
│                                                        │
│  DASHBOARD                                             │
│                                                        │
│  Welcome, Admin!                                       │
│                                                        │
│  Quick Stats:                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Total        │  │ Active       │  │ Avg          │ │
│  │ Students: 45 │  │ Courses: 8   │  │ Attendance:  │ │
│  │              │  │              │  │ 92.5%        │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                        │
│  Recent Activities:                                    │
│  ┌────────────────────────────────────────────────────┤
│  │ • John Smith marked present                         │
│  │ • Course "Math 101" completed by 12 students       │
│  │ • New student: Abebe Kebede registered             │
│  │ • Attendance for today: 38/45 (84%)                │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  [👥 Manage Students] [📚 Manage Courses]            │
│  [✓ Attendance]       [📊 Reports]                    │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### How Frontend Gets Dashboard Data

**Frontend asks backend:**
```
GET http://localhost:8080/api/students
GET http://localhost:8080/api/courses
```

**Backend sends back complete list:**

```json
{
  "students": [
    {
      "id": 1,
      "firstName": "John",
      "fatherName": "Smith",
      "grandfatherName": "Johnson",
      "christianName": "Yohannes",
      "birthYear": "2010",
      "mobile": "+251911234567",
      "address": "Addis Ababa",
      "category": "A",
      "imageurl": "https://example.com/john.jpg"
    },
    {
      "id": 2,
      "firstName": "Abebe",
      "fatherName": "Kebede",
      "grandfatherName": "Desta",
      "christianName": "Amanuel",
      "birthYear": "2012",
      "mobile": "+251922345678",
      "address": "Addis Ababa",
      "category": "A",
      "imageurl": "https://example.com/abebe.jpg"
    }
  ],
  "totalCount": 45
}
```

**Frontend displays:**
- Shows "Total Students: 45"
- Shows list of recent 5 students
- Calculates stats

---

## 📱 Page 3: STUDENT DETAILS PAGE

### What the User Sees
```
┌────────────────────────────────────────────────────────┐
│ < Back  Student Details                       [Edit]   │
├────────────────────────────────────────────────────────┤
│                                                        │
│  [Profile Image]                                       │
│                                                        │
│  📋 PERSONAL INFORMATION                               │
│  ┌────────────────────────────────────────────────────┤
│  │ Name:              John Smith Johnson               │
│  │ Christian Name:    Yohannes                         │
│  │ Birth Year:        2010 (Age: 14)                   │
│  │ Category:          Category A                       │
│  │ Mobile:            +251911234567                    │
│  │ Address:           Addis Ababa, Ethiopia            │
│  │ Status:            Active                           │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  📚 COURSES ENROLLED (3)                               │
│  ┌────────────────────────────────────────────────────┤
│  │ Course Name      │ Started │ Status      │ Progress │
│  ├─────────────────┼─────────┼─────────────┼──────────┤
│  │ Math 101        │ Jan 2024│ In Progress │ 65%      │
│  │ English 101     │ Jan 2024│ In Progress │ 45%      │
│  │ Science 101     │ Feb 2024│ Pending     │ 0%       │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  ✓ ATTENDANCE RECORD                                   │
│  ┌────────────────────────────────────────────────────┤
│  │ Total Sessions:   45                               │
│  │ Present:          42 (93.3%)                        │
│  │ Absent:           3 (6.7%)                          │
│  │ Last Updated:     Today at 10:30 AM                 │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  [View Detailed Attendance] [Update Profile]           │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### How Frontend Gets Student Details

**Step 1: User clicks on a student (id = 1)**

Frontend sends request:
```
GET http://localhost:8080/api/students/1/full-details
```

**Step 2: Backend sends complete student profile:**

```json
{
  "student": {
    "id": 1,
    "firstName": "John",
    "fatherName": "Smith",
    "grandfatherName": "Johnson",
    "christianName": "Yohannes",
    "birthYear": "2010",
    "mobile": "+251911234567",
    "address": "Addis Ababa",
    "category": "A",
    "imageurl": "https://example.com/john.jpg",
    "createdAt": "2024-01-15",
    "formDate": "2024-01-15"
  },
  "courseProgress": [
    {
      "id": 1,
      "courseId": 1,
      "studentId": 1,
      "courseName": "Math 101",
      "completed": false,
      "completionDate": null,
      "enrollmentDate": "2024-01-15",
      "progressPercentage": 65
    },
    {
      "id": 2,
      "courseId": 2,
      "studentId": 1,
      "courseName": "English 101",
      "completed": false,
      "completionDate": null,
      "enrollmentDate": "2024-01-15",
      "progressPercentage": 45
    },
    {
      "id": 3,
      "courseId": 3,
      "studentId": 1,
      "courseName": "Science 101",
      "completed": false,
      "completionDate": null,
      "enrollmentDate": "2024-02-01",
      "progressPercentage": 0
    }
  ]
}
```

**What frontend displays:**
- Shows all student info from "student" object
- Shows enrolled courses from "courseProgress" array
- Calculates age from birthYear
- Shows progress percentage for each course

---

## 📱 Page 4: ATTENDANCE TRACKING PAGE

### What the User Sees
```
┌────────────────────────────────────────────────────────┐
│ < Back  Attendance Tracking              [Today] [Date]│
├────────────────────────────────────────────────────────┤
│                                                        │
│  📅 Mark Attendance - Today (15 Jan 2024)              │
│                                                        │
│  Search: [____________________]  [Show All]            │
│                                                        │
│  ┌────────────────────────────────────────────────────┤
│  │ ✓ John Smith         ✓ Mark Present                 │
│  │ ✓ Abebe Kebede       ✓ Mark Present                 │
│  │ ✗ Almaz Tadesse     ✗ Mark Absent                  │
│  │   Sara Ahmed         - Not Marked Yet               │
│  │ ✓ Dawit Tekle        ✓ Mark Present                 │
│  │                                                    │
│  │ ...                                                │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  Summary for today:                                    │
│  Present: 12/15  |  Absent: 2/15  |  Pending: 1/15   │
│                                                        │
│  [Save Attendance] [View History]                      │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### What Happens When User Marks Attendance

**User clicks "Mark Present" for John Smith (id = 1)**

Frontend sends to backend:
```
POST http://localhost:8080/api/attendance/1?present=true
```

Backend receives and saves:
```json
{
  "studentId": 1,
  "present": true,
  "date": "2024-01-15"
}
```

Backend responds with what was saved:
```json
{
  "id": 456,
  "studentId": 1,
  "studentName": "John Smith",
  "present": true,
  "date": "2024-01-15"
}
```

Frontend shows confirmation: ✓ **John Smith marked as present**

---

### Getting Attendance Summary

**User views attendance for John Smith (id = 1)**

Frontend sends:
```
GET http://localhost:8080/api/attendance/student/1/summary
```

Backend sends back:
```json
{
  "studentId": 1,
  "totalSessions": 45,
  "presentSessions": 42,
  "absentSessions": 3,
  "attendancePercentage": 93.3
}
```

Frontend displays:
```
📊 ATTENDANCE SUMMARY FOR JOHN SMITH

Total Sessions Attended:     45
Present:                     42 (93.3%)
Absent:                      3 (6.7%)
Attendance Rate:             ███████████░ 93.3%
```

---

### Viewing Attendance History (Date Range)

**User wants to see attendance from Jan 1 - Jan 15**

Frontend sends:
```
GET http://localhost:8080/api/attendance/student/1/date-range?startDate=2024-01-01&endDate=2024-01-15
```

Backend sends all records in that range:
```json
{
  "studentId": 1,
  "dateRange": {
    "start": "2024-01-01",
    "end": "2024-01-15"
  },
  "attendanceRecords": [
    {
      "date": "2024-01-01",
      "present": true,
      "status": "Present"
    },
    {
      "date": "2024-01-02",
      "present": true,
      "status": "Present"
    },
    {
      "date": "2024-01-03",
      "present": false,
      "status": "Absent"
    },
    {
      "date": "2024-01-04",
      "present": true,
      "status": "Present"
    },
    {
      "date": "2024-01-05",
      "present": true,
      "status": "Present"
    }
  ]
}
```

Frontend shows table:
```
Date          | Status  | Notes
-----------   +---------+--------
Jan 1, 2024   | Present | ✓
Jan 2, 2024   | Present | ✓
Jan 3, 2024   | Absent  | ✗
Jan 4, 2024   | Present | ✓
Jan 5, 2024   | Present | ✓
...
```

---

## 📱 Page 5: CHANGE PASSWORD PAGE

### What the User Sees
```
┌────────────────────────────────────────────────────────┐
│ Settings                                     [← Back]   │
├────────────────────────────────────────────────────────┤
│                                                        │
│  🔐 CHANGE PASSWORD                                    │
│                                                        │
│  For security, please change your password             │
│  regularly. Use a strong password with                 │
│  uppercase, lowercase, numbers, and symbols.           │
│                                                        │
│  ┌────────────────────────────────────────────────────┤
│  │ Current Password                                   │
│  │ [_____________________]                            │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  ┌────────────────────────────────────────────────────┤
│  │ New Password                                       │
│  │ [_____________________]                            │
│  │ Password strength: ███████░░░ Strong               │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  ┌────────────────────────────────────────────────────┤
│  │ Confirm New Password                               │
│  │ [_____________________]                            │
│  └────────────────────────────────────────────────────┘
│                                                        │
│  ⚠️ Requirements:                                      │
│  □ At least 8 characters                              │
│  ✓ Contains uppercase letter                          │
│  ✓ Contains number                                    │
│  □ Contains special character                         │
│                                                        │
│  [Save Password]  [Cancel]                            │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### Step-by-Step: Changing Password

**Step 1: User fills in form**
```
Current Password:      MyPassword123!
New Password:          NewPassword456!
Confirm Password:      NewPassword456!
```

**Step 2: User clicks "Save Password"**

Frontend validates:
- ✓ Current password filled
- ✓ New password is at least 6 characters
- ✓ New password = Confirm password

Frontend sends to backend:
```json
{
  "currentPassword": "MyPassword123!",
  "newPassword": "NewPassword456!",
  "confirmPassword": "NewPassword456!"
}
```

**Step 3: Backend processes**

Backend does:
1. Checks if user is logged in ✓
2. Verifies current password matches stored password ✓
3. Hashes new password securely ✓
4. Updates database ✓
5. Sends response

**Step 4: Success Response**

```json
{
  "message": "Password changed successfully",
  "success": true
}
```

Frontend shows:
```
✅ SUCCESS!
Your password has been changed successfully.
For security, you will be logged out.
Redirecting to login page...
```

**Step 5: Error Scenarios**

**If current password is wrong:**
```json
{
  "message": "Current password is incorrect",
  "success": false
}
```

Frontend shows:
```
❌ ERROR
Current password is incorrect.
Please try again.
```

**If new passwords don't match:**
```json
{
  "message": "Passwords do not match",
  "success": false
}
```

Frontend shows:
```
❌ ERROR
New password and confirm password do not match.
Please check and try again.
```

**If password too short:**
```json
{
  "message": "Password must be at least 6 characters",
  "success": false
}
```

---

## 📊 COMPLETE DATA FLOW MAP

### User Journey: Login → View Student → Mark Attendance → Change Password

```
START: User Opens App
  ↓
  ├─→ [LOGIN PAGE]
  │   User: types username & password
  │   ↓
  │   Frontend: POST /api/admin/login
  │   ↓
  │   Backend: Validates credentials
  │   ↓
  │   Backend: Returns {message: "...", username: "..."}
  │   ↓
  │   Frontend: Stores session, shows DASHBOARD
  │
  ├─→ [DASHBOARD PAGE]
  │   Frontend: GET /api/students
  │   ↓
  │   Backend: Returns [{id: 1, name: "John", ...}, ...]
  │   ↓
  │   Frontend: Shows list of students
  │   User: Clicks "View Details" on John
  │   ↓
  │
  ├─→ [STUDENT DETAILS PAGE]
  │   Frontend: GET /api/students/1/full-details
  │   ↓
  │   Backend: Returns {student: {...}, courseProgress: [...]}
  │   ↓
  │   Frontend: Shows personal info + courses + attendance
  │   User: Clicks "View Attendance"
  │   ↓
  │
  ├─→ [ATTENDANCE PAGE]
  │   Frontend: GET /api/attendance/student/1/summary
  │   ↓
  │   Backend: Calculates and returns:
  │            {totalSessions: 45, presentSessions: 42, ...}
  │   ↓
  │   Frontend: Shows 93.3% attendance rate
  │   ↓
  │   User: Marks John as "Present" today
  │   ↓
  │   Frontend: POST /api/attendance/1?present=true
  │   ↓
  │   Backend: Saves attendance record
  │   ↓
  │   Backend: Returns {id: 456, studentId: 1, present: true, ...}
  │   ↓
  │   Frontend: Shows confirmation message
  │   ↓
  │
  ├─→ [USER SETTINGS]
  │   User: Clicks "Change Password"
  │   ↓
  │   [CHANGE PASSWORD PAGE]
  │   User: Fills form with old & new password
  │   ↓
  │   Frontend: Validates matching passwords
  │   ↓
  │   Frontend: POST /api/admin/change-password
  │   ↓
  │   Backend: Verifies old password, hashes new one
  │   ↓
  │   Backend: Returns {message: "...", success: true}
  │   ↓
  │   Frontend: Shows success, redirects to login
  │   ↓
END: User Re-Login with New Password
```

---

## 🔄 Request-Response Examples

### EXAMPLE 1: Get All Students

**What the Frontend Code Looks Like:**
```javascript
// The frontend code to get all students
fetch('http://localhost:8080/api/students', {
  method: 'GET',
  headers: {
    'Content-Type': 'application/json'
  }
})
.then(response => response.json())
.then(data => {
  // data contains array of students
  console.log('Students:', data);
})
```

**What Frontend Sends (Request):**
```
GET /api/students HTTP/1.1
Host: localhost:8080
Content-Type: application/json
```

**What Backend Receives:**
```
Request received for: GET /api/students
Processing...
```

**What Backend Sends Back (Response):**
```json
[
  {
    "id": 1,
    "firstName": "John",
    "fatherName": "Smith",
    "grandfatherName": "Johnson",
    "christianName": "Yohannes",
    "birthYear": "2010",
    "mobile": "+251911234567",
    "address": "Addis Ababa",
    "category": "A",
    "imageurl": "https://example.com/john.jpg",
    "createdAt": "2024-01-15T10:30:00",
    "formDate": "2024-01-15T10:30:00"
  },
  {
    "id": 2,
    "firstName": "Abebe",
    "fatherName": "Kebede",
    "grandfatherName": "Desta",
    "christianName": "Amanuel",
    "birthYear": "2012",
    "mobile": "+251922345678",
    "address": "Addis Ababa",
    "category": "A",
    "imageurl": "https://example.com/abebe.jpg",
    "createdAt": "2024-01-16T14:20:00",
    "formDate": "2024-01-16T14:20:00"
  }
]
```

**What Frontend Displays:**
```
✅ Students List

1. John Smith Johnson (Age: 14)
   - Phone: +251911234567
   - Category: A
   - Status: Active

2. Abebe Kebede Desta (Age: 12)
   - Phone: +251922345678
   - Category: A
   - Status: Active
```

---

### EXAMPLE 2: Mark Attendance

**What the User Does:**
1. Opens Student Details page
2. Sees "Mark as Present" button
3. Clicks it

**Frontend Code:**
```javascript
function markStudentPresent(studentId) {
  fetch(`http://localhost:8080/api/attendance/${studentId}?present=true`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    }
  })
  .then(response => response.json())
  .then(data => {
    // data contains the saved attendance record
    alert(`✓ ${data.studentName} marked as present!`);
  })
}

// User clicks button
markStudentPresent(1);
```

**What Frontend Sends (Request):**
```
POST /api/attendance/1?present=true HTTP/1.1
Host: localhost:8080
Content-Type: application/json
```

**What Backend Receives:**
```
Request: POST /api/attendance/1
Parameter: present = true
Processing...
- Found Student with ID: 1
- Creating Attendance record
- Date: 2024-01-15
- Status: Present
```

**What Backend Sends Back (Response):**
```json
{
  "id": 456,
  "studentId": 1,
  "studentName": "John Smith",
  "present": true,
  "date": "2024-01-15"
}
```

**What Frontend Displays:**
```
✅ SUCCESS!

John Smith marked as PRESENT for 2024-01-15
Time: 10:30 AM
```

---

### EXAMPLE 3: Get Attendance Summary

**What the User Does:**
1. Clicks on "Attendance" tab on student details
2. Frontend automatically fetches attendance data

**Frontend Code:**
```javascript
async function getAttendanceSummary(studentId) {
  const response = await fetch(
    `http://localhost:8080/api/attendance/student/${studentId}/summary`
  );
  const summary = await response.json();
  
  // Display the data
  displayAttendanceSummary(summary);
}

// When page loads
getAttendanceSummary(1);
```

**What Frontend Sends (Request):**
```
GET /api/attendance/student/1/summary HTTP/1.1
Host: localhost:8080
Content-Type: application/json
```

**What Backend Receives:**
```
Request: GET /api/attendance/student/1/summary
Processing...
- Finding all attendance records for student 1
- Calculating statistics
- Found 45 records
- Present: 42
- Absent: 3
- Percentage: 93.3%
```

**What Backend Sends Back (Response):**
```json
{
  "studentId": 1,
  "totalSessions": 45,
  "presentSessions": 42,
  "absentSessions": 3,
  "attendancePercentage": 93.3
}
```

**What Frontend Displays:**
```
📊 ATTENDANCE SUMMARY

┌─────────────────────────────────┐
│ Total Sessions:        45       │
│ Present:               42 ✓     │
│ Absent:                3 ✗      │
│ Attendance Rate:       93.3%    │
│ ███████████░░░░░░░░░░            │
└─────────────────────────────────┘

STATUS: EXCELLENT ATTENDANCE! 🎉
```

---

### EXAMPLE 4: Change Password

**What the User Does:**
1. Goes to Settings
2. Clicks "Change Password"
3. Fills in form:
   - Current: MyOldPass123
   - New: MyNewPass456
   - Confirm: MyNewPass456
4. Clicks "Save"

**Frontend Code:**
```javascript
async function changePassword(currentPassword, newPassword, confirmPassword) {
  // Validate before sending
  if (newPassword !== confirmPassword) {
    alert('❌ Passwords do not match!');
    return;
  }
  
  const response = await fetch(
    'http://localhost:8080/api/admin/change-password',
    {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        currentPassword: currentPassword,
        newPassword: newPassword,
        confirmPassword: confirmPassword
      })
    }
  );
  
  const result = await response.json();
  
  if (result.success) {
    alert('✓ Password changed! Logging out...');
    redirectToLogin();
  } else {
    alert('❌ Error: ' + result.message);
  }
}

// User clicks save
changePassword('MyOldPass123', 'MyNewPass456', 'MyNewPass456');
```

**What Frontend Sends (Request):**
```
POST /api/admin/change-password HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{
  "currentPassword": "MyOldPass123",
  "newPassword": "MyNewPass456",
  "confirmPassword": "MyNewPass456"
}
```

**What Backend Receives:**
```
Request: POST /api/admin/change-password
Body contains:
{
  currentPassword: "MyOldPass123",
  newPassword: "MyNewPass456",
  confirmPassword: "MyNewPass456"
}

Processing:
- Verify user is logged in ✓
- Verify currentPassword is at least 6 chars ✓
- Verify newPassword is at least 6 chars ✓
- Verify newPassword == confirmPassword ✓
- Update database with new password
```

**What Backend Sends Back (Response) - SUCCESS:**
```json
{
  "message": "Password changed successfully",
  "success": true
}
```

**What Backend Sends Back (Response) - ERROR:**
```json
{
  "message": "Password must be at least 6 characters",
  "success": false
}
```

**What Frontend Displays - SUCCESS:**
```
✅ SUCCESS!

🔐 Your password has been changed successfully.

Your session will end for security.
Redirecting to login page in 3 seconds...
```

**What Frontend Displays - ERROR:**
```
❌ ERROR!

Password must be at least 6 characters.

Please enter a longer password and try again.
```

---

## 🎯 QUICK REFERENCE: UI ↔ API Mapping

| Page | User Action | Frontend Sends | Backend Receives | Backend Sends | Frontend Shows |
|------|-------------|---|---|---|---|
| **Login** | Types username & password, clicks Login | `POST /api/admin/login` with username & password | JSON with username & password | `{message: "...", username: "..."}` | Dashboard or Error |
| **Dashboard** | Page loads | `GET /api/students` | Request for all students | `[{id, name, ...}, ...]` | List of students |
| **Student Details** | Clicks student | `GET /api/students/1/full-details` | Request for student 1 details | `{student: {...}, courseProgress: [...]}` | Personal info + courses |
| **Attendance** | Views attendance | `GET /api/attendance/student/1/summary` | Request for student 1 attendance | `{totalSessions, presentSessions, ...}` | 93.3% attendance rate |
| **Mark Attendance** | Marks present | `POST /api/attendance/1?present=true` | Save attendance for student 1 | `{id, studentId, present, date}` | ✓ Confirmation |
| **Change Password** | Fills form, clicks save | `POST /api/admin/change-password` with passwords | Old & new password | `{message: "...", success: true/false}` | Success or Error |

---

## 📝 Important Notes for Frontend Developers

### 1. **What is JSON?**
JSON is text data formatted like a list of items with names and values:
```json
{
  "name": "John",
  "age": 14,
  "city": "Addis Ababa"
}
```

### 2. **Request vs Response**
- **Request**: What YOU send to the backend (e.g., username & password)
- **Response**: What the backend sends BACK to you (e.g., success/error message)

### 3. **HTTP Methods Used**
- `GET` = Asking for data (e.g., "Give me all students")
- `POST` = Sending data to save (e.g., "Save this attendance record")
- `PUT` = Updating existing data (e.g., "Update student profile")

### 4. **Status Codes**
- `200 OK` = Success! ✓
- `201 Created` = New item created successfully ✓
- `400 Bad Request` = Something wrong with your data ✗
- `401 Unauthorized` = Not logged in ✗
- `404 Not Found` = Item doesn't exist ✗
- `500 Server Error` = Backend problem ✗

### 5. **Error Handling Examples**

When backend sends error:
```json
{
  "message": "Invalid credentials",
  "success": false
}
```

Frontend should:
```javascript
if (response.success === false) {
  showErrorMessage(response.message); // "Invalid credentials"
} else {
  showSuccessMessage(); // "Login successful"
}
```

---

**Start building with this guide! Every page, every action, and every data flow is clearly explained.** 🚀
