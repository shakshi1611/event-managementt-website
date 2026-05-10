# 📅 College Event Management Website

A complete, beginner-friendly college event management system built with HTML, CSS, and JavaScript. No server required - everything runs locally using browser storage!

## 🎯 Features

### 🌐 **For Regular Users**
- Browse all college events by category (Tech, Sports, Cultural, Academic)
- View detailed event information
- Register for events
- Responsive mobile-friendly interface

### 👔 **For Event Heads**
- Create and manage events
- Edit event details anytime
- Delete events if needed
- View all their created events in a dashboard
- Automatic event head dashboard access

### 🔐 **For Super Admin (YOU)**
- View and manage ALL events (edit, delete, change status)
- Control event heads (approve, ban, deactivate)
- See all registered users
- View system statistics and overview
- Access login history
- Complete system control

---

## 🚀 How to Use

### **Step 1: Access the Website**
1. Open `index.html` in your web browser
2. The website will load with sample events

### **Step 2: Regular User (Anyone)**

**Login/Register as User:**
- Click "User Login" button
- Don't have account? Click "Register here"
- Fill in your details and register
- Login with your credentials
- Browse events and register for them

### **Step 3: Event Head (Create Events)**

**Register as Event Head:**
1. Click "Event Head Login" button
2. Click "Register here"
3. Fill in your details:
   - Full Name
   - Email
   - Department
   - Password
4. After registration, admin must approve you
5. Once approved, you can login to the Event Head Dashboard

**Event Head Dashboard Features:**
- **Dashboard Tab:** View your statistics (events created, registrations, etc.)
- **Create Event Tab:** 
  - Title, Category, Date, Time
  - Location, Description, Icon/Emoji
  - Click "Create Event"
- **My Events Tab:** 
  - View all your created events
  - Edit any event details
  - Delete events if needed
- **My Profile Tab:** View your account information

### **Step 4: Admin Dashboard (SUPER ADMIN - YOU ONLY)**

**Admin Login Credentials:**
```
Email: admin@college.com
Password: 123456
```

**How to Login as Admin:**
1. On home page, look for "Admin Dashboard" button (appears after other users login/out)
2. Or click the button in navbar after you've logged in once
3. Enter the credentials above
4. You'll access the complete admin dashboard

**Admin Dashboard Features:**

#### **Overview Tab:**
- View total statistics (events, active events, event heads, users)
- System status information
- Real-time updates

#### **All Events Management:**
- View ALL events in the system
- Edit any event (title, date, location, description, status)
- Delete any event
- Change event status (active/cancelled)

#### **Event Heads Management:**
- View all event heads applying or registered
- Filter by status (All, Active, Pending, Banned)
- Approve pending event head applications
- Deactivate or ban event heads
- Unban event heads
- See how many events each head created

#### **Users Management:**
- View all registered users
- Remove users if needed

#### **Login History:**
- Track who logged in and when
- Real-time activity monitoring

#### **Settings:**
- View admin information
- System information and version
- Reset all data option (use with caution!)

---

## 📁 File Structure

```
📦 College Event Management Website
├── index.html                 # Main home page
├── event-head.html           # Event head dashboard
├── admin-dashboard.html      # Admin control panel
├── styles.css                # All styling (responsive)
├── app.js                    # Core app logic & auth
├── event-head.js             # Event head dashboard logic
├── admin-dashboard.js        # Admin functions
└── README.md                 # This file
```

---

## 🔐 User Roles & Permissions

| Feature | Regular User | Event Head | Admin |
|---------|------------|-----------|-------|
| View Events | ✅ | ✅ | ✅ |
| Register for Events | ✅ | ✅ | ✅ |
| Create Events | ❌ | ✅ | ✅ |
| Edit Own Events | ❌ | ✅ | ❌ |
| Edit All Events | ❌ | ❌ | ✅ |
| Delete Own Events | ❌ | ✅ | ❌ |
| Delete All Events | ❌ | ❌ | ✅ |
| Manage Event Heads | ❌ | ❌ | ✅ |
| Ban Event Heads | ❌ | ❌ | ✅ |
| Manage Users | ❌ | ❌ | ✅ |
| View All Registrations | ❌ | Own Events | ✅ |

---

## 🎨 Event Categories

The system supports these event categories:
- **Tech** - Technical workshops, coding bootcamps, hackathons (💻)
- **Sports** - Sports tournaments, leagues, athletic events (🏀)
- **Cultural** - Fests, performances, cultural events (🎭)
- **Academic** - Seminars, olympiads, academic competitions (📐)

---

## 💾 Data Storage

All data is stored locally in your browser using **localStorage**:
- Events data
- User accounts and passwords
- Event Head accounts
- No server needed!

⚠️ **Note:** Data persists until you clear browser storage. Use the admin "Reset All Data" option to clear everything.

---

## 🎯 Sample Test Accounts

### Admin (Super Admin)
```
Email: admin@college.com
Password: 123456
```

### Sample Event Heads (after approval):
```
Email: tech.head@college.com
Email: sports.head@college.com
Email: cultural.head@college.com
Email: academic.head@college.com
(Create your own with password of your choice)
```

### Sample Events (Pre-loaded):
1. Web Development Bootcamp - Tech
2. Basketball Tournament - Sports
3. Cultural Fest 2024 - Cultural
4. Math Olympiad - Academic
5. AI Workshop - Tech
6. Football League - Sports

---

## 📱 Responsive Design

The website is fully responsive and works on:
- 📱 Mobile phones (360px+)
- 📱 Tablets (768px+)
- 💻 Desktops (1024px+)

Try resizing your browser or opening on phone to see responsive design in action!

---

## 🎯 Key Features Explained

### **Role-Based Access Control**
- Each user type (Regular, Event Head, Admin) has specific permissions
- Unauthorized access is blocked automatically
- Users redirected to appropriate pages

### **Event Management**
- Event heads can only edit/delete their own events
- Admin can edit/delete any event
- Regular users can only view events
- Event status tracking (Active/Cancelled)

### **Event Head Control**
- Admin can approve pending event heads
- Admin can ban event heads from creating events
- Admin can deactivate event heads temporarily
- Ban history tracking

### **Responsive Mobile Design**
- Hamburger menu on mobile
- Touch-friendly buttons and forms
- Optimized layouts for all screen sizes
- Fast loading with local storage

---

## 🔧 How to Customize

### **Change Admin Credentials** (in `app.js`):
```javascript
appState.admin = { 
    email: 'your-email@college.com', 
    password: 'your-password' 
}
```

### **Add More Event Categories** (in `index.html`):
Add more options in the filter buttons and select dropdown.

### **Change Color Scheme** (in `styles.css`):
Look for `:root` variables:
```css
--primary-color: #6366f1;  /* Change this */
--secondary-color: #ec4899;  /* Change this */
```

### **Add More Sample Events** (in `app.js`):
Update the `sampleEvents` array with more events.

---

## ⚠️ Important Notes

1. **Browser Storage Limit:** Don't add too many events (1000+ will be slow)
2. **No Backup:** Data is only in your browser. Clear cookies = lose data
3. **Single Admin:** Only one admin account (can't create new ones)
4. **Passwords:** Stored in plain text (for demo only - use hashing in production)

---

## 🚀 Future Enhancements

Possible additions for production:
- Real backend server (Node.js, Python, PHP)
- Database (MySQL, MongoDB)
- Email notifications
- Payment integration
- User profiles
- Event ratings/reviews
- Admin analytics/charts

---

## 📝 Event Head Approval Workflow

1. **Event Head Signs Up** → Status: "Pending"
2. **Admin Reviews** → Can approve or reject
3. **If Approved** → Status: "Active" → Can create events
4. **Admin Can Deactivate** → Anytime during lifecycle
5. **Admin Can Unban** → Restore access if banned

---

## 🎓 Learning Guide

This project is great for learning:
- HTML5 semantic elements
- CSS3 Grid & Flexbox
- JavaScript ES6+ features
- LocalStorage API
- Form handling
- Modal windows
- Responsive design
- User authentication basics

---

## 📧 Support

For questions or issues:
1. Check the code comments
2. Review the HTML structure
3. Check browser console for errors (F12)
4. Verify localStorage data (F12 → Application → LocalStorage)

---

## 📄 License

Free to use for educational and college purposes.

---

## 🎉 You're All Set!

1. Open `index.html` in your browser
2. Start by creating regular user account
3. Create event head account
4. Login as admin to manage everything
5. Explore all features!

**Happy Event Managing! 🎊**

---

## Quick Start Command

If you want to serve this locally:
```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (install http-server first)
npx http-server

# Then open: http://localhost:8000
```

**That's it! Enjoy your College Event Management System! 🚀**
