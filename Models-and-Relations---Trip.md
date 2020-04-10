# Trip App
 The Trip App will utilize three different models Trip, Location and Activities.
 These are Admin generated models that users will be interacting within the Trip App.

* **Trip Model**: Displays title of trip, start date and end date of the selected trip 
                  and the location of the trip. This model will also show the details 
                  of both the location model and the activity model.
```
title
locations (ManyToMany) Location Model
activities (ManyToMany) Activity Model
start_date
end_date
```

* **Location Model**: Displays more detailed information about the trip location 
                      including city, state and country. This model is also related to the Group model
                      in that it shares the location details.
```
city
state
country
groups (ManyToMany) Group Model
```

* **Activity Model**: This model displays the activities that will be available for the selected trip. 
                      The activity includes a title, whether the activity is for moms or for kids, a description, 
                      date of the activity and the time it starts.
                      This model is also related to the location model as once an activity is deleted it will 
                      remove the associated location for that instance. 
```
for_kids
for_moms
title
location (ForeignKey) Location Model
description
date
time
```
***
[Models and Relations - Forum](https://github.com/CotripperPlatform/CoTrip/wiki/Models-and-Relations---Forum)