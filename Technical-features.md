# OIPA administrative interface 

It allows the user the control the data flowing into the application. Essentially OIPA allows a user to extract all the publishers and their related XML files -activity and organisation files- and parse them into OIPA as separate objects. Stored objects are accessible via the [Django REST framework](https://www.django-rest-framework.org/). 

![Admin landingpage](https://user-images.githubusercontent.com/961036/52414263-200ace80-2ae4-11e9-8f77-2212c4c589db.png)

The administrative interface guides to user to the following options:

1. IATI Management, allowing the user to manage IATI codelist, required for OIPA to work properly and understand codes used within IATI to be properly processed. Think ISO2 codes for countries, DAC sectors etc. OIPA will not operate as expected without codelists being present. 

2. IATI organisation standard
3. Geographic data
4. Exchange rates
5. Authentication and Authorization (Django native non OIPA options)
6. Sites (Django native non OIPA option)

and in the top bar the user will find the option 'Task queue' which allows the user to plan queue related tasks and directly trigger queue related tasks.



# API
The API allows programatic access for User Interfaces and other applications in need for normalised data. Main format delivered is [JSON](http://www.json.org/), CSV and XML.

![API endpoints](https://user-images.githubusercontent.com/961036/52413831-ec7b7480-2ae2-11e9-8132-c045efa3357a.png)


