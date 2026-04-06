# 🏓 Pickleball Court Simulation using Arena

##  Project Overview
This project models and simulates the operations of a pickleball court rental facility (Picklesky) using Arena simulation software. The objective is to analyze customer flow, resource utilization, waiting time, and system efficiency under different operational conditions.

The simulation helps identify operational bottlenecks and supports data-driven decision making to improve efficiency and profitability.

---

##  Objectives
- To model pickleball facility operations using discrete-event simulation
- To evaluate system performance (waiting time, utilization, throughput)
- To compare operational scenarios under different court availability
- To analyze the financial impact of operational changes

---

##  Tools & Technologies
- Arena Simulation Software  
- Excel (data and analysis)  
- Statistical modeling and probability distributions  

---

##  System Description
The system simulates the full customer journey:
- Customer arrival (normal & peak periods)
- Court booking
- Equipment rental
- Payment process
- Pickleball gameplay
- Equipment return

The facility operates with:
- 6 pickleball courts (Scenario 1)
- 5 courts during maintenance (Scenario 2)
- Shared front desk staff handling multiple services

Customers who arrive when courts are full will leave immediately (no waiting queue for courts).

---

##  Key Assumptions
- Arrival follows a **Poisson process**
- Interarrival time follows **Exponential distribution**
- Service times:
  - Equipment rental: Uniform distribution
  - Payment: Uniform distribution
  - Gameplay: Triangular distribution
- FIFO service discipline
- Simulation duration: 16 hours/day with 30 replications

---

##  Scenarios Analyzed

### Scenario 1: Normal Operation
- 6 courts available

### Scenario 2: Maintenance Condition
- 5 courts available (1 under maintenance)

---

##  Key Results

### 🔹 Scenario 1 (Normal)
- Average customers in system: **8.05**
- Average time in system: **2.03 hours**
- Waiting time: **Very low (0.0082 hours)**
- Court utilization: **60.58%**
- Daily profit: **RM 1484.06**

### 🔹 Scenario 2 (Maintenance)
- Average customers in system: **7.31**
- Average time in system: **1.71 hours**
- Waiting time: **0.0101 hours**
- Court utilization: **66.08%**
- Daily profit: **RM 1238.43**

---

## 🔍 Key Insights
- Reducing court availability increases utilization but **reduces profit**
- Front desk staff utilization is very low (< 9%), indicating **overstaffing**
- System performs efficiently with minimal waiting time
- Peak demand leads to **lost customers due to limited capacity**
- Maintenance impacts operational performance and revenue significantly

---

##  Business Impact
The simulation demonstrates how operational decisions (e.g., reducing courts for maintenance) directly affect:
- Customer experience
- Resource utilization
- Revenue and profitability

This helps managers make better decisions such as:
- Scheduling maintenance during off-peak periods
- Optimizing staffing levels
- Improving capacity planning

---
##  Conclusion
This project highlights the importance of simulation in analyzing real-world service systems. By using Arena, we are able to evaluate different scenarios and support operational improvements without disrupting actual business operations.

---
