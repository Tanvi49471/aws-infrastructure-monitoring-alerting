# AWS Infrastructure Monitoring and Alerting Using CloudWatch

## Project Overview

This project demonstrates AWS infrastructure monitoring using Amazon CloudWatch. It monitors an EC2 instance, tracks CPU utilization, creates CloudWatch alarms and sends email notifications using Amazon SNS.

The main objective of this project is to understand how AWS helps monitor server performance and detect infrastructure issues.

## AWS Services Used

- **Amazon EC2** – To create and run the monitoring server.
- **Amazon CloudWatch** – To monitor EC2 performance metrics.
- **CloudWatch Dashboard** – To visualize CPU utilization.
- **CloudWatch Alarms** – To detect high CPU usage.
- **Amazon SNS** – To send email notifications.
- **Linux** – Server operating system.

## Project Implementation

### 1. EC2 Instance Setup
- Created an EC2 instance named `Monitoring-Server`.
- Used the EC2 instance for infrastructure monitoring.

### 2. CPU Monitoring Using CloudWatch
- Monitored EC2 CPU utilization using CloudWatch.
- Selected the `CPUUtilization` metric.
- Viewed CPU performance through CloudWatch metrics.

### 3. CloudWatch Dashboard
- Created a dashboard named `Monitoring-Server-Dashboard`.
- Added CPU utilization metrics.
- Visualized server performance using a line graph.

### 4. CloudWatch Alarm Configuration
- Created an alarm named `Monitoring-Server-High-CPU`.
- Configured the alarm to detect CPU utilization above 70%.
- Set the monitoring period to 5 minutes.
- Enabled alarm actions.

### 5. SNS Email Notifications
- Created an SNS topic named `EC2-Alert-Topic`.
- Configured an email subscription.
- Integrated SNS with the CloudWatch alarm.

## Project Screenshots

### 1. CloudWatch Dashboard

![CloudWatch Dashboard](cloudwatch-dashboard.jpeg)

### 2. CPU Utilization Monitoring

![CPU Utilization](cpu-utilization1.jpeg)

### 3. CloudWatch CPU Alarm

![CPU Alarm](cpu-alarm.jpeg)

### 4. SNS Email Subscription Confirmation

![SNS Confirmation](sns-confirmation.jpeg)

## Learning Outcomes

- Hands-on experience with AWS EC2.
- Understanding CloudWatch metrics and dashboards.
- Creating and configuring CloudWatch alarms.
- Configuring SNS email notifications.
- Learning AWS infrastructure monitoring.

## Future Improvements

- Configure CloudWatch Agent for memory monitoring.
- Add memory utilization metrics to the dashboard.
- Test automated email alerts using CPU load.
- Monitor additional EC2 performance metrics.

## Author

**Tanvi Waghmare**

GitHub: https://github.com/Tanvi49471
