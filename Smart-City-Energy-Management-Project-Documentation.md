# 1. Smart City Energy Management System
# 1.1 Summary

**Smart City Energy Management System** leverages digital technologies to monitor, analyze, and optimize energy usage across urban areas. It offers a centralized view of residential heating sources—including gas, electricity, and heat pumps—providing valuable insights for city planners and citizens. 
The platform, designed as a cloud-based solution using microservice architecture, enables city planners to access detailed energy data at the household level and aggregated metrics at neighborhood or district levels. This supports data-driven decisions for infrastructure planning, sustainability initiatives, and policy formulation.
Citizens benefit from transparency and engagement by accessing neighborhood-level heating data and contributing by updating their home's heating system information, fostering a collaborative approach to energy efficiency and smart city development..

The Platform is a microservice, developed using **Springboot Framework**, **Java** and uses **PostgreSQL** Database for data persistence. 

# 1.2 Functionality
# 1.2.1 Functional requirements

**R1**
- Requirement: User Registration
- Description: The platform enables the registration of city planners and citizens with the necessary details like name, email ID and telephone number.
- Priority: High
- Actor: City Planners, Citizens

**R2**
- Requirement: User Authentication
- Description: The platform enables the authentication of city planners and citizens to log in based on roles.
- Priority: High
- Actor: City Planners, Citizens

**R3**
- Requirement: Add Residential Building and Heating source details
- Description: The platform enables the city planners to add new residential buildings with associated heating sources (gas, electricity, heat pumps, etc.).
- Priority: High
- Actor: City Planners

**R4**
- Requirement: Edit Residential Building and Heating source details
- Description: The platform enables city planners to update or delete residential building and heating system data.
- Priority: Medium
- Actor: City Planners

**R5**
- Requirement: Enable Viewing of energy consumption for individual buildings
- Description: The platform enables city planners and citizens to view detailed energy consumption and heat source data at an individual building level.
- Priority: High
- Actor: City Planners, Citizens

**R6**
- Requirement: Enable viewing of neighborhood-level heating system distribution
- Description: The platform enables city planners to view neighborhood and regional heating consumption data for city planners.
- Priority: Medium
- Actor: City Planners

**R7**
- Requirement: Enable energy consumption reports (UI)
- Description: The platform enables city planners and citizens to generate reports and visualizations on energy usage.
- Priority: High
- Actor: City Planners, Citizens

**R8**
- Requirement: Add or Edit Heating Source data for individual buildings
- Description: The platform enables citizens to add or update heating system information for their own home.
- Priority: High
- Actor: Citizens

**R9**
- Requirement: Enable comparison of personal energy usage with neighborhood averages
- Description: The platform enables citizens to compare personal energy usage with neighborhood averages.
- Priority: Medium
- Actor: Citizens

**R10**
- Requirement: Receive energy optimization recommendations
- Description: The platform enables citizens to receive energy optimization recommendations based on real-time data.
- Priority: Low
- Actor: Citizens

**R11**
- Requirement: Enable Data Validation 
- Description: The platform must ensure data validation to prevent unauthorized changes.
- Priority: High
- Actor: City Planners, Citizens

# 1.2.2 Description of the domain concepts (domain model)
**Domain Model Diagram (Strategic Design)**  
This diagram contains the Bounded Contexts and Context Maps.

![Domain](https://github.com/user-attachments/assets/b4f1adbb-0d0a-4189-8e9b-b8299990d324)


**UML Diagram**

![Smart City](https://github.com/user-attachments/assets/dffac4f4-852b-4983-aae5-f439e513851f)


# 1.2.3 Tactical Designs

![TacticalDesign](https://github.com/user-attachments/assets/d20d162d-b0ac-4ca3-8691-f8107cfdb4d9)
![Energy Optimization Tactical Design2 drawio](https://github.com/user-attachments/assets/0d03bebf-a422-443d-ae9e-45b76c12091f)
![user-management-tactical design](https://github.com/user-attachments/assets/acce129a-9c57-4bd2-b35d-a087d04bdac1)
![EnergyManagment2](https://github.com/user-attachments/assets/20507d1b-4951-4997-9f7a-abd92ea3b46f)
![EnergyAnalysis](https://github.com/user-attachments/assets/7d884b43-d0f7-4ea5-8f17-08e7e70475f9)









# 1.2.4 Domain Story Telling (Smart City Energy Management)

![domain_story](https://github.com/user-attachments/assets/b6654b2e-6ee1-4162-b2b2-9f44cfe7b50a)

# 1.2.5 Class Diagrams

- [City Management Service Class Diagram](https://github.com/BhanuPDas/smart-city-energy-management/blob/main/diagrams/city-management-service.png)
- [Energy Management Service Class Diagram](https://github.com/BhanuPDas/smart-city-energy-management/blob/main/diagrams/energy-management-service.png)
- [Energy Optimization Service Class Diagram](https://github.com/BhanuPDas/smart-city-energy-management/blob/main/diagrams/energy-optimization-service.png)
- [Energy Analytics Service Class Diagram](https://github.com/BhanuPDas/smart-city-energy-management/blob/main/diagrams/energy_analytics_service.png)
- [User Management Service Class Diagram](https://github.com/BhanuPDas/smart-city-energy-management/blob/main/diagrams/user-management_diagram.png)

# 1.3 Architecture design
The architecture diagram for Smart City Energy Management applications is as follows:

![Architecture](https://github.com/user-attachments/assets/fd734ce8-ba61-4bf9-8c46-a9c3b0807945)


# 1.4 Implementation
# 1.4.1 Technologies

The following technologies are used to implement Smart City Energy Management microservices.
1. **Springboot** (version:3.4.5)
2. **Java** (version:21)
3. **Maven** (version:3.9)
4. **PostgreSQL** (version:17.5)
5. **Typescript**
6. **Docker**
7. **Thymeleaf**

# 1.4.2 Solution Architecture

![SolutionArchitecture](https://github.com/user-attachments/assets/829b39c2-d3c7-4853-8a70-db0f48a0ed12)

