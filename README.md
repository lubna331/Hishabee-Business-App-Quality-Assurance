# Hishabee-Business-App-Quality-Assurance

## Project Overview
This project focuses on **QA testing of the Hishabee Business App**, specifically the **Purchase** and **Purchase Book** modules.  
The goal was to validate that purchases made in the **Purchase module** are accurately reflected in the **Purchase Book**, ensuring correctness, usability, and reliability.

---

## Integrated Modules Tested
- **Purchase**  
- **Purchase Book**

---

## Scope of Testing
1. **Designed Test Cases**
   - Functional testing  
   - UI/UX testing  
   - Validation testing  
   - Integration testing between Purchase & Purchase Book  

2. **Executed Test Cases**
   - Ran manual test cases on the production environment  
   - Verified positive, negative, and edge scenarios  

3. **Bug Reporting**
   - Logged bugs with details: title, steps, expected vs. actual result, severity, and environment  
   - Focused on validation issues, missing features, and integration mismatches   
   - Highlighted critical vs. medium severity issues  

---

## Key Bugs Identified
- Product entry missing in Purchase Book when cost field is left blank  
- Supplier name field allows invalid characters (numbers, symbols)  
- Returned products not visibly reflected in Purchase details  
- Quantity field accepts **0** and negative numbers  
- Discount & Delivery fields accept unreasonably large input  
- Product list in Purchase Book shows only receipt ID (missing product name for quick reference)  

---

## Outcome
- Ensured functional correctness of Purchase ↔ Purchase Book integration  
- Identified critical bugs and usability issues  
