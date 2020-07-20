# Which function for X data?

Each page on the iRacing Member Site has an associated URL endpoint in the form of `/GetSomeData` that is responsible for returning the data, in JSON format, to be styled and displayed. Each function listed here interacts with 1 of those endpoints, returning some kind of data. 


**Note**: While some of these endpoints reveal data that can't be found anywhere else, others return such little information that you might wonder why they exist at all. Every iRacing page has an endpoint that delivers data, but not all endpoints have an associated webpage.  **Our goal is only to provide easy access to them, not make sense of them.**



# Functions
_Parameters are listed in tables in the order of their position as an argument._



## active_op_counts()
| Args/Kwargs | Description |
|:---|:---|
|`count_max=250`|Sets the max number of results returned.
|`include_empty=‘n’`|Sets if empty results should be included.
|`cust_id=None`|Unknown purpose.




## all_subsessions()
Returns all subsession IDs related to the one provided. (IDs for the other splits)

| Args/Kwargs| Description |
|:---|:---|
`subsession_id`| Required: Any subsession_id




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
Returns a list of drivers that match the given parameters. This is the backend source for /DriverLookup.Do AKA 'Driver Stats. This function can be used to search drivers by name. It is the easiest method to obtain driver information.

| Args/Kwargs| Description |
|:---|:---|
custid |
search |
friend |
watched|
recent|
country|
category|
class_low|
class_high|
irating_low|
irating_high|
ttrating_low|
ttrating_high|
avg_start_low|
avg_start_high|
avg_finish_low|
avg_finish_high|
avg_points_low|
avg_points_high|
avg_inc_low|
avg_inc_high|
lower_bound|
upper_bound|
sort|
order|
active|

## event_results(#todo)
Returns a list of event results as seen from [My Series Results](https://members.iracing.com/membersite/member/results.jsp). Contains the summary information about the results of the event. For detailed information about a specific session, see: `subsession_data()`.

| Args/Kwargs| Description |
|:---|:---|

## irating()
Utilizes the stats_chart class to return a list of iRating values that are used in the /CareerStats charts. 
Accessing irating.current() will give the most recent irating of a user.

| Args/Kwargs| Description |
|:---|:---|
`category`|
`cust_id`| Which driver’s stats to return.

## license_class()
Utilizes the stats_chart class to return a list of license values that are used in the /CareerStats charts. 
See the LicenseClass class for how to further use this data.

| Args/Kwargs| Description |
|:---|:---|
`category`| 
`cust_id`| Which driver’s stats to return.

## ttrating()
Utilizes the stats_chart class to return a list of ttrating values that are used in the /CareerStats charts.

| Args/Kwargs| Description |
|:---|:---|
`category`|
`cust_id`| Which driver’s stats to return.

## last_races_stats(`cust_id`)
Returns stat summary for the driver's last 10 races as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|

## last_series(`cust_id`)
Returns a summary of stats about a driver's last 3 series as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|

## member_cars_driven(`cust_id`)
Returns which cars (list of `car_id`s) the member has driven.

| Args/Kwargs| Description |
|:---|:---|

## member_division(`cust_id`)
Returns which division the driver was in for the specified season_id. ("was" because a season_id can be a season that has concluded)

| Args/Kwargs| Description |
|:---|:---|

## member_subsession_id_from_session(`sess_num, cust_id`)
Returns which subsession_id that a member was in from a given session_id.

| Args/Kwargs| Description |
|:---|:---|

## my_racers(`friends=1, studied=1, blacklisted=1`)
Returns friends list for the person logged in. (gold star for least useful)

| Args/Kwargs| Description |
|:---|:---|

## next_event(`series_id, event_type=ct.EventType.race, date=ct.now_unix_ms`)
Returns information about the next event (from the requested time) for the series_id.

| Args/Kwargs| Description |
|:---|:---|

## next_session_times()
Returns the next 5 sessions with all of their attributes: start time, registered drivers, session parameters, etc.

| Args/Kwargs| Description |
|:---|:---|
`season_id`

## personal_bests(`car_id, cust_id`)
Returns the drivers best laptimes for the given carID, as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|

## private_results(`cust_id, start_time_lower, start_time_upper, lower_bound=1, upper_bound=25, sort=ct.Sort.session_name, order=ct.Sort.ascending`)
Returns private sessions that the driver has participated in.

| Args/Kwargs| Description |
|:---|:---|

## race_guide(#todo)
Returns all data used by the race guide page for the active seasons. Filters are identical to those found when visiting the race guide with a browser.

| Args/Kwargs| Description |
|:---|:---|

## race_laps_all(`sub_sess_id, car_class_id=-1`)
Returns information about all laps of a race for *every* driver. The class of car can be set for multiclass races. To specify laps of a single driver, use race_laps_driver().

| Args/Kwargs| Description |
|:---|:---|

## race_laps_driver(`cust_id, sub_sess_id, sim_sess_id=ct.SimSesNum.race`)
Returns data for all laps completed of a single driver. sim_sess_id specifies the laps from practice, qual, or race.

| Args/Kwargs| Description |
|:---|:---|

## season_from_session(`session_id`)
Returns the `season_id` for a given `session_id`. That is this endpoints only purpose.

| Args/Kwargs| Description |
|:---|:---|

## season_standings(`season_id, race_week=-1, car_class_id=-1, club_id=-1, division=-1, start=1, end=25, sort=ct.Sort.champ_points, order=ct.Sort.descending`)
Returns the championship point standings of a series. This is the same data found in /statsseries.jsp.

| Args/Kwargs| Description |
|:---|:---|

## series_race_results(`season_id, race_week=1`)
Returns the race results for a seasonID. raceWeek can be specified to reduce the size of data returned.

| Args/Kwargs| Description |
|:---|:---|

## stats_chart(`category, cust_id, chart_type`)
Returns a list in the form of time:value for the race category specified. It's the data used in the charts from the driver profile.
| Args/Kwargs| Description |
|:---|:---| 
## subsession_data(`subsession_id, cust_id`)
Returns extensive data about a session. This endpoint contains data points about a session that are unavailable anywhere else.

| Args/Kwargs| Description |
|:---|:---|

## team_standings(`season_id, car_class, car_id=-1, race_week=-1`)
Returns championship point standings of Teams.

| Args/Kwargs| Description |
|:---|:---|

## total_registered_all() # Broken at the moment
Returns a list of every upcoming session and the number of drivers that have registered. This data is used in the small text next to each series name in /Series.do that shows number of registered drivers for that series.

| Args/Kwargs| Description |
|:---|:---|

## world_records(`year, quarter, car_id, track_id, cust_id`)
Returns laptimes with the requested paramaters. Filters can also be seen on the /worldrecords.jsp page on the membersite.

| Args/Kwargs| Description |
|:---|:---|

#### Categories
* 1 - Oval
* 2 - Road
* 3 - Dirt Oval
* 4 - Dirt Road