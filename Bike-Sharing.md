Bike Sharing is the modern approach for traditional bike rentals that eradicates the entire process. From the membership, picking up the bike, dropping and rental everything is monitored using the application. This is  a very simple way of renting a bike where the user can pick up the bike from the nearest dock and can drop it to any other available location across the city. There are more than 500 bike sharing apps around the world and own thousands of bikes. This not only allows one to get affordable bikes, but also has a major role in reducing the traffic and keeping the environment safe. Besides being so user and nature friendly, the features of the dataset for bike sharing systems are very interesting to research on. Contrary to the transport services like the local trains or buses, the time taken from destination 1 to 2 is explicitly recorded by these systems. This special quality of the bike sharing systems turns it into a Virtual Sensor Network that can be further used in monitoring the mobility across the city. Also, many important events can be detected using this data.
















# Please check the Link below 

[Project Google Doc](https://docs.google.com/document/d/1OfOlq_cJHRGZqu-f5YkQQisS3JNQDMHxzab0DhfH_Lc/edit?usp=sharing)

Users are the members that use the Bike sharing application. Users have attributes id, gender, phoneNumber and user type ( subscriber or user). 

Trips are recorded when users make trips. as Users can take many trips , it is a many to one relationship between user and trip. Trips have attributes id, start_time, stop-time, trip_duration, user, from_station, to_station, cost_of_trip. As the trips are made from one station to another station, the trips are created with the from and to station id's information. As Many trips can exits between stations, the relationship between station and Trips is many to one relationship.

Stations is a domain object object which contains attributes id, name, latitude, longitude, dpcapacity( no of bikes in the station) 

Payments is a domain object which contains attributes id, mode of payment(Cash/Debit/Credit/Paypal). A trip can be paid by any listed modes of payment. So the relationship between Trips and Payment is many to many. 

Reified the many to many relationship between trip and payment by cost of trip and it contains attributes id, trip, payment, amount($). 


