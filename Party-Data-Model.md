**Sandeep Rajput Data**
```Json
{
  "name": "Sandeep Rajput",
  "mobileNo": "8461096776",
  "gender": "M",
  "height": "5.6",
  "weight": "63",
  "email": "sandeep.rajput@hotwaxsystems.com",
  "address": [
    {
      "name": "Sandeep Rajput",
      "houseNo": "E-16",
      "streetAddress": "Kabir Khedi",
      "area": "Shukhliya",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452010",
      "addressType": "Home"
    },
    {
      "name": "Malwa Institute of Technology",
      "Address": "Nipaniya, By-Pass",
      "area": "Jhalariya-Indore By-Pass",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452016",
      "addressType": "UG College"
    },
    {
      "name": "Hotwax Systems",
      "houseNo": "80",
      "streetAddress": "Scheme Number 78",
      "area": "Part II, Vijay Nagar",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452010",
      "addressType": "Office"
    }
  ]
}

```

**Vikarant Patil Data**

```Json
{
  "name": "Vikrant Patil",
  "mobileNo": "8982857524",
  "gender": "M",
  "height": "5.11",
  "weight": "52",
  "email": "vikrantpatil732@gmail.com",
  "address": [
    {
      "name": "Vikrant Patil",
      "houseNo": "E-50",
      "streetAddress": "Kabir Khedi",
      "area": "Shukhliya",
      "city": "Indore",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "452010",
      "addressType": "Home"
    },
    {
      "name": "Vikrant Group of Institute",
      "Address": "Mhow",
      "area": "Borkhedi",
      "city": "Mhow",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "453441",
      "addressType": "UG College"
    },
    {
      "name": "AV Tech Pvt. Ltd.",
      "streetAddress": "Sagor Kuti",
      "area": "Pithampur Industrial Area.",
      "city": "Pithampur",
      "state": "Madhya Pradesh",
      "country": "India",
      "postalCode": "533450",
      "addressType": "Company"
    }
  ]
}
```

***

**How To Learn Data Model with easy Tricks:**

1. Which type of data model we have been reading, has there is a master table named.
	 Like are we reading Party data model, then master table name is Party.
2. Here in that table there is 1 entity named RoleType for the type of party.
3. And what type of party is there for that there is 1 entity “PartRole”
4. Whenever we become 1 entity with a relation of 2 entities, then at the maximum time both the names are connected.
5. Any entity can have more than 1 primary key.
6. Whenever a table represents a many-to-many relationship, it is time-sensitive. It has two failed from the date and thru date.
7. If it is super case sensitive then from date is the primary key.
8. The primary key of any table is important.
9. For contact with any party, there is 1 entity here, contact mech.
10. We can save any type of contact data in that entity. like Postal Address, Telecom Number, etc.

**Query for Sandeep Data:**
```SQL
1. insert into party (party_id,party_type_id,status_id) values ('101','PERSON','PARTY_ENABLED');
```
```SQL
2. insert into person (party_id,first_name,last_name,gender,birth_date,height,weight) values ('101','Sandeep','Rajput','M','1999-10-20',5.6,63);
```
```SQL
3. insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('1011','TELECOM_NUMBER',null), ('1012','POSTAL_ADDRESS',null),('1013','POSTAL_ADDRESS',null),('1014','POSTAL_ADDRESS',null),('1015','EMAIL_ADDRESS','sandeep.rajput@hotwaxsystems.com');
```
```SQL
4. insert into telecom_number (contact_mech_id,country_code,contact_number) values ('1011','+91','8461096776');
```
```SQL
5. insert into postal_address (contact_mech_id,to_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('1012','Sandeep Rajput','Kabir Khedi','Shukhliya',16,'Indore','452010','IND','IN-MP'),('1013','Malwa Institue of Technology','Jhalariya-Indore By-Pass','Nipaniya',36,'Indore','452016','IND','IN-MP'),('1014','Hotwax Systems','Scheme Number 78','Part II, Vijay Nagar',80,'Indore','452010','IND','IN-MP');
```
```SQL
6. insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('101','1011','2001-01-01 00:00:00'),('101','1012','2001-01-02 00:00:00'),('101','1013','2001-01-02 01:00:01'), ('101','1014','2001-01-02 01:00:02'),('101','1015','2001-01-01 00:00:04');
```
```SQL
7. insert into Party_Contact_Mech_Purpose(party_Id,contact_Mech_Id,contact_Mech_Purpose_Type_Id,from_Date) values(‘101’,‘1011’,‘PHONE_HOME’,’2018-01-01 12:00:00.000’),(‘101’,‘1012’,‘GENERAL_LOCATION’,’2018-01-01 12:00:00.000’),(‘101’,‘1015’,‘PRIMARY_EMAIL’,’2018-01-01 12:00:00.000’);
```
**Query for Vikrant Data:**
```SQL
1. insert into party (party_id,party_type_id,status_id) values ('102','PERSON','PARTY_ENABLED');
```
```SQL
2. insert into person (party_id,first_name,last_name,gender,birth_date,height,weight) values ('102','Vikrant','Patil','M','1999-10-20',5.11,52);
```
```SQL
3. insert into party_relationship(party_id_from,party_id_to,role_type_id_to,from_date,party_relationship_type_id) values(‘101’,’102’,’FAMILY_MEMBER’,’2005-01-01 00:00:00.000’,’FRIEND’);
```
```SQL
4. insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('1021','TELECOM_NUMBER',null), ('1022','POSTAL_ADDRESS',null),('1023','POSTAL_ADDRESS',null),('1024','POSTAL_ADDRESS',null),('1025','EMAIL_ADDRESS','vikrantpatil732@gmail.com');
```
```SQL
5. insert into telecom_number (contact_mech_id,country_code,contact_number) values ('1021','+91','8982857524');
```
```SQL
insert into postal_address (contact_mech_id,to_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('1022','Vikrant Patil','Kabir Khedi','Shukhliya',50,'Indore','452010','IND','IN-MP'),('1023','Vikrant Group of Institute','Mhow','Borkhedi',57,'Mhow','453441','IND','IN-MP'),('1024','AV Tech Pvt. Ltd.','Sagor Kuti','Pithampur Industrial Area',90,'Indore','533450','IND','IN-MP');
```
```SQL
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('102','1021','2001-01-01 00:00:00'),('102','1022','2001-01-02 00:00:00'),('102','1023','2001-01-02 01:00:01'), ('102','1024','2001-01-02 01:00:02'),('102','1025','2001-01-01 00:00:04');
```
```SQL
insert into Party_Contact_Mech_Purpose(party_Id,contact_Mech_Id,contact_Mech_Purpose_Type_Id,from_Date) values(‘102’,‘1021’,‘PHONE_HOME’,’2018-01-01 12:00:00.000’),(‘102’,‘1022’,‘GENERAL_LOCATION’,’2018-01-01 12:00:00.000’),(‘102’,‘1025’,‘PRIMARY_EMAIL’,’2018-01-01 12:00:00.000’);
```
