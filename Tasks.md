
## Research
The original approach of the project is left, but at the same time a new route is explored to solve domestic difficulties of various types that the client may have, framed under the name of assistance services, therefore the focus of the platform is both the freelancer like the costumer.

Orient the service as an "*In Driver*", therefore the freelancers that are available at the moment will appear on a map and the client will be able to visualize in an agile way the service of his need.

Below are various web pages related to the project:

(https://www.taskrabbit.com/) -> Page that works by publishing tasks and offering freelancers. There are other similar alternatives 

(https://www.claro.com.co/personas/servicios/innovacion/t-resuelve/multiasistencia/) -> Assistance services for different needs, depending on the 
service is 24 / 7

(https://vivetranquilo.co/pagina/nosotros) -> Page similar to the previous one

(https://www.larepublica.co/empresas/por-lo-menos-una-vez-al-ano-las-personas-hacen-reparaciones-a-su-hogar-2247936) -> Possible problem

___
##  **Sprint planning** 

### **Must have**
* App Web 
* Customer and freelancer  registration 
* Book an assistance service
* Reservation cancellation 
* Service rating 
* Interface visualization of assistance services available 
* Services available according to geolocation 
* Classification and filter of services 
* Freelancer photo 
* Photos of previous work of freelancer
* Analytics

### **Should have**

* Password reset
* Identity confirmation for freelancer
* Accounts administration 
* Login 
* Notification confirmation or cancellation of reservation 
* Interactive map 
* Service tracking 
* Search bar

### **Could have**

* Payment gateway
* Internal chat
* User feedback about the freelancer 
* User service history 
* User's Favorite Freelancers 

### **Won't have**

* Android App
* IOS APP

___

## Functional Requirements Template

|1. Conditions under which a behavior occurs|2. Family of systems, systems or parts of a system|3. The degree of priority|4. The activity|5. The object or objects|6. Conditionality in the object|7. The complementary details |8. Verification criterion (adjustment) of the requirement|
|:----|:----|:----|:----|:----|:----|:----|:----|
| |The system|should|send|an email confirmation| |to the registered user email|within 5 minutes|
| |The system|shall|show|available freelancer information| | | |
| |The system|shall|show|the most closest  available freelancer| | | |
| |The system|shall|provide the customer with the ability to filter|services|type of service| | |
| |The system|shall|create|an account|type freelancer|with private data| |
| |The system|shall|create|an account|type customer|with private data| |
| |The system|shall|provide the freelancer with the ability to upload|a profile photo| | | |
| |The system|shall|provide the freelancer with the ability to upload|
photos of previous work| | | |
| |The system|shall|provide the customer with the ability to create|an order| |with date,place and freelancer| |
| |The system|shall|provide the customer with the ability to cancel|an order| |with date,place and freelancer| |
| |The system|shall|provide the customer with the ability to rate|service| |with optional feedback| |
| |The system|shall|show|a dashboard analytics | | | |
| |The system|should|provide the user  with the ability to reset|password | |with the user email| |
| |The system|should|be able to allow manage from Django|Django Admin| | | |
|After the user registers|The system|should|provide the user with the ability to sing in|an account| | | |
| |The system|should|be able to send from user account|Notification confirmation or cancellation of reservation | |with service information| |
| |The system|should|show |an interactive map| |with available freelancers| |
| |The system|should|tracking |the service status | | | |
| |The system|should|provide the customer with the ability to search|a bar | | | |
|When a user initiates an online payment|The Payment Gateway subsystem|Could|be able to process the payment securely|The payment transaction | | Using encryption and standard security protocols| Whitin 3 minutes|
|When a user clicks on a chat |The Internal Chat subsystem|Could|Provide users with the ability to send text messages|Text messages | |Messages should support basic formatting ||
| After a user completes a project with a freelancer|Freelancer Feedback subsystem|Could|be able to allow users to leave feedback on the delivered work|Feedback forms| |Including a mechanism to report inappropriate feedback|Only users who have previously hired the freelancer are allow|
|After a user completes a service or transaction|User Service History Database|Could|Provide record details of the completed service or transaction|User profile page| |Providing filters to search and sort service history by date, type, or provider||
|After a user interacts with a freelancer's profile|User's Favorite Freelancers subsystem|Could|be able to allow users to add freelancers to their list of favorites|Favorite freelancers list| |Displaying a heart icon or similar visual indicator on each freelancer's profile||



___

## Vision Board

### Vision What is your motivation for creating the product? Which positive change should it birng about?

- Is a service for the general public who has to look for prompt assistance with various services(plumber, carpenter, etc.). It is called "Agendame" and is a web-based application that provides efficient scheduling of appointments. Unlike traditional methods, our service offers a streamlined and user-friendly and quickly platform for both service providers and seekers.

### Target Group Who are the target customers and users?

- Individuals belonging to the tertiary sector of the economy, specifically those who provide one on one services, such as private tutors, barbers, stylists, painters, or plumbers.

- The general public in need of acquiring any of the services offered by freelancers.

- Individuals who do not have a registered Tax Identification Number (RUT).

### Needs Which problem does the product solve? What benefit does it provide?

- Connecting an individual in need of a service with a specialist who provides it.

- Lack of synchronization when scheduling a service, for which we offer the opportunity for the freelancer to input their available work hours, which will be updated based on reservations made by clients.

- Unawareness of qualified personnel to address a user's needs.

- Achieving an optimal reach of clients for the freelancer.

- Product What product is it? What makes it stand out? Is it feasible to develop the product?

- A web catalog that enables the segmentation of services and categorizes them based on their geolocation.

- We provide a more personalized approach regarding the services that, yes, through market research, our product faces limited competition and also addresses a very common issue – finding swift solutions to unforeseen problems or making service appointments more easily in one-on-one scenarios.

### Business Goals How is the product going to benefit the users?

- Achieve enhanced visibility, enabling freelancers to experience an increase in service provision.

- The end-user benefits by having a system where they can discover services that cater to their specific needs.

- Both the freelancer and the end-user will save time in service scheduling/reservation due to a synchronized calendar between them.

- Freelancers will have a system that allows them to offer their services in predetermined locations.

___

## Domain model

![image](https://github.com/IsisAmaya/proyecto-agendame/assets/92750321/aa60d2f7-7062-4b11-97fe-e9fab5081827)

___

## Deployment diagram 

![Deployment diagram](https://github.com/IsisAmaya/proyecto-agendame/assets/100328242/bf2569f0-d2f4-4a1f-a1f9-e1a15e47ce86)

## RDS diagram 
![jpeg](https://github.com/IsisAmaya/proyecto-agendame/assets/92750321/998778a0-6421-4f40-b0a0-fc2ea2444568)

## Component diagram
![class-5555](https://github.com/IsisAmaya/proyecto-agendame/assets/100328242/6dc9c15b-7d5e-4767-b280-58f903beb82e)






