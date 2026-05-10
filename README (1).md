# Assignment 7: Conduct a Phishing Simulation 🎣

## 📌 Project Objective
The goal of this assignment was to educate the **Internee.pk** team on identifying and avoiding phishing attacks by conducting a controlled, open-source simulation using **GoPhish**.

---

## 🛠️ Technical Stack
- **Framework:** GoPhish (Open-Source Phishing Framework)
- **Email Protocol:** SMTP (Simple Mail Transfer Protocol)
- **Infrastructure:** Localhost (127.0.0.1)
- **Target Group:** Internee.pk Simulation Group

---

## 🚀 Step-by-Step Implementation

### 1. Infrastructure Setup
The GoPhish server was initialized on a local machine. The admin panel was secured and accessed via port 3333.
![GoPhish Server Logs](./Screenshots/1.png)

### 2. User & Group Configuration
Targeted test users were added to a dedicated group titled "Internee.pk Team Simulation" to gather metrics.
![Users & Groups](./Screenshots/2.png)
![Group Successfully Added](./Screenshots/3.png)

### 3. Sending Profile & SMTP Verification
A professional SMTP sending profile was configured. A successful test email was sent to verify the delivery mechanism.
![SMTP Test Success](./Screenshots/4.png)
![Active Sending Profile](./Screenshots/5.png)

### 4. Creating the "Lure" (Email Template)
I designed a high-pressure email template stating that a "Mandatory Security Update" was required to maintain access to internship tasks.
![Email Template Design](./Screenshots/7.png)

### 5. Designing the "Trap" (Landing Page)
A fake security verification portal was created to simulate credential harvesting. This page was configured to capture "Submitted Data" for analysis.
![Landing Page Design](./Screenshots/6.png)

### 6. Executing the Campaign
The campaign was launched, delivering the simulated phishing email to the targets.
![Email Received in Inbox](./Screenshots/8.png)

### 7. Victim Interaction
The simulation captured the moment a user clicked the link and entered credentials into the fake portal.
![Phishing Landing Page Interaction](./Screenshots/9.png)

### 8. Final Results & Analytics
The GoPhish dashboard provided real-time analytics, showing a 50% open rate and a 50% click rate.
![Campaign Dashboard Results](./Screenshots/10.png)

---

## 📊 Summary of Findings
- **High Urgency = High Success:** The use of "Mandatory" in the subject line proved effective.
- **Trust Factor:** Using the company name (Internee.pk) in the lure increased the likelihood of a click.
- **Critical Need for Training:** 1 out of 2 targets fell for the simulation, highlighting the need for continuous awareness programs.

---

## 📁 Repository Structure
```
Assignment 7/
├── Screenshots/ (Total 11 Images)
├── Security_Awareness_Report.pdf
└── README.md
```

## 👤 Author
**Umer Shahid** Cybersecurity Intern @ Internee.pk
