AWS Infrastructure Setup & Monitoring

This project demonstrates how to monitor an AWS EC2 instance using CloudWatch Agent, collect custom metrics, and trigger alerts using CloudWatch Alarms and SNS.

Architecture
EC2 → CloudWatch Agent → CloudWatch Metrics → Alarm → SNS → Email

Tech Stack

AWS EC2

IAM

CloudWatch

SNS

Linux (Ubuntu)

Features

Custom CPU, memory, and disk metrics

CloudWatch Agent installation and configuration

IAM role-based secure access

Real-time CloudWatch graphs

CPU usage alarm with email notification

Incident simulation using stress tool

Setup Steps

Launch EC2 and attach IAM role

Install CloudWatch Agent

Configure metrics (CPU, memory, disk)

Start agent and verify CWAgent metrics

Create CloudWatch alarm

Simulate CPU load and receive alert

Screenshots
Live metrics graph
![Metrics](screenshots/metrics.png)
Alarm state
![Alarm](screenshots/alarm.png)
Email alert
![Email](screenshots/alarm-email.png)

What I Learned

IAM troubleshooting and policy design

CloudWatch custom metrics

Agent configuration and debugging

Production-style monitoring
