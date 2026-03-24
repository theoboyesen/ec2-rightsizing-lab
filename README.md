# Lab M7.03 – EC2 Rightsizing

## Overview
This lab focused on analyzing EC2 instance utilization using CloudWatch metrics and applying rightsizing decisions to optimise performance and cost.

---

## What I Did
- Launched 3 EC2 instances (t3.micro) with tagging for identification  
- Installed and configured the CloudWatch Agent for CPU and memory monitoring  
- Used AWS Systems Manager (SSM) to run stress tests across all instances  
- Collected and analysed CPU and memory metrics from CloudWatch  
- Created a rightsizing report based on observed utilisation  
- Resized instances and verified the changes  

---

## Key Findings
- All instances reached ~90%+ CPU during load testing  
- Memory utilisation remained relatively low across all instances  
- CPU was identified as the primary bottleneck  
- Instances were under-provisioned for the simulated workload  

---

## Actions Taken
- Resized **api-server** from t3.micro → t3.small  
- Resized **data-processor** from t3.micro → t3.medium  
- Verified all instances were running with updated configurations  

---

## Screenshots
- `cloudwatch-metrics.png` – CPU utilisation during stress test  
- `rightsizing-report-table.png` – Analysis and recommendations  
- `post-resize-verification.png` – Updated instance types  

---

## Key Takeaway
CloudWatch metrics combined with controlled load testing provide a reliable method for identifying performance bottlenecks and making informed rightsizing decisions.

# Submit