# 🔐 Admin Login Credentials

## Available Admin Accounts

Your system already has several admin accounts ready to use:

### Primary Admin Account
```
Email:    admin@gmail.com
Password: password
Role:     ADMIN
Name:     Admin
```

### Additional Admin Accounts
```
Email:    rezvi@gmail.com
Password: password
Role:     ADMIN
Name:     Rezvi

Email:    admin2342@gmail.com
Password: password
Role:     ADMIN
Name:     Mostofa Rezvi

Email:    adminsadsada@gmail.com
Password: password
Role:     ADMIN
Name:     dfgds
```

---

## 📝 How to Create a New Admin Account

If you want to create additional admin accounts, you can:

### Option 1: Use the Registration Form (Frontend)
1. Go to: `http://localhost:4200/register`
2. Fill in the registration form
3. System creates a PATIENT by default
4. Contact database admin to change role to ADMIN

### Option 2: Add Directly to Database (MySQL)

Run this SQL command to add a new admin:

```sql
INSERT INTO users (address, age, cell, email, gender, name, password, role) 
VALUES ('City', 25, 1234567890, 'neweadmin@gmail.com', 'Male', 'New Admin', 
'$2a$12$RZPNlMTk4yH8BngDSMoQGudJpqQt.rlbh2xPHPv3mPV2Njg.vcA2a', 'ADMIN');
```

**Note**: The password hash is pre-set to "password". The password column is already hashed using BCrypt.

---

## 🚀 How to Log In

1. Open browser: `http://localhost:4200`
2. Click "Login" (if on home page)
3. Enter admin email and password:
   - **Email**: admin@gmail.com
   - **Password**: password
4. Click "Login"
5. You'll be redirected to the welcome/dashboard page

---

## ✅ After Logging In

Once logged in as admin, you'll see:
- ✅ Admin Dashboard in the sidebar
- ✅ Appointment menu with "View All Appointments" (NEW!)
- ✅ User management
- ✅ Department management
- ✅ Other admin features

---

## 🎯 Access the Admin Appointments Window

1. Log in with admin credentials (above)
2. Look at the **left sidebar**
3. Find **"Appointment"** menu
4. Click to expand submenu
5. Click **"View All Appointments"** (new feature)
6. Or go directly to: `http://localhost:4200/admin-appointments`

---

## 🔑 Password Information

All pre-existing admin accounts use the same password:
```
Password: password
```

These are hashed as:
```
$2a$12$RZPNlMTk4yH8BngDSMoQGudJpqQt.rlbh2xPHPv3mPV2Njg.vcA2a
```

---

## 📋 Admin Account Details

| Email | Password | Name | Status |
|-------|----------|------|--------|
| admin@gmail.com | password | Admin | ✅ Working |
| rezvi@gmail.com | password | Rezvi | ✅ Working |
| admin2342@gmail.com | password | Mostofa Rezvi | ✅ Working |
| adminsadsada@gmail.com | password | dfgds | ✅ Working |

---

## ⚠️ Important Notes

- Backend Spring Boot server must be running on `http://localhost:8080`
- Database (MySQL) must be running
- Angular frontend must be running on `http://localhost:4200`
- Passwords are case-sensitive
- Email addresses are case-insensitive for login

---

## 🆘 Troubleshooting

### Login Fails
- Verify backend server is running
- Check email/password spelling
- Clear browser cache and try again
- Check browser console (F12) for error messages

### Can't See Admin Features
- Make sure you're logged in as ADMIN role (not patient/doctor)
- Check user role in database
- Clear cache and refresh page

### Admin Appointments Not Showing
- Make sure backend is running
- Verify database has appointment data
- Check if you have ADMIN role
- Try direct URL: `http://localhost:4200/admin-appointments`

---

## 💡 Pro Tips

1. **Quick Access**: Bookmark `http://localhost:4200/admin-appointments`
2. **First Time**: Log in with `admin@gmail.com` and explore
3. **Multiple Admins**: All 4 accounts have full admin access
4. **Custom Password**: Update in database for security

---

**Last Updated**: November 16, 2025
**Version**: 1.0
**Status**: Ready to Use
