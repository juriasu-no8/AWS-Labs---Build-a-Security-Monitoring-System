<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Security Monitoring System

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-monitoring)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---
# Executive Summary

Stored passwords and access keys are prime targets for attackers, and without monitoring, an organisation may not know that one has been viewed. This training project built an alert system in Amazon Web Services (AWS) that sends an email whenever a protected secret is accessed.

The system records account activity, picks out each time the secret is retrieved, and triggers an alarm after a single access. The first test sent no email, so I checked each stage from logging to email delivery. A later test delivered the alert, confirming that the system worked from end to end.

I also compared this approach with sending a notification for every new activity log. That produced frequent, low-value emails, while the targeted alarm reported only the event that mattered. For a live system, I would exclude expected access by approved applications, so that staff can focus on unusual activity.

Tools: AWS CloudTrail, CloudWatch, SNS, Secrets Manager, S3, AWS CLI

---

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_reghtjy)

---

## Introducing Today's Project!

In this project, I will demonstrate how to securely manage secrets in AWS by setting up AWS Secrets Manager, CloudTrail, CloudWatch, and SNS. I’m doing this project to learn how to properly store sensitive credentials, monitor and log access attempts, and receive real-time alerts if someone tries to access the secrets. This will help me build stronger skills in cloud security, monitoring, and incident response while understanding how different AWS services work together to protect sensitive data.

### Tools and concepts

In this project, I learned several key AWS services and concepts:

CloudTrail – for logging all API activity and tracking events like secret access.

CloudWatch Logs & Alarms – for monitoring log data, creating metric filters, and triggering alerts based on specific conditions.

SNS (Simple Notification Service) – for sending notifications via email, SMS, or other endpoints.

Secrets Manager – for securely storing and retrieving sensitive information.

Monitoring & Alerting Architecture – understanding the difference between raw event notifications (CloudTrail SNS) and filtered, actionable alerts (CloudWatch Alarms), and how to design scalable, reliable security monitoring pipelines.

This project reinforced end-to-end alerting, event-driven architecture, and best practices for cloud security monitoring.

### Project reflection

It took me about 2–3 hours to complete this project. This included setting up CloudTrail, creating CloudWatch alarms and metric filters, configuring the SNS topic and email subscription, testing notifications, and troubleshooting to ensure the monitoring system worked as intended.

---

## Create a Secret

AWS Secrets Manager is a fully managed service from Amazon that helps you securely store, manage, and retrieve sensitive information such as database passwords, API keys, and other credentials. Instead of hardcoding secrets into your applications, you can store them in Secrets Manager and let your app retrieve them securely when needed. It also provides automatic rotation of credentials, fine-grained access control with IAM, and integration with logging and monitoring tools so you can track who accessed your secrets and get alerts for suspicious activity.

The secret I created in AWS Secrets Manager was an AWS access key and secret access key pair. This represents sensitive credentials that my web app or other AWS services might need to access resources, such as S3 buckets. By storing it in Secrets Manager instead of hardcoding it in my code, I ensured the credentials are managed securely, can be rotated automatically, and are protected with IAM permissions and logging.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_o5p6q7r8)

---

## Set Up CloudTrail

AWS CloudTrail is a monitoring and auditing service that records all the actions taken in your AWS account, such as creating, modifying, or deleting resources. It helps you see who did what, when, and from where in your AWS environment.

A trail in CloudTrail is essentially the configuration that tells CloudTrail what events to record and where to store them. For example, when you create a trail, you decide if it should log activity for all regions or just one, and you specify an S3 bucket where those logs will be saved. This way, a trail acts as the “path” where CloudTrail delivers your account’s activity history.

AWS CloudTrail records three main types of events and API activities:

Management events (control plane) – Capture actions that manage AWS resources, such as creating an S3 bucket, launching an EC2 instance, or updating a secret in Secrets Manager.

Data events (data plane) – Log resource-level activities like reading or writing objects in S3 or retrieving a secret value from Secrets Manager. These provide detailed insights but are not enabled by default due to their high volume.

Insight events – Highlight unusual or anomalous activity, such as sudden spikes in API calls or errors, helping detect potential security or operational issues.

### Read vs Write Activity

The difference between Read and Write API activities lies in what they do to your AWS resources:

Read activities are operations that view or retrieve information without changing the state of a resource. For example, GetObject in S3 or DescribeInstances in EC2. They are like "look but don’t touch."

Write activities are operations that create, modify, or delete resources. For example, PutObject in S3, RunInstances in EC2, or DeleteSecret in Secrets Manager. These change the configuration or data in your AWS environment.

In short: Read = observe/access only, Write = change or update resources.

---

## Verifying CloudTrail

I retrieved my secret in two ways: first, by using the AWS Management Console to manually view the secret’s value, and second, by using the AWS CLI (CloudShell) or SDK (such as Boto3 in Python) to programmatically access the secret.

When I analyzed my CloudTrail events, I discovered that each time I accessed the secret, CloudTrail logged detailed information about the event. This included the type of API call made (for example, GetSecretValue), the time it happened, the IAM user or role that made the request, and the source IP address. This confirmed that CloudTrail is effectively tracking and recording secret access activity in my AWS account.



![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_s8t9u0v1)

---

## CloudWatch Metrics

Amazon CloudWatch Logs is a centralized logging service that collects, monitors, and stores log data from AWS services, applications, and even on-premises systems. It’s important for monitoring because it gives you real-time visibility into what’s happening across your AWS environment. By sending logs (like CloudTrail events) to CloudWatch Logs, you can search and analyze activity, set up metrics that track specific actions (e.g., secret access), and create alarms that notify you when certain patterns occur. This makes it a powerful tool for troubleshooting, security monitoring, compliance, and ensuring system reliability.

The key difference between CloudTrail and CloudWatch Logs is purpose and functionality. CloudTrail is primarily an audit service that records API activity and events in your AWS account, providing a history of actions for compliance and investigation. Its Event History keeps events for up to 90 days and is mostly for reviewing “who did what” in your AWS environment.

CloudWatch Logs, on the other hand, is a centralized logging and monitoring service. It can store logs from multiple sources (including CloudTrail) indefinitely, lets you search and filter logs, create metrics, and configure alarms or automated actions based on specific events. Essentially, CloudTrail tells you what happened, while CloudWatch Logs lets you act on those events in real time.

The purpose of the Metric value is to quantify each event that matches our filter in this case, each time the secret is accessed, we record a 1.

CloudWatch knows an access occurred. The Default value serves to represent periods when no matching events happen; setting it to 0 ensures that intervals without secret access are still recorded, giving a complete and continuous view of activity over time. 

Together, they allow accurate monitoring and visualization of both activity and inactivity in the metric charts.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_a9b0c1d2)

---

## CloudWatch Alarm

The threshold setting in the CloudWatch alarm defines the exact condition that triggers the alarm. In this setup, the alarm is configured to activate when the "SecretIsAccessed" metric is greater than or equal to 1 within a 5-minute period. This means that any access to the secret, even a single occurrence, will cause the alarm to enter the ALARM state.

Using a static threshold of 1 makes the alarm highly sensitive, which is appropriate for security-critical resources such as secrets. It ensures immediate visibility of potentially unauthorized or unexpected access. In real-world environments, this threshold can be adjusted to balance security and noise higher thresholds may be used when frequent, legitimate access is expected, while lower thresholds are ideal for secrets that should rarely or never be accessed.

An SNS (Simple Notification Service) topic is a central notification channel in AWS used to send messages to multiple recipients at once. You create a topic (such as SecurityAlarms), add subscribers like email, SMS, or automated services, and then publish messages to it. When a CloudWatch alarm triggers, it sends a message to the SNS topic, which automatically delivers the alert to all subscribers. This approach is flexible and scalable, allowing you to start with email alerts and later add text messages, automation, or integrations like Slack without changing how the alarm works.

AWS requires **email confirmation for SNS subscriptions** to ensure that notifications are only sent to people who explicitly agree to receive them. This prevents unwanted or accidental emails from being sent without consent. When you add an email address to an SNS topic, AWS sends a confirmation message to verify that the owner of the email approves the subscription. Only after clicking **Confirm subscription** will AWS activate the alerts, ensuring security, privacy, and control over who receives notifications.


![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_fsdghstt)

---

## Troubleshooting Notification Errors

During the test, no email notification was received, even though the secret was accessed again. This indicates that while the monitoring components are in place, the CloudWatch alarm did not transition into the ALARM state, so SNS was never triggered. This suggests a configuration or timing issue somewhere in the detection pipeline such as the metric filter not matching the CloudTrail event, the alarm threshold or evaluation period not being met, delays in log delivery, or the SNS subscription not being fully confirmed. In short, the test showed that the monitoring system is not yet alerting as expected and requires troubleshooting to identify why the CloudWatch alert condition was not triggered.

Here are five concise troubleshooting steps:

Confirmed the SNS email subscription was fully confirmed.

Checked the CloudWatch alarm state and threshold settings.

Verified the metric filter pattern matched the CloudTrail event.

Ensured CloudTrail was logging and sending events to CloudWatch Logs.

Allowed time for log delivery and alarm evaluation before retesting.

The reason no email was received was likely because the CloudWatch alarm never entered the ALARM state. This could happen if the metric filter didn’t match the CloudTrail event, the alarm threshold or evaluation period wasn’t met, the SNS subscription wasn’t confirmed, or there was a delay in log delivery. Essentially, the alerting pipeline wasn’t fully triggered, so SNS had no reason to send a notification.

---

## Success!

I validated the monitoring system by triggering a known security event retrieving the secret value which should generate a CloudTrail log, be detected by the CloudWatch metric filter, and transition the alarm to the ALARM state. Then, I confirmed that an email notification was received via the SNS topic. Successfully receiving the email showed that the full pipeline from event detection to alert delivery was working as intended.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_ageraergearge)

---

## Comparing CloudWatch with CloudTrail Notifications

I updated the CloudTrail configuration to enable direct SNS notifications so I could compare **raw event notifications** from CloudTrail with **filtered, condition-based alerts** from CloudWatch alarms. This helps demonstrate an architectural trade-off: CloudTrail SNS notifications alert you every time a log file is delivered (high visibility but noisy), while CloudWatch alarms analyze those logs and only alert when specific security-relevant events occur (more precise and actionable). Making this change highlights why CloudWatch is often added to security monitoring architectures—to reduce alert fatigue, improve signal quality, and support smarter operational responses.


After enabling direct CloudTrail SNS notifications, my inbox started receiving additional emails from AWS every time CloudTrail delivered a new log file to the S3 bucket. These messages were frequent and informational rather than security-specific, showing that direct CloudTrail SNS notifications are much noisier compared to CloudWatch alarms, which only send alerts when a defined condition (such as accessing a secret) is met. This clearly highlights why CloudWatch alarms are useful for filtering events and reducing alert fatigue.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-security-monitoring_d7e8f9g0)

---
# Conclusion

This project showed me that setting up a security alert isn't the same as having one that works. Every component was in place before the first test, yet no email arrived. If I hadn't tested it, I would have assumed the secret was being monitored when it wasn't.

I also learned that a useful alert needs a clear purpose. Being notified of every new log file gave me more emails but less useful information, while one targeted alarm told me exactly what I needed to know. In a security team, that difference affects how quickly analysts notice a real threat.

My next step would be to add more context to each alert, including who accessed the secret, when and from which IP address, along with short instructions for responding. I would also test the alarm regularly, so that a fault in the monitoring is found before a real incident.
---
