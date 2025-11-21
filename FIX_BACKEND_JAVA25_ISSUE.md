# URGENT: Fixing the Backend Compilation Issue

## The Problem

The Spring Boot backend cannot compile because **Lombok 1.18.34 is incompatible with Java 25**.

### Error Message:
```
java.lang.ExceptionInInitializerError: Exception java.lang.NoSuchFieldException: 
com.sun.tools.javac.code.TypeTag :: UNKNOWN
```

This happens because:
1. Lombok tries to access internal Java compiler APIs
2. Java 25 has removed/changed these internal APIs
3. Lombok 1.18.34 hasn't been updated to support Java 25 yet

## The Solution (RECOMMENDED)

### Step 1: Download and Install Java 17

1. Go to: https://www.oracle.com/java/technologies/downloads/#java17
2. Download **Java SE 17.0.x (or latest 17.x LTS)**
3. Run the installer
4. Choose installation path (default is fine)
5. Note the installation directory (usually `C:\Program Files\Java\jdk-17` or similar)

### Step 2: Set JAVA_HOME Environment Variable

**For Windows (Permanent):**

1. Press `Win + X` → Choose "System"
2. Click "Advanced system settings"
3. Click "Environment Variables" button
4. Under "System variables", click "New"
5. Set:
   - **Variable name**: `JAVA_HOME`
   - **Variable value**: `C:\Program Files\Java\jdk-17` (adjust if installed elsewhere)
6. Click OK three times
7. **RESTART YOUR COMPUTER** for changes to take effect

**In PowerShell (Temporary - just for current session):**
```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17"
```

### Step 3: Verify Java 17 Installation

```powershell
java -version
```

You should see:
```
java version "17.0.x" 2021-...
```

### Step 4: Start the Spring Boot Backend

```powershell
cd "c:\Users\ajayk\Desktop\HospitalManagementSystem-Angular-SpringBoot-MySQL-main\projectSpringBoot"
mvn spring-boot:run
```

Or using Maven directly:
```powershell
C:\tools\maven\bin\mvn.cmd spring-boot:run
```

### Expected Output (takes 30-60 seconds first time):

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_|\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::       (v3.3.3)

2024-01-16 10:30:00.123  INFO 1234 --- [main] ...Application : Starting Application...
...
2024-01-16 10:30:30.456  INFO 1234 --- [main] ...TomcatWebServer : Tomcat started on port(s): 8080 (http)
2024-01-16 10:30:30.789  INFO 1234 --- [main] ...Application : Started Application in 30.123 seconds (JVM running for 31.456)
```

✅ **SUCCESS** - Backend is now running on `http://localhost:8080`

### Step 5: Access the Full System

**Frontend**: http://localhost:4200/  
**Backend API**: http://localhost:8080/  

**Login as Admin**:
- Email: `admin@gmail.com`
- Password: `password`

## Alternative Solutions

### Option A: Use Java 21 LTS

If Java 17 isn't available, Java 21 LTS also works:
- Download from: https://www.oracle.com/java/technologies/downloads/#java21
- Set `JAVA_HOME` to JDK 21 installation path
- Run `mvn spring-boot:run` same as above

### Option B: Update Lombok in pom.xml

If you have a newer version of Lombok available (1.18.30+), you can try:

1. Open `projectSpringBoot/pom.xml`
2. Find the Lombok dependency
3. Change version from `1.18.34` to `1.18.30`
4. Run `mvn clean spring-boot:run`

**Note**: This may not work as Lombok 1.18.30 also has Java 25 issues.

### Option C: Remove Lombok Entirely (Advanced)

This requires manually adding getters/setters to all entity classes - estimated 2-3 hours of work. Not recommended unless you're very familiar with the codebase.

## Troubleshooting

### If you still get compilation errors:

**Clear Maven cache:**
```powershell
Remove-Item -Recurse -Force $env:USERPROFILE\.m2\repository\org\projectlombok
```

**Then rebuild:**
```powershell
mvn clean compile
```

### If backend doesn't start on port 8080:

Check if the port is already in use:
```powershell
Get-NetTCPConnection -LocalPort 8080
```

If it shows a process, either:
- Kill the process: `Stop-Process -Id <PID> -Force`
- Change the backend port in `application.properties`

### If Java doesn't update after setting JAVA_HOME:

**Restart PowerShell completely** or run:
```powershell
$env:PATH = "$env:JAVA_HOME\bin;" + $env:PATH
java -version
```

## Summary

| Component | Status | Action |
|-----------|--------|--------|
| Java 17   | ❌ Not installed | Download & install from oracle.com |
| JAVA_HOME | ❌ Not set | Set environment variable |
| Frontend  | ✅ Running | Already on http://localhost:4200 |
| Backend   | ⚠️ Won't compile | Will work after Java 17 setup |
| Database  | ✅ Ready | MySQL should be running |

**ETA to fix**: 10-15 minutes (mostly download/installation time)

---

**If you get stuck**: Check JAVA_INSTALLATION_GUIDE.md or MAVEN_INSTALLATION_GUIDE.md for detailed step-by-step instructions.
