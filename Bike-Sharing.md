Bike Sharing is the modern approach for traditional bike rentals that eradicates the entire process. From the membership, picking up the bike, dropping and rental everything is monitored using the application. This is a very simple way of renting a bike where the user can pick up the bike from the nearest dock and can drop it to any other available location across the city. There are more than 500 bike-sharing apps around the world and own thousands of bikes. This not only allows one to get affordable bikes but also has a major role in reducing the traffic and keeping the environment safe. Besides being so user and nature friendly, the features of the dataset for bike-sharing systems are very interesting to research on. Contrary to the transport services like the local trains or buses, the time taken from destination 1 to 2 is explicitly recorded by these systems. This special quality of the bike-sharing systems turns it into a Virtual Sensor Network that can be further used in monitoring the mobility across the city. Also, many important events can be detected using this data.



### Dataset

The dataset has been taken from [Kaggle](https://www.kaggle.com/yingwurenjian/chicago-divvy-bicycle-sharing-data#data.csv). This dataset has been shared by Divvy. There are a total of 23 columns in this dataset:

1. trip_id : ID attached to each trip taken
1. year : year
1. month : month
1. week : week No.
1. day
1. hour
1. usertype : "Customer" is a rider who purchased a 24-Hour Pass;
1.  "Subscriber" is a rider who has a Subscription Plan - Monthly / Yearly / Quarterly
1. gender
1. start time : day and time trip started, in CST
1. stop time : day and time trip ended, in CST
1. trip duration : time of trip in minutes
1. temperature
1. events
1. from_station_id : ID of station where trip originated
1. from_station_name : name of station where trip terminated 
1. latitude_start : station latitude
1. longitude_start : station longitude
1. dpcapacity_start : number of total docks at each station
1. to_station_id
1. to_station_name
1. latitude_end
1. longitude_end
1. dpcapacity_end : number of total docks at each station

> Check the [Data Model](https://github.com/aakankshaduggal/cs5200-project-spring2020/wiki/Data-Model) Page for further understanding of the data.




