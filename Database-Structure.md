**X : Y -> X maps to Y (key/value pair)**

**[ ] -> array**



### **Client DataBase**

DataStructure:


{	

	Email : xxx

	Password : xxx

	Appointments : [appointment_id : [course_id, time, location, tutor_name, price, notes], …, ],

	Past_Appointments: []

}

### **Tutor DataBase**

{

	Email : xxx,

	Password : xxx,

	Appointments : [x : [time, location, client_name, price, notes], … ],

	Past_Appointments: []

	Availability : xxx - yyy,

	Price : xxx,

	Tutor_info : {

		Academic_year : xxx,

		Experience : xxx,

		Language(s) : xxx,
		
}, 

	Courses : [Course_ID1, Course_ID2, ...],

}

### **Class DataBase**

Subject_ID : {

	{

	Course_ID_1 : [tutor_email, … , ],

	Course_Name : String

	},

{

	Course_ID_2 : [tutor_email, … , ],

	Course_Name : String

	},

...

}



