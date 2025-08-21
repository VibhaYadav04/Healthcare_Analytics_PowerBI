# 🏥 Healthcare Analytics Power BI Dashboard  

## 📌 Assignment Tasks  
1. **Data Modeling**  
   - Import all 4 sheets (**Patients, Doctors, Appointments, Treatments**) into Power BI.  
   - Build a **Star Schema**:  
     - Appointments (Fact) → linked with Patients (Dim) & Doctors (Dim)  
     - Treatments (Fact) → linked with Patients (Dim) & Doctors (Dim)  
   - Create a **Date Table** for appointment & treatment timelines.  
   - Clean data in Power Query (remove nulls, trim spaces, fix data types).
2. **DAX Measures**  
    - Total Patients (Active)  
    - Total Appointments & Avg Fee per Appointment  
    - Treatment Cost per Patient  
    - Successful Treatment Rate %  
    - Avg Doctor Utilization = Appointments per Doctor  
    - Patient Retention Rate (patients with ≥2 appointments in a year)  
    - Follow-up Appointment %  
3. **Visualizations**  
🔹 Executive Overview Page
     - KPIs: Total Patients, Total Appointments, Avg Fee, Treatment Success Rate  
     - Appointment trend by Month (In-Person vs Telehealth)  
     - Patients by Region & Insurance Type
       
🔹 Doctor Performance Page  
     - Appointments per Doctor & per Specialty  
     - Avg Fee & Treatment Outcomes by Specialty  
     - Doctor Utilization ranking  

🔹 Patient Insights Page  
     - Age group distribution vs Appointment type  
     - Retention Rate by Insurance Type  
     - Cost per Patient (histogram)  

🔹 Treatment Analysis Page    
     - Treatment Costs by Type & Outcome  
     - Success Rate by Specialty  
     - Follow-up Rate by Treatment Type
  
4. **Advanced Features (Optional)**
- **Row-Level Security (RLS):** Regional heads see only their region’s patients & doctors.  
- **Drill-through:** From Doctor Performance → Detailed Doctor Profile (Appointments + Treatments).  
- **Tooltips:** On Patient visuals, show Avg Treatment Cost & Outcome Rate.  


---

## 📊 Model Design  
- Star Schema implemented with **Patients** & **Doctors** as dimension tables.  
- **Appointments** and **Treatments** as fact tables.  
- Date Table created for timeline analysis.  
<img width="940" height="382" alt="image" src="https://github.com/user-attachments/assets/dff0f045-d120-4d93-89eb-d4221436cf93" />
 
## 🧮 Key DAX Measures  

```
- Total Patients (Active)
Total Patients =
    DISTINCTCOUNT ( Patients[PatientID] )

- Total Appointments
Total Appointments =
    COUNTROWS ( Appointments )

- Avg Fee per Appointment
Avg Fee per Appointment =
    AVERAGE ( Appointments[Fee] )

- Treatment Cost per Patient
Treatment Cost per Patient =
    DIVIDE (
        SUM ( Treatments[Cost] ),
        DISTINCTCOUNT ( Patients[PatientID] )
    )

- Successful Treatment Rate %
Successful Treatment Rate % =
    DIVIDE (
        CALCULATE ( COUNTROWS ( Treatments ), Treatments[Outcome] = "Successful" ),
        COUNTROWS ( Treatments )
    )

- Avg Doctor Utilization
Avg Doctor Utilization =
    DIVIDE (
        COUNTROWS ( Appointments ),
        DISTINCTCOUNT ( Doctors[DoctorID] )
    )

- Patients with ≥2 Appointments
Patients with ≥2 Appts =
    VAR ApptsPerPatient =
        SUMMARIZE (
            Appointments,
            Appointments[PatientID],
            "ApptCount", COUNTROWS ( Appointments )
        )
    RETURN
        COUNTROWS ( FILTER ( ApptsPerPatient, [ApptCount] >= 2 ) )

- Patient Retention Rate
Patient Retention Rate =
    DIVIDE (
        [Patients with ≥2 Appts],
        DISTINCTCOUNT ( Appointments[PatientID] )
    )

- Follow-up Appointment %
Follow-up Appointment % =
    DIVIDE (
        CALCULATE (
            COUNTROWS ( Appointments ),
            FILTER ( Appointments, Appointments[ConsultationType] = "Follow-up" )
        ),
        COUNTROWS ( Appointments )
    )
```
## 📈 Analysis Results  

### 🔹 Executive Overview  
- **Total Patients:** 2000  
- **Total Appointments:** 2000  
- **Avg Fee per Appointment:** ₹108.45  
- **Treatment Success Rate:** 0.33%  
- Monthly trend shows **growth in Telehealth appointments**.  
- Patient distribution indicates **higher concentration in Eastern region**.  
<img width="940" height="534" alt="image" src="https://github.com/user-attachments/assets/ba93676e-2b8b-4ebb-8d29-f1a87a08a644" />

### 🔹 Doctor Performance  
- Top performing specialty: **General Medicine**  
- Highest utilization doctor: **Doctor 36**  
- Avg consultation fees vary across specialties.  
<img width="940" height="532" alt="image" src="https://github.com/user-attachments/assets/9a9deea2-7bee-42e7-984c-bccd03dcb0f2" />

### 🔹 Patient Insights  
- Younger patients prefer **Telehealth**, older patients prefer **In-person** visits.  
- Retention rate is **higher among insured patients**.  
- Cost distribution shows most patients fall into **mid-cost category**.  
<img width="940" height="516" alt="image" src="https://github.com/user-attachments/assets/479d6536-3bb5-44de-b59e-79fbfe90e52e" />

### 🔹 Treatment Analysis  
- **Therapy** treatments show highest overall cost burden.  
- **Neurology** reports the highest treatment success rate.  
- Follow-up appointment for certain treatment.  
<img width="940" height="516" alt="image" src="https://github.com/user-attachments/assets/185a4f19-a42f-424c-995f-15fb5bcbaee7" />

