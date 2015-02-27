HealthNet

Team id : EL2213

Team members:


 1. Vinit Deodhar 
Mob : +91-9167679735 
vadeodhar89@gmail.com 

2. Dipti Desai 
Mob : +91-9769041690 
diptidesai89@gmail.com 

3. Akanksha Sinha 
Mob:+91-9892793033 
nakanksha@gmail.com


Under the guidance of
Dr Amit Sengupta

Title: HealthNet

Abstract

Objectives to be accomplished:
1. To connect various peers involved in healthcare delivery process using information and communication technologies and to allow transfer of information between them.
2. To create a system that will allow efficient handling of clinical emergency situations.
3. To administer healthcare remotely using communication technologies.
4. To create electronic portable health records accessible from any place at any time.
5. Provide healthcare to a patient through more communication and fewer number of visits.

Beneficiaries:
The proposed system is designed to provide services for various entities involved in public sector healthcare specifically for India. In general this would work in context of healthcare of any developing country.

Background
In public sector there are three levels of health care delivery facilities available in India: 
1. Primary: These consist of health workers working in their local communities. Typically health workers are not medically qualified. ie. They are not formally educated. 
2. Secondary: These consist of clinics run by doctors. Doctors are medically qualified. However clinics lack infrastructure and facilities to treat serious cases. 
3. Tertiary: These consist of large hospitals which include enough infrastructure and facilities to treat serious cases. Moreover there are specialist doctors from various fields. e.g. Surgeon, Gynaecologist 


Problems faced by a developing economy like India: 

1. The distribution of these facilities is not uniform. Tertiary facilities are mainly available in big cities. Secondary facilities are available even in small towns. But in many rural areas, people have access to only primary facilities. 
2. Lack of efficient emergency referral system. 
3. Lack of epidemic tracking and handling system.


Statement of problem
To develop a system to enable communication between various entities present at various levels of hierarchy of healthcare delivery. To put in place a system which efficiently offers a patient emergency referral and remote healthcare facilities using information technology.

Research
Present methods of tackling the problem
Throught the world many efforts have been done to exploit information technology for medical applications. We list two applications with similar focus as that of healthnet.
1)	Dokoza system is an innovative cost effective interactive real-time mobile system for fast-tracking & improving critical services to the broader majority. The system has been developed in South Africa for use initially in HIV/AIDS and TB treatment. The system involves the use of SMS& cell phone technology for information management, transactional exchange & personal communication. The cell phone makes use of a regular issue SIM card across any existing cell phone network. The system standard is normal SMS text messaging and therefore does not require special additional SIM software or downloading of templates for interacting. Dokoza back-end system is extensively rules based for intelligent interaction to build capacity for health workers with little knowledge.

Furthermore, Dokoza back-end system is easily integrated with all existing hospital systems(such as the National Lab)and Dokoza can also be accessed in real-time via PC web, laptop, PDA, Smart phone, Palmtop and is able to interact with fax and email.

2)	Sehat Saathi, a rural telemedicine system is being developed at Media Lab Asia research hub at IIT Kanpur. It can be used to extend medical care to patients in the remote parts of the country. The model provides for front-end contact through a suitably trained non-medical professional; back end support from doctors, pathologists and other health professionals for diagnosis and treatment; use of digital technology to achieve objects; and dissemination of information on health and disease through digital means. Media Lab Asia has taken up a project with AIIMS for use of handheld computers (palm-tops) for healthcare data collection and planning.

Properties of healthcare delivery in India:

1. Primary healthcare facilities are available in most of areas both urban and rural.
2. Tertiary healthcare facilities are only available in metropolitan cities or big towns.
3. Health records are stored on paper. No effort exists at national level for electronic storage of public health records.
4. Poor facilities exist for emergency referrals.
 
Alternate Solution
Some characteristics of a possible alternate form of a solution are: 
1. Patients can enter data about their medical condition through their own phones as opposed to healthworkers in the proposed solution. This would prevent a visit to healthworker. However ensuring accountability would be difficult.
2. For an emergency referral, patients of relatives can lookup hospital list from their cell phones using sms technology and manually choose the best hospital. This would increase the accessibility 

Proposed Solution
The workflow of the proposed solution is as follows:
1. A patient who does not have access to specialist doctors can approach local health worker. Healthcare workers would be equipped with a tablet/mobile phone. Whenever a patient approaches a health worker, he or she will fill out a questionnaire about the symptoms of the patient on the phone. Images of affected area can be taken. The location of the patient is captured through GPS. This data is uploaded to a server.
2. A specialist doctor logs in through the interface OpenMRS, view the data/images of a patient. He can give a diagnosis, suggest a treatment or else refer the patient to a hospital. (Nearest hospital can be suggested automatically). The health worker receives doctor’s report to his or her phone.
3. A doctor can at any time makes changes to the questionnaire and request more specific information. Along with the current case details doctor will also have access to medical history of the patient. Diagnosis can be also sent to patient’s phone(if it exists) through sms and thus it will save further visit to the health worker.
4. Aggregate data present in the server can be queried to detect and analyse patterns in epidemic outbreaks to retrieve statics of a particular form. This will help to develop better strategies to control epidemics.
 
•	Application will contain different forms related to different concerns. Health workers will take input from Patient. Health Worker will send the input to the server from the application.
•	Emergency Referral is one of the interesting feature of the application that will guide patient to the doctor in case of emergency.


 

•	Save and upload to the server option will save the patient’s information on the server. Doctor will log onto the OpenMRS site to check the patient’s status. Open MRS interface at doctor’s side will look like this:
 


Novelty of Approach
Our approach relies upon the ever advancing and computing and communication technology. With the inception of web 2.0, it is time to push forward health 2.0 which is a system that exploits information and communication technologies.
 These technologies are the core of a learning system that is designed not only to improve clinical outcomes, but the health delivery process itself.
System has patients folders which is a valuable tool for maintaining, analyzing and interpreting the enormous data. Our approach seek to achieve:
(a) Increased quality of primary healthcare services.
(b) Increased efficiency of service care with an adequate referral and remote consultation system.
(c) Improved epidemiological surveillance and control.
(d) Unification of existing solutions to create a complete solution. This is achieved by providing an interface to the system which enables exchange of medical data and allowing other systems or work in cooperation with healthNet.

The “HealthNet” strategy seems to be a right intervention in terms of basic preventive methods. HealthNet is presented by practical, scientifically sound and socially acceptable methods and technology, which is universally accessible to individuals, family and the community through their full participation and at the cost they can afford. HealthNet can be made transparent and easily accessible by the implementation of our approach.

Technical Report:

1.	Components related to our solution: 

A.	OpenMRS				
OpenMRS is a collaborative open source project to develop excellent software to support the delivery of health care in developing countries.
OpenMRS describes all the data items that can be stored in the system such as clinical findings, laboratory test results or socio-economic data. It facilitates sharing of case study of patients between projects and sites. 

An important feature of OpenMRS is its modular construction which allows the programming of new functions without modifying the core code. OpenMRS is web based but can be deployed on a single laptop or on a large server and runs on Linux, Windows or Mac OS X.
Other key features of OpenMRS
•	Built on the MySQL database  
•	Programmed in Java
•	Includes tools for data export and reporting
•	Versions currently exist for HIV/AIDS, Drug resistant TB, primary care and oncology
•	Supports open standards for medical data exchange including HL7, LOINC and IXF
Currently being tested:
•	Tools for data synchronization between systems connected by slow or unreliable internet
•	User interface improvement
•	Links to cell phone based data collection and messaging tools using SMS

B)	Android

Android is an operating system for mobile devices such as smartphones and tablet computers. It is developed by the Open Handset Alliance led by Google.
Features
•	Handset layouts
•	Storage
•	Connectivity
•	Messaging
•	Multiple language support
•	Web browser
•	Java support
•	Media support
•	Streaming media support


Technical aspects of the proposed solution
The solution involves the following components to in installed on their respective platforms
•	HealthNet client: 
It is developed by Health-net Team and runs on Android platform. It is an interface of the system for the Health-workers. Health-workers can fill up different forms and upload them to the server and retrieve results from the server using Health-net client app. 

•	HealthNet Server
It is a module developed to run on OpenMRS. Functionality provided by servers are accepting data from client, storing them into database, providing an Interface to the Specialist Doctor, receiving their diagnosis and forwarding it to the SMS Gateway which sends it to the Patient.

•	SMS Gateway
An SMS gateway is a telecommunications network facility for sending or receiving Short Message Service (SMS) transmissions to or from a telecommunications network that supports SMS. Most messages are eventually routed into the mobile phone networks. Many SMS gateways support media conversion from email and other formats.

 

 Technical Specification:

     







                  

                                                                                     

