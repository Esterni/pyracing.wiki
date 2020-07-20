# Which function for X data?

Each page on the iRacing Member Site has an associated URL endpoint in the form of `/GetSomeData` that is responsible for returning the data, in JSON format, to be styled and displayed. Each function listed here interacts with 1 of those endpoints, returning some kind of data.


**Note**: While some of these endpoints reveal data that can't be found anywhere else, others return such little information that you might wonder why they exist at all. Every iRacing page has an endpoint that delivers data, but not all endpoints have an associated webpage.  **Our goal is only to provide easy access to them, not make sense of them.**



# Functions
_Parameters are in tables and listed in the order of their position._
If you see `kwarg=(constants)` as an argument, it is referring to `pyracing.constants.Class.values` where `Class` = kwarg and `values` = possible iRacing values for that kwarg field.



- [Which function for X data?](#which-function-for-x-data)
- [Functions](#functions)
  - [active_op_counts()](#active_op_counts)
  - [all_subsessions()](#all_subsessions)
  - [car_class_by_id()](#car_class_by_id)
  - [career_stats()](#career_stats)
  - [yearly_stats()](#yearly_stats)
  - [current_seasons(only_active=1, fields)](#current_seasonsonly_active1-fields)
  - [driver_stats(#todo)](#driver_statstodo)
  - [event_results(#todo)](#event_resultstodo)
  - [irating()](#irating)
  - [license_class()](#license_class)
  - [ttrating()](#ttrating)
  - [last_races_stats()](#last_races_stats)
  - [last_series()](#last_series)
  - [member_cars_driven()](#member_cars_driven)
  - [member_division()](#member_division)
  - [member_subsession_id_from_session()](#member_subsession_id_from_session)
  - [my_racers()](#my_racers)
  - [next_event()](#next_event)
  - [next_session_times()](#next_session_times)
  - [personal_bests()](#personal_bests)
  - [private_results()](#private_results)
  - [race_guide(#todo)](#race_guidetodo)
  - [race_laps_all()](#race_laps_all)
  - [race_laps_driver()](#race_laps_driver)
  - [season_from_session()](#season_from_session)
  - [season_standings()](#season_standings)
  - [series_race_results()](#series_race_results)
  - [stats_chart()](#stats_chart)
  - [subsession_data()](#subsession_data)
  - [team_standings()](#team_standings)
  - [total_registered_all() # Broken at the moment](#total_registered_all--broken-at-the-moment)
  - [world_records()](#world_records)



## active_op_counts()
| Args/Kwargs | Description |
|:---|:---|
|`count_max=250`|Sets the max number of results returned.
|`include_empty='n'`| Set to `'y'` if empty results should be included. (y/n)
|`cust_id=None`| Unknown purpose.





## all_subsessions()
Returns all subsession IDs related to the one provided. (IDs for the other splits)

| Args/Kwargs| Description |
|:---|:---|
`subsession_id`| Any subsession_id





## car_class_by_id()
Returns CarClass data by provided a CarClassID.
| Args/Kwargs| Description |
|:---|:---|
`car_class_id=0`| Default of 0; Which car_class to retrieve.





Returns a master `car_class` that lists all other classes in the `cars_in_class` attribute containing the `class_name` and `class_id`. Inputting a specific
## career_stats()
Returns driver’s career stats as seen on the [driver profile page](https://members.iracing.com/membersite/member/CareerStats.do).

| Args/Kwargs| Description |
|:---|:---|
`cust_id` | Which driver’s stats to return.





## yearly_stats()
Returns the breakdown of career stats by year, as seen on the driver profile page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s stats to return.





## current_seasons(only_active=1, fields)
Returns data about every season. A SeasonID is unique to a series for a specific year:quarter, so in 1 year a series will have gone through 4 different SeasonIDs.

| Args/Kwargs | Description |
|:---|:---|
`only_active=1` | `1` returns seasons that are currently active. `0` returns all previous seasons.
**field kwargs** | See table below for available boolean kwargs to toggle which fields you want to ignore.

**Fields table:**
*Setting any of these kwargs `=False` will hide that field in the returned data*
<table>
<tr>
    <td>series_short_name</td>
    <td>cat_id</td>
    <td>season_id</td>
    <td>year</td>
</tr>
<tr>
    <td>quarter</td>
    <td>series_id</td>
    <td>active</td>
    <td>license_eligible</td>
</tr>
<tr>
    <td> only_active </td>
    <td> is_lite </td>
    <td> car_classes </td>
    <td> tracks </td>
</tr>
<tr>
    <td>start</td>
    <td>end</td>
    <td>cars</td>
    <td>race_week</td>
</tr>
<tr>
    <td>category</td>
    <td>series_lic_group_id</td>
    <td>car_id</td>
    <td></td>
</tr>

</table>





## driver_stats(#todo)
Returns a list of drivers that match the given parameters. This is the backend source for /DriverLookup.Do AKA 'Driver Stats'. This function can be used to search drivers by name. It is the easiest method to obtain driver information.

| Args/Kwargs| Description |
|:---|:---|
`search='null'`|        Accepts a drivername in string format(e.g. 'Driver+Full+Name5')
`friend=None`|          Accepts a `cust_id` and filters results to only their friend list.
`watched=None`|         Accepts a `cust_id` and filters results to only their watched list.
`recent=None`|          Accepts a `cust_id` and filters results to only their recent? list. (Don't know what this means yet.)
`country='null'`|       Accepts a country code from `(constants)` filtering results to only that country.
`category=(constants)`| Selects the race discipline. (Default is road)
`class_low=None`|       Return results => license class
`class_high=None`|      Return results <= license class
`irating_low=None`|     Return results => irating
`irating_high=None`|    Return results <= irating
`ttrating_low=None`|    Return results => ttrating
`ttrating_high=None`|   Return results <= ttrating
`starts_avg_low=None`|  Return results => starts_avg
`starts_avg_high=None`| Return results <= starts_avg
`finish_avg_low=None`|  Return results => finish_avg
`finish_avg_high=None`| Return results <= finish_avg
`points_avg_low=None`|  Return results => points_avg
`points_avg_high=None`| Return results <= points_avg
`inc_avg_low=None`|     Return results => incidents_avg
`inc_avg_high=None`|    Return results <= incidents_avg
`num_results_low=1,`|   Sets first row to return. (not zero-indexed. 1 here equals the first entry.)
`num_results_high=25,`| Sets last row to return. (not zero-indexed. 1 here equals the first entry.)
`sort=(constants)`|     Column of data that the list should be sorted by.
`order=(constants)`|    Which direction to sort the data.
`active=1`|             *Should* let you see non-active drivers with `0`, but appears that iRacing does not allow it.
`cust_id=None`|         Does not affect returned data






## event_results(#todo)
Returns a list of event results as seen from iRacing's [My Series Results](https://members.iracing.com/membersite/member/results.jsp). Contains the summary information about the results of the event. For detailed information about a specific session, see: [subsession_data()](#subsession_data).

| Args/Kwargs| Description |
|:---|:---|





## irating()
Utilizes the stats_chart class to return a list of iRating values that are used in the /CareerStats charts.
Accessing irating.current() will give the most recent irating of a user.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s stats to return.
`category`|Selects the race discipline.





## license_class()
Utilizes the stats_chart class to return a list of license values that are used in the /CareerStats charts.
See the LicenseClass class for how to further use this data.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s stats to return.
`category`|Selects the race discipline.





## ttrating()
Utilizes the stats_chart class to return a list of ttrating values that are used in the /CareerStats charts.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s stats to return.
`category`|Selects the race discipline.





## last_races_stats()
Returns stat summary for the driver's last 10 races as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.




## last_series()
Returns a summary of stats about a driver's last 3 series as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.




## member_cars_driven()
Returns which cars (list of `car_id`s) the member has driven.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.




## member_division()
Returns which division the driver was in for the specified season_id. ("was" because a season_id can be a season that has concluded)

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.




## member_subsession_id_from_session()
Returns which subsession_id that a member was in from a given session_id.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver to return.
`session_id`| Which session the driver was in




## my_racers()
Returns friends list for the person logged in. (gold star for least useful)

| Args/Kwargs| Description |
|:---|:---|
`friends=1`|
`studied=1`|
`blacklisted=1`|




## next_event()
Returns information about the next event (from the requested time) for the series_id.

| Args/Kwargs| Description |
|:---|:---|
`series_id`|
`event_type=(constants)`| Default is Race
`date=(constants)`| Default is time that rounds down until hitting a 5 min interval. 




## next_session_times()
Returns the next 5 sessions with all of their attributes: start time, registered drivers, session parameters, etc.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|





## personal_bests()
Returns the drivers best laptimes for the given carID, as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`car_id`|




## private_results()
Returns private sessions that the driver has participated in.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`time_start_lower`| Return results => time
`time_start_upper`| Return results <= time
`lower_bound=1`| Sets first row to return. (not zero-indexed. 1 here equals the first entry.)
`upper_bound=25`|
`sort=(constants)`| Defualt is sort by session name
`order=(constants)`| Default is sort ascending



## race_guide(#todo)
Returns all data used by the race guide page for the active seasons. Filters are identical to those found when visiting the race guide with a browser.

| Args/Kwargs| Description |
|:---|:---|





## race_laps_all()
Returns information about all laps of a race for *every* driver. The class of car can be set for multiclass races. To specify laps of a single driver, use race_laps_driver().

| Args/Kwargs| Description |
|:---|:---|
`subsession_id`|
`car_class_id=None`|




## race_laps_driver()
Returns data for all laps completed of a single driver. sim_sess_id specifies the laps from practice, qual, or race.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`subsession_id`|
`sim_sess_id=(constants)`|


## season_from_session()
Returns the `season_id` for a given `session_id`. That is this endpoints only purpose.

| Args/Kwargs| Description |
|:---|:---|
`session_id`|




## season_standings()
Returns the championship point standings of a series. This is the same data found in /statsseries.jsp.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|
`race_week=None`|
`car_class_id=None`|
`club_id=None`|
`division=None`|
`start=1`| Sets first row to return. (not zero-indexed. 1 here equals the first entry.)
`end=25`| Sets last row to return. (not zero-indexed. 1 here equals the first entry.)
`sort=(constants)`)|
`order=(constants)`|



## series_race_results()
Returns summary info for the specified season_id and race_week. race_week only accepts a single week to return, it does not have a "return all" value.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|
`race_week`| Race week 1None3




## stats_chart()
Returns a list in the form of time:value for the race category specified. It's the data used in the charts from the driver profile.
| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`category`|
`chart_type`|



## subsession_data()
Returns extensive data about a session. This endpoint contains data points about a session that are unavailable anywhere else.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`subsession_id`|



## team_standings()
Returns championship point standings of Teams.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|
`car_class`|
`car_id=None`|
`race_week=None`|

## total_registered_all()
Broken at the moment
~~Returns a list of every upcoming session and the number of drivers that have registered. This data is used in the small text next to each series name in /Series.do that shows number of registered drivers for that series.~~

| Args/Kwargs| Description |
|:---|:---|





## world_records()
Returns laptimes with the requested paramaters. Filters can also be seen on the /worldrecords.jsp page on the membersite.

| Args/Kwargs| Description |
|:---|:---|
`year`|
`quarter`|
`car_id`|
`track_id`|
`cust_id`|