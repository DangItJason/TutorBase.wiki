This is an overview of the front end structure of the folders. 
To navigate to this folder go to 'cd /TutorBase/client/src/components ' 

## clientFlow ##
##### This folder is for the booking process. All information are initiated with FormParent and in each following step the booking data will be selected by the client. ######
- SelectSubject.js
  - step1: selects the subject of the class (ex. CSCI, MATH)
- SelectClass.js 
  - step2: selcts the class from pool of class 
- SelectTutor.js
  - step3: selects from the tutors available for that class
- selectDateTime.js
  - step4: selects the date and time the client want to be tutored from the tutor's available time. 
  - uses [toast UI](https://github.com/nhn/toast-ui.react-calendar) (mobile friendly)
- BookMeeting.js
  - step5: submits the meeting using the toast UI calendar function. 
  - used submit.js under toast folder. 

## dashboard ##
##### This is the dashboard - the page the user enters when they first log in. There are two types of dashboards - a client one and a tutor one. When each user registers they automatically have both of these and can switch freely. #####
- client 
  - clientDashboard.js
  - Panel.js 
  - Sidebar.js 
- tutor 
  - TutorDashboard.js
  - Panel.js
  - Sidebar.js

## tutorCard ## 
##### #####

## Login ## 
##### login screen #####

## signup ##
##### sign up screen (through RPI CAS system) #####