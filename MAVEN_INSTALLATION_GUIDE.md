# 📥 Maven Installation Required

## Problem
The backend startup failed because **Maven is not installed** on your system.

Maven is needed to build and run the Spring Boot application.

---

## What is Maven?

Maven is a build tool that:
- Downloads Java libraries (dependencies)
- Compiles your code
- Runs Spring Boot applications
- Manages the project structure

Think of it like `npm` for Node.js, but for Java.

---

## Solution: Install Maven

### Step 1: Download Maven

Go to: https://maven.apache.org/download.cgi

Look for the latest version (currently 3.9.x)

Download: **Binary zip archive** (e.g., `apache-maven-3.9.5-bin.zip`)

### Step 2: Extract Maven

1. Extract the ZIP file to a simple location, e.g.:
   ```
   C:\tools\apache-maven-3.9.5
   ```
   
   Or anywhere you prefer (avoid spaces in path)

### Step 3: Add Maven to PATH

This is important so you can use `mvn` command anywhere:

1. **Open Settings**:
   - Search for "Environment Variables" in Windows
   - Click "Edit the system environment variables"
   
2. **Click "Environment Variables" button**

3. **Add new System variable**:
   - Click "New..." under System variables
   - Variable name: `MAVEN_HOME`
   - Variable value: `C:\tools\apache-maven-3.9.5` (or your path)
   - Click OK

4. **Add Maven to PATH**:
   - Find "Path" in System variables
   - Click "Edit"
   - Click "New"
   - Add: `%MAVEN_HOME%\bin`
   - Click OK three times

5. **Restart your computer** (important!)

### Step 4: Verify Maven Installation

Open a NEW Command Prompt and type:
```
mvn -version
```

You should see:
```
Apache Maven 3.9.5
Maven home: C:\tools\apache-maven-3.9.5
Java version: 21.0.1
```

If you see this, Maven is installed! ✅

---

## Alternative: Download Maven with Script

If you want an easier way, run this PowerShell command as Administrator:

```powershell
$mavenVersion = "3.9.5"
$downloadUrl = "https://archive.apache.org/dist/maven/maven-3/$mavenVersion/binaries/apache-maven-$mavenVersion-bin.zip"
$outputPath = "C:\tools\apache-maven-$mavenVersion.zip"
Invoke-WebRequest -Uri $downloadUrl -OutFile $outputPath
Expand-Archive -Path $outputPath -DestinationPath "C:\tools\"
```

Then add to PATH as described above.

---

## After Installing Maven

Once Maven is installed and verified:

1. **Close all terminals**
2. **Open a new Command Prompt**
3. Navigate to backend folder:
   ```
   cd c:\Users\ajayk\Desktop\HospitalManagementSystem-Angular-SpringBoot-MySQL-main\projectSpringBoot
   ```
4. Run:
   ```
   mvn spring-boot:run
   ```
5. Wait for "Tomcat started on port 8080"
6. Backend is running! ✅

---

## 📊 Current Status

| Component | Status |
|-----------|--------|
| Java | ✅ Installed |
| Maven | ❌ NOT INSTALLED |
| MySQL | ✅ Running |
| Angular Frontend | ✅ Running (port 52586) |
| Spring Boot Backend | ❌ Cannot start (needs Maven) |

---

## Quick Checklist

- [ ] Downloaded Maven from apache.org
- [ ] Extracted to a folder (e.g., C:\tools\)
- [ ] Added MAVEN_HOME environment variable
- [ ] Added %MAVEN_HOME%\bin to PATH
- [ ] Restarted computer
- [ ] Opened new Command Prompt
- [ ] Verified with: `mvn -version`
- [ ] Now can run: `mvn spring-boot:run`

---

## 🎯 Next Steps

1. **Install Maven** - Follow steps above
2. **Verify**: Run `mvn -version` in new Command Prompt
3. **Start backend**: Run `mvn spring-boot:run`
4. **Open app**: Go to `http://localhost:52586`
5. **Log in**: admin@gmail.com / password
6. **Enjoy!** ✅

---

## 🆘 Still Having Issues?

### Maven command not recognized
- Did you restart your computer after adding PATH?
- Are you in a new Command Prompt (not the old one)?
- Check PATH: Open "Edit the system environment variables" again

### Download too slow
- Use OpenJDK Maven mirror instead
- Or download during less busy time

### Path keeps getting reset
- Make sure you're editing SYSTEM variables, not USER variables
- User variables don't persist across system restarts

---

## 📝 Maven PATH Configuration

If manual PATH configuration fails, create a batch file to set PATH for the session:

Create file: `C:\start-backend-with-maven.bat`

```batch
@echo off
set MAVEN_HOME=C:\tools\apache-maven-3.9.5
set PATH=%MAVEN_HOME%\bin;%PATH%
cd /d "c:\Users\ajayk\Desktop\HospitalManagementSystem-Angular-SpringBoot-MySQL-main\projectSpringBoot"
mvn spring-boot:run
```

Then just double-click this file to start backend.

---

**Key Point**: You MUST install Maven before the backend will start.

Follow the installation steps above, verify with `mvn -version`, then try starting the backend again!
