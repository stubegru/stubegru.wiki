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

# Human readable name of the application (e.g. used as sender in emails)
SetEnv APPLICATION_NAME "Stubegru Test"

# Contact mail adress of the institution (e.g. used as 'from' in emails)
SetEnv INSTITUTION_MAIL_ADDRESS "StuBeGru <stubegru@example.com>"

# Name of your institution (e.g. used in Mails)
SetEnv INSTITUTION_NAME "Stubegru Company"

# Mail postfix. This string will be prepend to every mail sent by stubegruMail() function. You can use HTML here.
SetEnv INSTITUTION_MAIL_POSTFIX "Company Name<br>Company Address"

# Admin mail adress. Will be used for technical error mails
SetEnv ADMIN_MAIL "admin@example.com"

# Id of the evaluation survey in 'survey_survey' table.
SetEnv EVALUATION_SURVEY_ID "1"

# Logo of your institution/application. Will be used as favicon or on login screen
SetEnv LOGO "/assets/images/favicon.png"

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