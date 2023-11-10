# Deliverable 1: Project definition and Software Requirements Specification 

## 1. Introduction 

### 1.1 Purpose

There is no space on the net that provides the appropriate tools to people who, without being linked to a company, can offer assistance services to people in their homes, and no company provides the facility to easily schedule these services, but instead maintains complicated procedures for access them. Therefore, we will develop a website where people can publish the services they offer independently and customers the easiest way to hire them. 


### 1.2 Scope

The name of our service is Agendame, a web application that will enable the publication of assistance services to freelancers registered on the platform, these publications can be seen by potential clients who visit Agendame. If the client decides that he is interested in acquiring a specific service, he can do so by reserving during the freelancer's available hours. 

The main benefit of our application is the implementation of a geolocation utility in which the freelancers available at the moment in a general area will be displayed so that clients hire the freelancer near their location. The objective of our service is to give small freelancers from the tertiary sector of the economy the opportunity to promote their work and be able to be hired. Finally, the goal is to ensure that a significant number of small freelancers can provide their support services to potential clients of the platform. 


### 1.3 Product Overview 

#### 1.3.1 Product Perspective 

The web application interacts with two external systems to fulfill some functionalities, which are described below. 

**Google Maps Platform:** A set of services and tools offered by Google for developers, allowing the integration of maps and functions in applications, websites, and services. In Agéndame users will see a map provided by google maps platform with a data set on it. 

**Email API:** Allows the automation and management of the process of sending and receiving emails from applications. The email sent from Agéndame will be used to send a security code to clients to confirm the identity of the freelancer at the time they start receiving the service. 


The software, in turn, complies with some restrictions for its operation, which are mostly linked to hardware and software limitations. Some restrictions are: The platform cannot be used by more than fifty users simultaneously; External software used for some features must be exclusively free to use; Load times in the app must be less than ten seconds. 


#### 1.3.2 Product Functions

The system will recognize two types of users, freelancers and clients, each with different functions that are described below. 

The freelancer has the possibility of making a single publication to present himself as a freelancer with all the services he can perform. He will have a calendar where he will mark the available hours that he manages and in turn will visualize the contracts that he has to carry out. From the requests he has available, the freelancer can decide whether to accept or reject the service request. 

The client can navigate through an interface where the freelancers will be displayed along with the services. In the interface the client can classify and filter each publication. The client has a second interface where a map with different points representing each available freelancer will be observed, so the client can hire the freelancer closest to the location or general area of it. 

In addition to having functions, freelancers and clients have conditions to perform certain actions within the platform. The freelancer must confirm her identity by completing a form provided by the platform. To contract the service of a freelancer, the client must do so by reserving a space in the freelancer's schedule and sending the request, and in the event of a service cancellation, the client must do so at least 2 hours in advance of the Estimated time for the start of the service.   



#### 1.3.3 User Characteristics

Agéndame is oriented to two types of target audience. Freelancers are people with knowledge and experience in the different areas covered by assistance services, for example plumbing, carpentry, painting, etc. They work independently providing services in the areas described above. The clients are people ranging from young adults to the elderly who have a minor need that they must solve quickly, for example, fix the sink, fix the door lock, or walk the dog, etc.  


#### 1.3.4 Limitations 

**Safety and security considerations:** Agéndame takes the necessary measures to guarantee the safety of its clients at the time of contracting a service, but it is not possible to guarantee one hundred percent of their security, therefore the client must take their own actions for your safety and care. 

**Criticality of the application:** In the event of a critical failure in the web application, it must be considered that it does not have sufficient resources to resolve it in an adequate time, therefore, the web application may be down for a long time. 

**Regulatory policies:** Standard regulations defined by the Colombian state, Personal Data Protection Law, Law 1581 of 2012, apply. 


### 1.4 Definitions

**Service:** Action, activity or task carried out by an experienced person with the purpose of satisfying a need, desire, or requirement of another person. 

**Support Services:** A variety of services provided to help people solve problems or perform specific tasks in situations where outside support is needed in a short period of time. 

**Freelancer:** Independent professional who works for himself and offers his skills and services to different clients. 

**Client:** Person, who acquires products, services, or advice from another individual, generally in exchange for payment or compensation. 

**Geolocation:** Process to determine and record the precise geographic location of an object or person using different technologies. It involves tracking and recording the geographic position of something on a map. 

**Contract:** A legally binding agreement between two or more parties that establishes the terms and conditions under which a transaction, service, exchange or commitment will take place.  



## 2. References

The focus of Agenda is to solve the problems that arise in a home through the provision of services by experienced and certified people who work independently, therefore this approach is strengthened below with the presentation of several related references.

(https://www.taskrabbit.com/) -> Page that works by publishing tasks and offering freelancers. There are other similar alternatives

(https://www.claro.com.co/personas/servicios/innovacion/t-resuelve/multiasistencia/) -> Assistance services for different needs, depending on the service is 24 / 7

(https://vivetranquilo.co/pagina/nosotros) -> Page similar to the previous one

(https://www.larepublica.co/empresas/por-lo-menos-una-vez-al-ano-las-personas-hacen-reparaciones-a-su-hogar-2247936) -> Problem

(https://www.interempresas.net/Rehabilitacion/Articulos/462690-contratacion-de-servicios-para-hogar-a-traves-de-internet-aumenta-en-ultimo-trimestre.html) -> Statistics and data on the hiring through the internet of a professional for home services

(https://www.timbrit.com.co/) -> Web page with the most similar concept to Agéndame

(https://www.eleconomista.es/actualidad/noticias/12117240/01/23/Timbrit-llega-a-Zaragoza-con-su-app-de-servicios-para-el-mantenimiento-y-la-reforma-del-hogar-.html) -> Article about the previous web page

## 3. Specific requirements

### 3.1 External interfaces

**Sending emails for authentication and notification of requests:** This external interface combines user authentication and request notification into a simple and efficient experience. Users can authenticate their credentials, then schedule appointments by selecting date and time, and receive appointment confirmations via email. 

The most widely used communication protocol between an API and a web page for sending emails is the Hypertext Transfer Protocol (HTTP) or its secure version, the Hypertext Transfer Protocol Secure (HTTPS). 

For example: Mailjet and Elastic Email. 

**Geolocation interface to find nearby people:** The website takes advantage of geolocation to provide a personalized experience. By using this feature, you will be able to find freelancers closest to your current location. 
	 
The communication protocol used between a geolocation API and a web page is the Hypertext Transfer Protocol (HTTP) or its secure variant, the Hypertext Transfer Protocol Secure (HTTPS). 	 

For example: Google Maps Platform, Algolia Places API and Mapbox Geocoding API. 

**MongoDB:** Allows you to access, store and manage data. 

Django does not offer native support for MongoDB, third-party libraries and engines can be used to enable communication. Some of the popular libraries that allow Django to integrate with MongoDB are "djongo" and "mongoengine".

### 3.2. Functions

* **FR01:** The system shall provide the customer with the ability to watch available freelancer information such as personal information, assistance support category, location and availability. 

* **FR02:** The system shall provide the freelancer with the ability to edit their own profile.

* **FR03:** The system shall provide the customer with the ability to filter by type of service. 

* **FR04:** The system shall provide the customer with the ability to create an account-type freelancer with confidential data as Id card number, full name, date of birth, email, phone numer, password, and today's picture.

* **FR05:** The system shall provide the customer with the ability to create an account-type customer with confidential data as Id card number, full name, password, email, phone numer, date of birth, and today's picture.

* **FR06:** The system shall provide the administrator with the ability to create an account-type administrator with private data as Id code, full name, password, email, phone numer, date of birth day, and picture.

* **FR07:** The system shall provide the freelancer with the ability to upload photos of previous work. 

* **FR08:** The system shall provide the freelancer with the ability to watch their own availibility  in a calendar.
 
* **FR09:** The system shall provide the freelancer with the ability to edit their own availibility  in a calendar.  

* **FR10:** The system shall provide the customer with the ability to create an order with date, place, and freelancer. 

* **FR11:** The system shall provide the customer with the ability to edit your personal information such as address, telephone number and profile photo.

* **FR12:** The system shall provide the user with the ability to watch a dashboard analytics of their account.

* **FR13:** The system shall provide the freelancer with the ability to confirm requests generated by customers. 

* **FR14:** The system shall provide the customer with the ability to rate service with optional feedback if and only if the customer has acquired a service from the freelancer.

* **FR15:** After the user registers, the system should provide the user with the ability to sign in to an account. 

* **FR16:** The system should provide the user with the ability to send a notification of confirmation or cancellation or reservation with service information. 

* **FR17:** The system should provide the user with the ability to watch an interactive map with available freelancers. 

* **FR18:** The system should tracking the service status. 

* **FR19:** The system should provide the customer with the ability to search for a bar. 

* **FR20:** After a user completes a service or transaction the system could provide the user with the ability to search that service in an own history. 

### 3.3 Usability requirements

**UR01:** The system must be available when needed.

**UR02:** The system must be easy to use and understand.

**UR03:** The system must be easy to maintain and update.

**UR04:** The system must have a very well-located navigation bar which will be visible to the user as soon as they enter the web.

**UR05:** The system must provide error messages that are informative and end user oriented.

### 3.4. Performance requirements

* The home page should load Whitin 3 seconds under normal network. 
* Search results should be displayed whitin 2 seconds of submitting a query. 
* Login processes should be complete within 5 seconds. 
* The number of terminals to be supported is 1000. 
* The number of simultaneous users to be supported is 50. 

### 3.5 External interfaces

* The system must be able to search for all available freelancers and show it to the user. 
* The system must allow the eliminating, modifying and creating new categories of assistance services. 
* The system will repeatedly consult the database to read information. 
* The system must perform queries based on the user's location. 
* The system must allow control of the accounts created. 

### 3.6 Desing constraints

* The application must be supported in Django. 
* Application must use SQLite and MongoDB as main databases. 
* The system must be compatibility with multiple browsers and devices. 
* Must have the implementation of encryption to ensure user data communications security. 
* Desing the application architecture to handle potential growth in the number of users and services. 
* The design of the application and services must be using the official colors of Agendame. 
* Must be a well-documented design to facilitate future updates and enhancements. 

![image](https://github.com/IsisAmaya/proyecto-agendame/assets/92750321/1a61f8ef-7636-44e7-96b1-7e9dd645d0ee)

## 4. Video

**Link de Youtube:** https://youtu.be/CujnHtfOy6Y

## 5. Project management

**GitHub repository link:** https://github.com/IsisAmaya/proyecto-agendame.git 


