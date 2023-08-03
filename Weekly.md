## Research
The original approach of the project is left, but at the same time a new route is explored to solve domestic difficulties of various types that the client may have, framed under the name of assistance services, therefore the focus of the platform is both the freelancer like the costumer.

Orient the service as an "*In Driver*", therefore the freelancers that are available at the moment will appear on a map and the client will be able to visualize in an agile way the service of his need.

Below are various web pages related to the project:

(https://www.taskrabbit.com/) -> Page that works by publishing tasks and offering freelancers. There are other similar alternatives 
(https://www.claro.com.co/personas/servicios/innovacion/t-resuelve/multiasistencia/) -> Assistance services for different needs, depending on the service is 24 / 7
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

### **Should have**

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
|**REVISAR PARA EL SHOULD*** llena campos de registro en el formulario (email,phone number,id)|The system|should|send|an email confirmation| |to the registered user email|within 5 minutes|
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
| |The system|should|providethe user  withthe ability to reset|password | |with the useremail| |
| |The system|should|be able to allowmanage from Django|Django Admin| | | |
|After the userregisters|The system|should|provide the userwith the abilityto sing in|an account| | | |
| |The system|should|be able to send from user account|Notification confirmation or cancellation of reservation | |with serviceinformation| |
| |The system|should|show |an interactive map| |with availablefreelancers| |
| |The system|should|tracking |the service status | | | |
| |The system|should|provide the customerwith the ability to search|a bar | | | |


___



