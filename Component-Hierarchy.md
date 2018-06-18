
# React Component Hierarchy
## Functional Component Hierarchy

* `Root` 
  * `App`
    * `LandingPage`
    * `MainPage`

## LandingPage

### LandingQueryLocation
![](https://github.com/maya-rosmarin/TravelAgent/blob/master/assets/wireframes/Landing_1_Location_Query.png)

### LandingQueryDuration
![](https://github.com/maya-rosmarin/TravelAgent/blob/master/assets/wireframes/Landing_2_Duration_Query.png)

### LandingQueryBudget
![](https://github.com/maya-rosmarin/TravelAgent/blob/master/assets/wireframes/Landing_3_Budget_Query%20.png)

**Note:** All other components are rendered inside `MainPage`
## TagBar
* `TagBar`
  * `Components:`

## DailyItinerary
  * `DailyItinearyIndexContainer` + `DailyItinerary`
    * Route: `/#/itinerary/:itinerayId/day/:dayId`
    * State: `restaurants`, `lodging`, `attractions`
    * Components:
      * `DailyItineraryIndexItem`
        * State: `restaurant[:id]`

![](https://github.com/maya-rosmarin/Remembr/blob/master/app/assets/images/Wireframes/Itinerary%20.png)

## Session 
* `SessionFormContainer` + `SessionForm`
  * Route `/` (modal)
  * State: `errors.login`

![](https://github.com/wjoeyu/mamba/blob/master/wireframes/Session.jpg)





