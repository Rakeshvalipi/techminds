# 📱 OTP Mobile Number Reference Guide

## 🎯 How OTP Phone Number Works

When an employee logs in with their username:
```
Username entered → System finds employee in database → 
Gets their registered phone number → Generates OTP → 
Sends OTP to that phone number
```

---

## 📞 Employee Phone Numbers (OTP Delivery Address)

### Complete Employee Database with Phones

| # | Username | Password | Mobile Number | Name | Will Send OTP To |
|---|----------|----------|---|------|---|
| 1 | john_doe | password123 | **9876543210** | John Doe | 9876543210 |
| 2 | jane_smith | password123 | **9123456789** | Jane Smith | 9123456789 |
| 3 | rajesh_kumar | password123 | **8999888777** | Rajesh Kumar | 8999888777 |
| 4 | priya_sharma | password123 | **9234567890** | Priya Sharma | 9234567890 |

---

## 📋 Phone Number List (Copy & Paste Ready)

### John Doe
```
Username:     john_doe
Password:     password123
Mobile:       9876543210  ← OTP sent here
Display:      9876XXXX    (masked for security)
```

### Jane Smith
```
Username:     jane_smith
Password:     password123
Mobile:       9123456789  ← OTP sent here
Display:      9123XXXX    (masked for security)
```

### Rajesh Kumar
```
Username:     rajesh_kumar
Password:     password123
Mobile:       8999888777  ← OTP sent here
Display:      8999XXXX    (masked for security)
```

### Priya Sharma
```
Username:     priya_sharma
Password:     password123
Mobile:       9234567890  ← OTP sent here
Display:      9234XXXX    (masked for security)
```

---

## 🔄 OTP Sending Flow

```
STEP 1: Employee enters username
        └─► john_doe

STEP 2: System searches database
        └─► Found: John Doe

STEP 3: Get registered phone
        └─► Phone: 9876543210

STEP 4: Employee enters password
        └─► password123

STEP 5: Validate password
        └─► ✅ Match!

STEP 6: Generate OTP
        └─► 6-digit: 456789

STEP 7: Send to phone
        └─► Send OTP "456789" to 9876543210

STEP 8: Mask phone in UI
        └─► Display: "OTP sent to 9876XXXX"

STEP 9: Show message
        └─► ✅ OTP sent to 9876XXXX. (Demo: 456789)

STEP 10: Redirect
        └─► Go to OTP verification page
```

---

## 🧑‍💼 Employee Records (Complete Details)

### Employee 1: John Doe

```javascript
{
    id: 1,
    username: 'john_doe',              // ← Use to login
    password: 'password123',           // ← Use to login
    name: 'John Doe',
    email: 'john@techminds.com',
    phone: '9876543210',               // ← OTP sent here!
    designation: 'Senior Developer',
    department: 'Engineering',
    joinDate: '2023-01-15',
    course: 'Web Development'
}
```

### Employee 2: Jane Smith

```javascript
{
    id: 2,
    username: 'jane_smith',            // ← Use to login
    password: 'password123',           // ← Use to login
    name: 'Jane Smith',
    email: 'jane@techminds.com',
    phone: '9123456789',               // ← OTP sent here!
    designation: 'UI/UX Designer',
    department: 'Design',
    joinDate: '2023-03-20',
    course: 'Digital Marketing'
}
```

### Employee 3: Rajesh Kumar

```javascript
{
    id: 3,
    username: 'rajesh_kumar',          // ← Use to login
    password: 'password123',           // ← Use to login
    name: 'Rajesh Kumar',
    email: 'rajesh@techminds.com',
    phone: '8999888777',               // ← OTP sent here!
    designation: 'Data Analyst',
    department: 'Analytics',
    joinDate: '2023-05-10',
    course: 'Data Analyst'
}
```

### Employee 4: Priya Sharma

```javascript
{
    id: 4,
    username: 'priya_sharma',          // ← Use to login
    password: 'password123',           // ← Use to login
    name: 'Priya Sharma',
    email: 'priya@techminds.com',
    phone: '9234567890',               // ← OTP sent here!
    designation: 'Backend Developer',
    department: 'Engineering',
    joinDate: '2023-02-01',
    course: 'Python Development'
}
```

---

## 🔐 Phone Number in Code

In `emp-otp-login.html`, the system works like this:

```javascript
// 1. Employee database with phone numbers
const employees = [
    {
        id: 1,
        username: 'john_doe',
        password: 'password123',
        phone: '9876543210',    // ← This phone gets the OTP
        name: 'John Doe',
        // ... other fields
    },
    // ... more employees
];

// 2. When employee logs in:
function handleLogin(e) {
    const username = document.getElementById('username').value;  // john_doe
    
    // 3. Find employee by username
    const employee = findEmployeeByUsername(username);           // Finds John Doe
    
    // 4. Get their phone
    const phone = employee.phone;                                // 9876543210
    
    // 5. Generate OTP
    const otp = generateOTP();                                   // 456789
    
    // 6. SEND TO THIS PHONE NUMBER: 9876543210
    // In demo: SMS API would be called here
    // In production: Twilio, AWS SNS, etc. sends SMS to 9876543210
    
    // 7. Show masked number
    const maskedPhone = phone.slice(0, -4) + 'XXXX';            // 9876XXXX
    showSuccess(`✅ OTP sent to ${maskedPhone}. (Demo: ${otp})`);
}
```

---

## 📱 Real SMS Scenario (Production)

### Current (Demo)
```
Login → OTP Generated → Shown in Browser
(No real SMS sent - for demo testing)
```

### Production Implementation
```
Login → OTP Generated → Send SMS to 9876543210 → Employee receives SMS
                             ↓
                    Twilio/AWS SNS API
                    Phone: 9876543210
                    Message: "Your OTP is: 456789"
```

---

## 🎯 Test Scenario

### Test with John Doe:

```
STEP 1: Go to login page
        └─► emp-otp-login.html

STEP 2: Enter username
        └─► john_doe

STEP 3: Enter password
        └─► password123

STEP 4: Click "Login & Send OTP"
        └─► System processes:
            • Finds John Doe in database
            • Gets his phone: 9876543210
            • Generates OTP: 456789
            • "Sends" to 9876543210
            • Shows message

STEP 5: See message
        └─► ✅ OTP sent to 9876XXXX. (Demo: 456789)
               (9876XXXX is masked version of 9876543210)

STEP 6: Go to verification
        └─► Enter: 456789
            Click: Verify
            Result: ✅ Dashboard access!
```

---

## 🔍 Phone Number Matching

### How System Knows Which Phone to Use:

```
Username Input: jane_smith
           ↓
Search Database
           ↓
Found Employee:
    username: 'jane_smith'
    phone: '9123456789'     ← This is the phone!
           ↓
OTP will be sent to: 9123456789
Message will show: "OTP sent to 9123XXXX"
```

---

## 📞 All Phone Numbers at a Glance

```
john_doe        → 9876543210
jane_smith      → 9123456789
rajesh_kumar    → 8999888777
priya_sharma    → 9234567890
```

---

## ✅ Phone Number Verification Checklist

- [x] Each employee has unique phone number
- [x] Phone number stored in employee database
- [x] OTP generated for that phone number
- [x] Phone number masked in UI (9876XXXX)
- [x] Full phone used for OTP delivery
- [x] Demo shows which phone will receive OTP
- [x] System knows phone when username entered

---

## 🚀 How to Use

### To get OTP sent to a specific phone:

1. **Identify which phone you want:**
   - John Doe: 9876543210
   - Jane Smith: 9123456789
   - Rajesh Kumar: 8999888777
   - Priya Sharma: 9234567890

2. **Use that person's username:**
   - Phone 9876543210? → Username: john_doe
   - Phone 9123456789? → Username: jane_smith
   - Phone 8999888777? → Username: rajesh_kumar
   - Phone 9234567890? → Username: priya_sharma

3. **Login with correct credentials:**
   ```
   Username: john_doe
   Password: password123
   ```

4. **OTP sends to their phone automatically**

---

## 💾 Where Phone Numbers are Stored

**In Code:**
```
File: emp-otp-login.html
Location: JavaScript section
Variable: employees array
Field: phone
```

**In Browser:**
```
After login:
- sessionStorage.pendingEmployee contains phone
- Mobile used for OTP delivery
```

**In Display:**
```
UI shows: "OTP sent to 9876XXXX"
(Last 4 digits of phone masked for security)
```

---

## 🎓 Understanding the Connection

```
USERNAME ←→ PHONE NUMBER

john_doe ←→ 9876543210
           └─► OTP sent here when john_doe logs in

jane_smith ←→ 9123456789
             └─► OTP sent here when jane_smith logs in

rajesh_kumar ←→ 8999888777
               └─► OTP sent here when rajesh_kumar logs in

priya_sharma ←→ 9234567890
               └─► OTP sent here when priya_sharma logs in
```

---

## 📌 Important Notes

1. **Each username has ONE phone number** - same phone always gets OTP
2. **Phone is registered with employee** - can't change via UI in demo
3. **OTP goes to THAT phone** - no other phone gets it
4. **Masked in display** - 9876XXXX (not full number)
5. **Full number used internally** - system knows complete phone
6. **Demo shows the phone** - for testing purposes only

---

## 🔗 Quick Reference

```
john_doe      + password123 = OTP to 9876543210
jane_smith    + password123 = OTP to 9123456789
rajesh_kumar  + password123 = OTP to 8999888777
priya_sharma  + password123 = OTP to 9234567890
```

---

**Status**: ✅ Clarified  
**All Phones**: Listed above  
**Production**: Connect to SMS API (Twilio, AWS SNS)  
