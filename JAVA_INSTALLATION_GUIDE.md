# 📥 How to Install Java - Step by Step Guide

## Option 1: Oracle Java (Recommended for Beginners)

### Step 1: Go to Oracle Website
1. Open your browser
2. Go to: https://www.oracle.com/java/technologies/downloads/
3. You should see the Java download page

### Step 2: Download Java
1. Look for **"Java 21"** or **"Java 17"** (latest versions)
2. Click on the download link
3. Scroll down to find **"Windows x64 Installer"**
4. Click to download (file will be ~180 MB)

### Step 3: Run the Installer
1. Find the downloaded file (usually in Downloads folder)
2. Double-click the `.exe` file
3. Click "Yes" when asked for permission

### Step 4: Follow Installation Wizard
1. Click "Next" on welcome screen
2. Accept the default installation path (usually `C:\Program Files\Java\`)
3. Click "Next" on each screen
4. **IMPORTANT**: When asked about "Install public JRE", keep it checked
5. Click "Install"
6. Wait for installation to complete
7. Click "Finish"

### Step 5: Verify Installation
1. Open Command Prompt (search for "cmd" in Windows)
2. Type:
   ```
   java -version
   ```
3. You should see something like:
   ```
   java version "21.0.1" 2023-10-17
   Java(TM) SE Runtime Environment (build 21.0.1+12-39)
   Java HotSpot(TM) 64-Bit Server VM (build 21.0.1+12-39, mixed mode, sharing)
   ```

✅ If you see this, Java is installed correctly!

---

## Option 2: OpenJDK (Free Alternative)

### Step 1: Go to OpenJDK Website
1. Open your browser
2. Go to: https://openjdk.java.net/ or https://adoptium.net/
3. Look for download options

### Step 2: Download OpenJDK
1. Find **"Windows x64"** version
2. Look for the latest LTS (Long Term Support) version
3. Click download (file will be ~180-200 MB)

### Step 3: Run the Installer
1. Find the downloaded `.exe` or `.msi` file
2. Double-click it
3. Click "Yes" for permissions

### Step 4: Follow Installer
1. Click "Next" through the wizard
2. Accept default locations
3. Make sure "Set JAVA_HOME variable" is checked
4. Click "Install"
5. Click "Finish" when done

### Step 5: Verify
1. Open Command Prompt
2. Type:
   ```
   java -version
   ```
3. Should show version information

---

## Option 3: Chocolatey (If You Have It)

If you have Chocolatey package manager installed:

1. Open Command Prompt as Administrator
2. Type:
   ```
   choco install openjdk
   ```
3. Type "Y" if asked to confirm
4. Wait for installation
5. Verify with:
   ```
   java -version
   ```

---

## ⚠️ Important After Installation

### Restart Your Terminal
After installing Java:
1. **Close** all Command Prompt windows
2. **Close** all PowerShell windows
3. **Close** VS Code completely
4. **Restart** your computer (or at least close all terminals)

This ensures the system recognizes Java in the PATH.

---

## 🚀 After Java is Installed

Once Java is installed and verified, start the backend:

1. **Open Command Prompt**
2. Navigate to the Spring Boot project:
   ```
   cd c:\Users\ajayk\Desktop\HospitalManagementSystem-Angular-SpringBoot-MySQL-main\projectSpringBoot
   ```
3. Start the backend:
   ```
   mvnw.cmd spring-boot:run
   ```
4. Wait for it to start (will say "Tomcat started on port 8080")
5. Backend is now running! ✅

---

## ✅ Verification Checklist

After installation, check all of these:

- [ ] Downloaded Java installer
- [ ] Ran the installer
- [ ] Completed installation wizard
- [ ] Restarted computer or terminals
- [ ] Opened new Command Prompt
- [ ] Typed `java -version` and saw version info
- [ ] Can navigate to projectSpringBoot folder
- [ ] Can run `mvnw.cmd spring-boot:run`
- [ ] Backend starts without errors
- [ ] Can see "Tomcat started" message

---

## 🆘 Troubleshooting

### Problem: "java is not recognized"
**Solution:**
1. Close ALL terminals and VS Code
2. Restart your computer
3. Try again in a new Command Prompt

### Problem: Java installed but still not recognized
**Solution:**
1. Manually add Java to PATH:
   - Open Settings → System → Environment Variables
   - Click "Edit the system environment variables"
   - Click "Environment Variables" button
   - Under "System variables", click "New"
   - Variable name: `JAVA_HOME`
   - Variable value: `C:\Program Files\Java\jdk-21` (or your Java version)
   - Click OK three times
   - Restart computer

### Problem: Installation wizard won't start
**Solution:**
1. Try running as Administrator (right-click installer → Run as Administrator)
2. Try downloading again
3. Make sure file isn't corrupted

### Problem: Backend still won't start after Java installed
**Solution:**
1. Verify Java: `java -version`
2. Check MySQL is running
3. Check port 8080 isn't in use
4. Look for error messages in terminal

---

## 📝 What Version to Install?

Any of these work fine:
- **Java 21** - Latest version (2023)
- **Java 17** - LTS version (stable, 2021)
- **Java 11** - LTS version (older but stable, 2018)
- **Java 8** - Older version (still works)

**Recommendation**: Install **Java 17** or **Java 21** (LTS versions are most stable)

---

## 🎯 Complete Installation Steps (Quick Summary)

1. **Go to**: https://www.oracle.com/java/technologies/downloads/
2. **Download**: Windows x64 Installer for Java 17 or 21
3. **Run**: The `.exe` file you downloaded
4. **Click**: "Next" through all screens
5. **Accept**: Default installation path
6. **Click**: "Install" and wait
7. **Click**: "Finish"
8. **Restart**: Your computer
9. **Verify**: Open Command Prompt, type `java -version`
10. **Success**: You see Java version printed

---

## 📞 If You Need More Help

1. Watch a YouTube video: Search "How to install Java Windows"
2. Follow the official Java installation guide
3. Make sure to restart after installation
4. Check that PATH includes Java directory

---

## Next Steps After Java Installation

Once Java is confirmed working:
1. Start Spring Boot backend: `mvnw.cmd spring-boot:run`
2. Open Angular frontend: `http://localhost:52586`
3. Log in with: `admin@gmail.com` / `password`
4. Access admin appointments: Navigate via sidebar
5. Enjoy! 🎉

---

**Status**: Follow steps above, then Java will be installed and ready!
