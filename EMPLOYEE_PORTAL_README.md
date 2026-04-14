# Employee Portal - OTP Login & Attendance System

## Overview

The Employee Portal is a secure system that allows employees to access their dashboard through OTP (One-Time Password) verification. It provides attendance tracking with a clean, intuitive interface.

## Features

✅ **OTP-Based Authentication**
- Employees login using registered phone number or email
- Secure 6-digit OTP verification
- 5-minute OTP validity window
- Resend OTP functionality with 30-second cooldown
- 3 attempt limit with security measures

✅ **Employee Dashboard**
- View personal employee information (name, designation, department, etc.)
- Real-time attendance statistics
- Month-wise attendance tracking
- Beautiful statistics cards showing:
  - Total Present days
  - Total Absent days
  - Total Holidays/Leave
  - Attendance percentage

✅ **Attendance Management**
- Mark attendance as: Present, Absent, Leave
- Automatic weekend exclusion (Saturday & Sunday)
- Month-wise navigation with Previous/Next buttons
- One-click "Mark All Present" for current month
- Clear attendance data with confirmation
- Visual status badges with color coding
- Today's attendance highlighted for quick identification
- Only past and current dates are available for marking

✅ **Data Persistence**
- All attendance records stored in browser's localStorage
- Employee data persists across sessions
- Session-based authentication

## How to Access

### Step 1: Go to Employee Portal Login
- Visit the main website (index.html)
- Click on **"Employee Portal"** button in the navigation menu
- Or directly go to: `emp-otp-login.html`

### Step 2: Request OTP
1. Enter your registered **Phone Number** or **Email Address**
2. Click **"Send OTP"** button
3. Demo employees available for testing:
   - **John Doe** - 9876543210 | john@techminds.com
   - **Jane Smith** - 9123456789 | jane@techminds.com
   - **Rajesh Kumar** - 8999888777 | rajesh@techminds.com
   - **Priya Sharma** - 9234567890 | priya@techminds.com

### Step 3: Verify OTP
1. Once OTP is sent, you'll be redirected to OTP verification page
2. Enter the 6-digit OTP in the input boxes
3. Demo OTP will be shown on screen for testing purposes
4. Timer shows remaining time (5 minutes)
5. Click **"Verify OTP"** to proceed
6. Can resend OTP if needed (30-second cooldown)

### Step 4: Access Dashboard
- After successful verification, you'll be logged into the Employee Dashboard
- View your profile and attendance information
- Mark your daily attendance

## Dashboard Features

### Profile Card
Shows employee details:
- Full Name
- Designation
- Email Address
- Phone Number
- Department
- Join Date

### Statistics Cards
Quick glance at attendance metrics:
- **Total Present**: Number of days marked as present
- **Total Absent**: Number of days marked as absent
- **Holidays**: Leave/Holiday count
- **Attendance %**: Calculated as (Present Days / Total Working Days) × 100

### Attendance Table
- **Date**: Calendar date in DD Mon YYYY format
- **Day**: Day of the week (Mon, Tue, etc.)
- **Status**: Current attendance status with color-coding
  - 🟢 **Present** (Green)
  - 🔴 **Absent** (Red)
  - 🟡 **Leave** (Yellow)
  - ⚪ **Weekend** (Grayed out)
  - 🔵 **Not Marked** (Neutral)
- **Action**: Buttons to mark attendance

### Mark Attendance
Three quick options to mark attendance:
1. **Present Button** - Mark as present
2. **Absent Button** - Mark as absent
3. **Leave Button** - Mark as leave/holiday

### Quick Actions
- **Mark All Present** - Marks all working days in the month as present
- **Clear** - Removes all attendance records with confirmation
- **Previous/Next Buttons** - Navigate between months

## Attendance Rules

✅ **Automatic Weekend Exclusion**
- Saturdays and Sundays are automatically excluded from working days
- Weekends show as "Weekend" status and don't affect attendance percentage
- Only weekdays (Mon-Fri) count towards attendance calculation

✅ **Date Restrictions**
- Can mark attendance for today and past dates within the current month
- Future dates are locked and cannot be marked
- Once marked, attendance can be updated by marking again

✅ **Attendance Calculation**
```
Attendance % = (Total Present Days / Total Working Days) × 100

Where:
- Total Working Days = All weekdays (Mon-Fri) from 1st to today
- Weekends are excluded from calculation
```

## Demo Employees

Four demo employees are pre-loaded for testing:

| Name | Phone | Email | Designation | Department |
|------|-------|-------|-------------|-----------|
| John Doe | 9876543210 | john@techminds.com | Senior Developer | Engineering |
| Jane Smith | 9123456789 | jane@techminds.com | UI/UX Designer | Design |
| Rajesh Kumar | 8999888777 | rajesh@techminds.com | Data Analyst | Analytics |
| Priya Sharma | 9234567890 | priya@techminds.com | Backend Developer | Engineering |

## Technical Details

### File Structure
```
public/
├── emp-otp-login.html        # Employee login page
├── emp-otp-verify.html       # OTP verification page
├── emp-dashboard.html        # Main attendance dashboard
└── index.html               # Updated with portal link
```

### Data Storage
- **SessionStorage**: Temporary OTP and employee data during authentication
- **LocalStorage**: Persistent attendance records per employee
- Storage key format: `attendance_{employeeId}`

### Security Features
- OTP time limit: 5 minutes
- 3 attempt limit per OTP
- Resend cooldown: 30 seconds
- Session-based authentication
- Auto-logout on page refresh if not authenticated

## Navigation

- **Logo/Home** - Returns to main website
- **Logout Button** - Logs out and returns to OTP login page
- **Back Links** - Available on login and verification pages

## Browser Compatibility

✅ Works on all modern browsers:
- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Responsive Design

✅ Fully responsive layout:
- Desktop (1920px+)
- Tablet (768px - 1919px)
- Mobile (< 768px)
- Optimized touch controls for mobile

## Color Scheme

- **Primary**: #667eea (Purple-Blue)
- **Primary Dark**: #764ba2 (Deeper Purple)
- **Success**: #10b981 (Green)
- **Danger**: #ef4444 (Red)
- **Warning**: #f59e0b (Amber)

## Future Enhancements

Potential features to add:
- Backend API integration for real OTP via SMS/Email
- Role-based access control (different roles for different employees)
- Leave request system
- Salary slip viewing
- Payroll history
- Performance metrics
- PDF export of attendance records
- Biometric/fingerprint authentication
- Real-time notifications
- Admin approval workflow for leave

## Troubleshooting

### "Employee not found" error
- Check that phone number or email is correct
- Ensure you're using a demo employee credential
- Try a different demo employee

### "OTP expired" error
- Request a new OTP (5-minute limit per OTP)
- You'll be redirected to login page
- After 10 minutes of inactivity, session expires

### Attendance not saving
- Check browser's localStorage is not disabled
- Clear browser cache and try again
- Ensure you're not in private/incognito mode

### Lost attendance data
- Attendance is stored in localStorage per device
- Switching browsers or devices will show no data
- Data persists until browser cache is cleared

---

**Version**: 1.0  
**Last Updated**: 2026  
**Author**: Tech Minds IT
