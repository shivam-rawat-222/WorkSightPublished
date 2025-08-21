# WorkSight Service

A Windows service that monitors user activity and sends email notifications when the system has been idle for a specified duration.

## Features

- Monitors system idle time
- Sends email notifications when idle threshold is exceeded
- Configurable idle time threshold
- Email notifications via SMTP
- Runs as a Windows background service

### Log File Location
- **Path**: `C:\ProgramData\WorkSightTracker\`
- Log files are automatically generated in this directory
- Contains detailed application logs, errors, and activity information
  
## Prerequisites

- Windows operating system
- .NET Runtime (if not included in the published application)
- Administrator privileges for service installation
- SMTP email account for notifications

## Installation Guide

### Step 1: Clone and Setup

1. Clone the project repository to your local machine
2. Navigate to your Desktop and create a folder for the service
3. Copy the published application files to your desired location (e.g., `C:\Personal\PublishedWorkSight\`)
4. Locate the `WorkSight.exe` file in the repository and copy its full path

### Step 2: Configuration

Update the `appsettings.json` file with your email configuration:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "Email": {
    "From": "shivamrawatdeveloper@gmail.com",
    "To": "shivambuddy222@gmail.com",
    "SmtpServer": "smtp.gmail.com",
    "Port": 587,
    "Username": "shivamrawatdeveloper@gmail.com",
    "Password": "ttcwmrejnfyjlklv"
  },
  "IdleTime": {
    "ThresholdMinutes": 5
  }
}
```

#### Configuration Parameters:

- **Email.From**: Sender email address
- **Email.To**: Recipient email address for notifications
- **Email.SmtpServer**: SMTP server address (Gmail: smtp.gmail.com)
- **Email.Port**: SMTP port (Gmail: 587)
- **Email.Username**: SMTP authentication username
- **Email.Password**: SMTP authentication password (use app-specific password for Gmail)
- **IdleTime.ThresholdMinutes**: Minutes of inactivity before sending notification

### Step 3: Install as Windows Service

1. **Open Command Prompt as Administrator** (This is crucial!)
   - Press `Win + R`, type `cmd`
   - Press `Ctrl + Shift + Enter` to run as administrator

2. **Create the Windows Service**
   ```cmd
   sc create WorkSightService binPath="C:\Personal\PublishedWorkSight\WorkSight.exe"
   ```
   > Replace `C:\Personal\PublishedWorkSight\WorkSight.exe` with your actual copied path

3. **Start the Service**
   ```cmd
   sc start WorkSightService
   ```

## Service Management Commands

### Check Service Status
```cmd
sc query WorkSightService
```

### Stop the Service
```cmd
sc stop WorkSightService
```

### Start the Service
```cmd
sc start WorkSightService
```

### Delete the Service
```cmd
sc delete WorkSightService
```

## Gmail Configuration Notes

If using Gmail for email notifications:

1. Enable 2-Factor Authentication on your Gmail account
2. Generate an App Password:
   - Go to Google Account settings
   - Security → 2-Step Verification → App passwords
   - Generate a password for "Mail"
   - Use this app password in the `appsettings.json` file

## Troubleshooting

### Service Won't Start
- Verify the path in the `binPath` parameter is correct
- Ensure all required files are present in the service directory
- Check Windows Event Logs for detailed error messages
- Verify the service account has necessary permissions

### Email Notifications Not Working
- Verify SMTP settings are correct
- Check firewall settings for outbound SMTP connections
- Ensure email credentials are valid
- For Gmail, verify app password is being used (not regular password)

### Permission Issues
- Ensure Command Prompt is running as Administrator
- Verify the service account has appropriate permissions
- Check antivirus software isn't blocking the executable

## File Structure

```
PublishedWorkSight/
├── WorkSight.exe
├── appsettings.json
├── WorkSight.dll
├── WorkSight.deps.json
├── WorkSight.runtimeconfig.json
└── [other runtime dependencies]
```

### Windows Event Logs
The service also logs information to the Windows Event Log under:
- **Source**: WorkSight Service
- **Log**: Application

### Monitoring Logs
- Check `C:\ProgramData\WorkSightTracker\` for detailed log files
- Use Windows Event Viewer for system-level service events
- Log files help with troubleshooting and monitoring service activity
