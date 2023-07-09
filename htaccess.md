The `.htaccess` file is the main configuration file containing environment variables for the entire stubegru application.

```env
# Configuration for the mySQL database connection
SetEnv BASE_URL "https://localhost"
SetEnv BASE_PATH "/home/user1/html"
SetEnv DB_SERVER "localhost"
SetEnv DB_USER "user123"
SetEnv DB_PASSWORD "s3cr3t"
SetEnv DB_NAME "DBNAME"

# App-Id is used to clearly identify this stubegru installation (e.g. used for seission management)
SetEnv APPLICATION_ID "stubegru-test-environment"

# Define how mails sent by stubegruMail() function are handled
# "phpmail"   : Use PHP's classic mail() function (not recommended but easy)
# "smtp"      : Use an external smtp server. Make sure to specify SMTP settings (recommended)
# "nomail"    : Never send mails (usefull for demo instances)
SetEnv MAIL_METHOD "phpmail"

# SMTP settings (only neccessary if sending mails via SMTP)
# Hint: For easy SMTP testing create a free dummy account at: https://ethereal.email/create
SetEnv SMTP_HOST "your.smtp.server"
# 1 for auth via SMTP_SECURE setting, 0 for no auth
SetEnv SMTP_AUTH 1 
SetEnv SMTP_USERNAME "username"
SetEnv SMTP_PASSWORD "s3cr3t"
# "ssl" : SMTPS (implicit TLS normally on port 465)
# "tls" : STARTTLS (explicit TLS normally on port 587)
SetEnv SMTP_SECURE "tls"
SetEnv SMTP_PORT "587"

# Development mode, set to 1 to enable
# ATTENTION: never use dev mode in productive environments!!!
# Enables some debugging and testing features e.g. accessing cronjobs from browser
SetEnv DEV_MODE 0
```