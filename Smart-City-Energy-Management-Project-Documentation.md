# 1. Smart City Energy Management System
# 1.1 Summary

**Park&Charge** is a platform that enables owners to offer their charging stations for electric cars for use in a certain time interval and for a fixed amount of money. Owners of electric cars can search for available charging stations for a particular time interval. If a free charging station is found, it can be booked for the amount of money offered in the searched time interval. It can then no longer be booked by other users of the platform during the same time interval.

The Platform is a microservice, developed using **Springboot Framework**, **Java** and uses **PostgreSQL** Database for data persistence. 

# 1.2 Functionality
# 1.2.1 Functional requirements

**R1**
- Requirement: Charge Station Owner Registration
- Description: The platform enables the registration of charge station owners with the necessary details like - name, email ID and telephone number.
- Priority: High
- Actor: Charge Station Owners

**R2**
- Requirement: Electric Car Owner Registration
- Description: The platform enables the registration of electric car owners with the necessary details like - name, email ID, telephone number, car model, car type, car number and payment method.
- Priority: High
- Actor: Electric Car Owner

**R3**
- Requirement: Add charge station details
- Description: The platform enables the owners to create, update, view and delete the charge station details on the platform (number of units, charge station location, charge station leasing period and charge station base price per usage).
- Priority: High
- Actor: Charge Station Owner

**R4**
- Requirement: Enable viewing of current status
- Description: The platform enables owners of charging stations to view the current status of their charging stations whether the station is in use or not ("in use - yes/no").
- Priority: Medium
- Actor: Charge Station Owner

**R5**
- Requirement: Enable Adding of charge stations for a particular period
- Description: The platform enables charge station owners to offer their charging stations for use at a particular time and amount of money.
- Priority: High
- Actor: Charge Station Owner

**R6**
- Requirement: Enable Search for available charging station
- Description: The platform enables car owners to search for available charging stations.
- Priority: High
- Actor: Electric Car Owner

**R7**
- Requirement: Enable booking available charge station
- Description: The platform enables car owners to book available charging stations within a certain time interval.
- Priority: High
- Actor: Electric Car Owner

**R8**
- Requirement: Enable viewing statistics
- Description: The platform enables owners of charging stations to view statistics on the usage of their charging stations. Statistics include data from the last 3 months - Booking Revenue per charge station in last 3 months.
- Priority: Low
- Actor: Charge Station Owner

**R9**
- Requirement: Enable cancellation of charging process
- Description: The platform enables owners of charging stations to cancel a charging process that is currently in progress.
- Priority: Medium
- Actor: Charge Station Owner

**R10**
- Requirement: Show available charging stations on a map
- Description: The platform shows available charge stations based on searched zip code on a map on UI.
- Priority: Low
- Actor: Electric Car Owner

**R11**
- Requirement: Payment 
- Description: After the completion of a charging session, the platform calculates the cost and prompts the electric car owner to complete the payment using their preferred method.
- Priority: High
- Actor: Electric Car Owner

# 1.2.2 Description of the domain concepts (domain model)
**Domain Model Diagram (Strategic Design)**  
This diagram contains the Bounded Contexts and Context Maps.

![Untitled Diagram drawio](https://github.com/user-attachments/assets/a68549a5-4aae-4e68-aea3-a7bd25a8a61c)
