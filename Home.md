### 🏥 Software Requirements Specification  
# for **Hospital Management System**

**Version:** 1.0 (Approved)  
**Prepared by:**  
- Mohaiminul Raju — *2252421020*  
- Shamoyeta Mourin Mouly — *2252421036*  
- Latifa Nishat Nishi — *2252421062*  
- Tahsina Tabassum Roza — *2252421084*  
- Raiyan Sarwar — *2252421096*

**Institution:** Bangladesh University of Professionals  
**Date:** 7 May, 2025

---

## 📄 Table of Contents

- [1. Introduction](https://github.com/latifa-nishi/Hospital-Management-System/wiki/1.-Introduction)
  - [1.1 Purpose](https://github.com/latifa-nishi/Hospital-Management-System/wiki/1.-Introduction#11-purpose)  
  - [1.2 Document Conventions](https://github.com/latifa-nishi/Hospital-Management-System/wiki/1.-Introduction#12-document-conventions)  
  - [1.3 Intended Audience and Reading Suggestions](https://github.com/latifa-nishi/Hospital-Management-System/wiki/1.-Introduction#13-intended-audience-and-reading-suggestions)  
  - [1.4 Product Scope](https://github.com/latifa-nishi/Hospital-Management-System/wiki/1.-Introduction#14-product-scope)  
  - [1.5 References](https://github.com/latifa-nishi/Hospital-Management-System/wiki/1.-Introduction#15-references)  

- [2. Overall Description](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description)  
  - [2.1 Product Perspective](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#21-product-perspective)  
  - [2.2 Product Functions](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#22-product-functions)  
  - [2.3 User Classes and Characteristics](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#23-user-classes-and-characteristics)  
  - [2.4 Operating Environment](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#24-operating-environment)  
  - [2.5 Design and Implementation Constraints](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#25-design-and-implementations-constraints)  
  - [2.6 User Documentation](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#26-user-documentation)  
  - [2.7 Assumptions and Dependencies](https://github.com/latifa-nishi/Hospital-Management-System/wiki/2.-Overall-Description#27-assumptions-and-dependencies)  

- [3. External Interface Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/3.-External-Interface-Requirements)  
  - [3.1 User Interfaces](https://github.com/latifa-nishi/Hospital-Management-System/wiki/3.-External-Interface-Requirements#31-user-interfaces)   
  - [3.2 Hardware Interfaces](https://github.com/latifa-nishi/Hospital-Management-System/wiki/3.-External-Interface-Requirements#32-hardware-interfaces)  
  - [3.3 Software Interfaces](https://github.com/latifa-nishi/Hospital-Management-System/wiki/3.-External-Interface-Requirements#33-software-interfaces)  
  - [3.4 Communications Interfaces](https://github.com/latifa-nishi/Hospital-Management-System/wiki/3.-External-Interface-Requirements#34-communications-interfaces)  

- [4. System Features](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features)  
  - [4.1 Appointment & Scheduling System](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#41-appointment--scheduling-system)  
     - [4.1.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#411-description-and-priority)  
     - [4.1.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#412-stimulusresponse-sequences)  
     - [4.1.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#413-functional-requirements)  
  - [4.2 Patient History / Electronic Health Record (EHR) Management](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#42-patient-history--electronic-health-record-ehr-management)  
     - [4.2.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#421-description-and-priority)  
     - [4.2.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#422-stimulusresponse-sequences)  
     - [4.2.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#423-functional-requirements)  
  - [4.3 Medication Store](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#43-medication-store)  
     - [4.3.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#431-description-and-priority)  
     - [4.3.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#432-stimulusresponse-sequences)  
     - [4.3.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#433-functional-requirements)  
  - [4.4 Diagnostic Services](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#44-diagnostic-services)  
     - [4.4.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#441-description-and-priority)  
     - [4.4.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#442-stimulusresponse-sequences)  
     - [4.4.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#443-functional-requirements)  
  - [4.5 Ambulance Booking](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#45-ambulance-booking)  
     - [4.5.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#451-description-and-priority)  
     - [4.5.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#452-stimulusresponse-sequences)  
     - [4.5.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#453-functional-requirements)  
  - [4.6 Role-Based Login](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#46-role-based-login)  
     - [4.6.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#461-description-and-priority)  
     - [4.6.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#462-stimulusresponse-sequences)  
     - [4.6.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#463-functional-requirements)  
  - [4.7 Staff Management](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#47-staff-management)  
     - [4.7.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#471-description-and-priority)  
     - [4.7.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#472-stimulusresponse-sequences)  
     - [4.7.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#473-functional-requirements)  
  - [4.8 Room Allocation](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#48-room-allocation)  
     - [4.8.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#481-description-and-priority)  
     - [4.8.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#482-stimulusresponse-sequences)  
     - [4.8.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#483-functional-requirements)  
  - [4.9 Prescription Management](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#49-prescription-management)  
     - [4.9.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#491-description-and-priority)  
     - [4.9.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#492-stimulusresponse-sequences)  
     - [4.9.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#493-functional-requirements)  
  - [4.10 Billing and Payment System](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#410-billing-and-payment-system)  
     - [4.10.1 Description and Priority](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#4101-description-and-priority)  
     - [4.10.2 Stimulus/Response Sequences](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#4102-stimulusresponse-sequences)  
     - [4.10.3 Functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/4.-System-Features#4103-functional-requirements)  
  

- [5. Non-functional Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/5.-Non%E2%80%90functional-Requirements)  
  - [5.1 Performance Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/5.-Non%E2%80%90functional-Requirements#51-performance-requirements)  
  - [5.2 Safety Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/5.-Non%E2%80%90functional-Requirements#52-safety-requirements)  
  - [5.3 Security Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/5.-Non%E2%80%90functional-Requirements#53-security-requirements)  
  - [5.4 Software Quality Attributes](https://github.com/latifa-nishi/Hospital-Management-System/wiki/5.-Non%E2%80%90functional-Requirements#54-software-quality-attributes)  
  - [5.5 Business Rules](https://github.com/latifa-nishi/Hospital-Management-System/wiki/5.-Non%E2%80%90functional-Requirements#55-business-rules)  

- [6. Other Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements)  
  - [6.1 Database Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#61-database-requirements)  
  - [6.2 Internationalization Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#62-internationalization-requirements)  
  - [6.3 Legal Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#63-legal-requirements)  
  - [6.4 Reusability Objectives](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#64-reusability-objectives)  
  - [6.5 Performance Requirements](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#65-performance-requirements)  
 
  
    - [Appendix A: Glossary](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#appendix-a-glossary)  
    - [Appendix B: Analysis Models](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#appendix-b-analysis-models)  
    - [Appendix C: To Be Determined List](https://github.com/latifa-nishi/Hospital-Management-System/wiki/6.-Other-Requirements#appendix-c-to-be-determined-list)

---

## 📝 Revision History

| **Name** | **Date** | **Reason For Changes** | **Version** |
|----------|----------|------------------------|-------------|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

