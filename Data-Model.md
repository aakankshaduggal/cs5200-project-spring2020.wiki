![Data UML diagram](https://github.com/aakankshaduggal/cs5200-project-spring2020/blob/master/UML/UML.jpg)

The Uml diagram above, defines the relationship between various entities of our schema.


## Users

There are two types of User Types
1. Customer
1. Subscriber

The customer is a type of user with 24hr Pass and Subscriber is a user with Subscription plans and with privileges to update his information. A subscriber can choose to become a Customer but a customer doesn't have the privilege to become a Subscriber.

Apart from the listed usertypes, Admin is a user who can access the complete data model.

The user contains the following attributes
* Id
* Gender
* PhoneNumber
* userType

## Trips

Trip is a domain object which relates a Station and User who has taken a trip from a station_1 to station_2.
Trip has the following attributes.

* Id
* Start_time
* Stop_time
* Trip_duration
* Temperature
* Event
* User_id
* From_station_id
* To_station_id
* Cost_of_trip

## Stations

A Trip is taken between two Stations. Station has the following Attributes

* Id
* Latitude
* Longitude
* name
* Dpcapacity ( bike capacity)  

## Payments

Payments are made when a user completes a trip from a station_1 to station_2. Payment can be made by Cash/Debit/Credit/Paypal. 

Payment has the following Attributes

* id
* Mode of Payment ( Cash/Debit/Credit/Paypal )

## Cost Of Trips

The cost of Trip is the amount paid by a user when he completes a trip from station_1 to station_2. Cost_of_Trips captures the information of both fields Trip and Paymemnts.

Cost_of_trip has following attributes

* Id
* trip
* payment
* ammount

### User to User relationship

In our data model, there are two types of Users, Customers, and Subscribers.
Subscriber has the privilege to become a Customer by canceling his subscription plan whereas the customer doesn't have the privilege to become a Subscriber. He needs to Contact the admin.

### User to Domain object relationship
 
* User creates a trip from station_1 to Station_2 between specific start and stop time. 

* Trips are created between station_1 to Station_2

* Payment is made when a user completes a trip between two stations

### One to Many Relationship

A user can take many trips between any two stations. Hence One user can be associated with many trips

Many Trips can be made between two stations. Hence One station can be associated with many trips.

### Many to Many

A completed trip can be paid through many modes of payment. Also one mode of payment can be used by many users who have taken multiple trips. Hence Many modes of payment are associated with Trips.

To reify this relationship we have used Cost_of_trips.
For every payment, there is some amount associated with it. Hence capturing the relationship between trips and payments in cost_of_trips helps to reify the many to many relationships in the data model.

For every mode of payment associated with the trip, a record is stored in the cost_of_trips with the associated amounts.
Hence the relationship between cost_of_trip is One to Many and every record stored in the cost_of_trips is associated with different modes of payment, hence the relationship between cost_of_trip and Payment is Many to One.

### Generalisation 

Subscriber and Customers are Generalised/Inherited from Users.

### Enumeration

* There are 4 different types of Payment ( Cash/Credit/Debit/Paypal )

* The Subscriber can have any Occupation (Doctor/Lawyer/Enginner/Architect/Student)











