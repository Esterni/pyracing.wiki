# Which function for X data?

Every page on the iRacing Membersite receives its data, to be nicely displayed, from various URL endpoints in the form of `/GetSomeData` that is *usually* in JSON format.

The functions below interact with 1 endpoint each and use the provided arguments as the parameters in the URL query string that we've found it accepts. It is then mapped into a class object for ease of use. (More details here)


**Note**: While some of these endpoints reveal data that can't be found anywhere else, others will return such little information that you might wonder why they exist at all. **Our primary goal is to provide accessibility to the data, not make sense of it..**



# Functions
Table of Contents

- [Which function for X data?](#which-function-for-x-data)
- [Functions](#functions)
  - [active_op_counts()](#active_op_counts)
  - [all_subsessions()](#all_subsessions)
  - [car_class_by_id()](#car_class_by_id)
  - [career_stats()](#career_stats)
  - [yearly_stats()](#yearly_stats)
  - [current_seasons()](#current_seasons)
  - [driver_stats()](#driver_stats)
  - [event_results()](#event_results)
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
    - [Parameters](#parameters)
  - [race_laps_all()](#race_laps_all)
  - [race_laps_driver()](#race_laps_driver)
  - [season_from_session()](#season_from_session)
  - [season_standings()](#season_standings)
  - [series_race_results()](#series_race_results)
  - [stats_chart()](#stats_chart)
  - [subsession_data()](#subsession_data)
  - [team_standings()](#team_standings)
  - [total_registered_all()](#total_registered_all)
  - [world_records()](#world_records)



## active_op_counts()
>Returns a list of 'Open Practice' sessions that are currently active. By default only sessions with registered drivers are included. Use include_empty flag to see all sessions.

| Args/Kwargs | Description |
|:---|:---|
|`count_max=250`|Sets the max number of results to return.
|`include_empty='n'`| Set to `'y'` if empty results should be included.
|`cust_id=None`| Unknown purpose, but included in iRacing





## all_subsessions()
>Returns subsession IDs for any additional race splits to the one provided.

| Args/Kwargs| Description |
|:---|:---|
`subsession_id`| Any subsession_id




## car_class_by_id()
>Returns a `CarClass` object from the given `car_class_id`. The default value of `0` returns a unique CarClass, "HostedAllCarsClass," but instead of cars in the `cars_in_class` attribute, it is a list of all CarClasses with attributes "name" and "id".

| Args/Kwargs| Description |
|:---|:---|
`car_class_id=0`| Which car_class to retrieve.



## career_stats()
>Returns driver’s career stats as seen on the [driver profile page](https://members.iracing.com/membersite/member/CareerStats.do).

| Args/Kwargs| Description |
|:---|:---|
`cust_id` | Which driver’s Career Stats to return.





## yearly_stats()
>Returns the breakdown of career stats by year, as seen on the driver profile page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s Yearly Stats to return.





## current_seasons()
>Returns a Season object for every season.

| Args/Kwargs | Description |
|:---|:---|
`only_active=1` | Default of `1` returns seasons that are currently active;<br>Set to `0` to include all previous seasons with the currently active.
`kwargs` | See table below for available boolean kwargs.

*Setting any of these to `=False` will hide that field in the   returned data*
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





## driver_stats()
>Returns a list of drivers that match the given parameters. This is the backend source for /DriverLookup.Do AKA 'Driver Stats'. This function can be used to search drivers by name. It is the easiest method to obtain driver information.

| Args/Kwargs| Description |
|---|:---|
`search='null'`|        Accepts a drivername in string format(e.g. `'Driver Full Name5'`)
`friend=None`|          Accepts a `cust_id` and filters results to only their friend list.
`watched=None`|         Accepts a `cust_id` and filters results to only their watched list.
`recent=None`|          Accepts a `cust_id` and filters results to only their recent? list. (Don't know what this means yet.)
`country='null'`|       Return only drivers from a given country. Accepts values from the `CountryCode` enum in the `constants` module.<br>(e.g `constants.CountryCode.United_States.value` inputs the iRacing accepted value of `'US'`)
`category=`<br>`Category.road.value`| Selects the race discipline. (The `Category` enum is from constants module)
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
`sort=Sort.irating.value`|     Column of data that the list should be sorted by. <br> (The `Sort` enum is from `constants` module)
`order=Sort.descending.value`|    Which direction to sort the data. <br> (The `Sort` enum is from `constants` module)
`active=1`|             *Should* let you see non-active drivers with `0`, but appears that iRacing does not allow it.
`cust_id=None`|         Does not affect returned data






## event_results()
>Returns a list of event results as seen from iRacing's [My Series Results](https://members.iracing.com/membersite/member/results.jsp). Contains the summary information about the results of the event. For detailed information about a specific session, see: [subsession_data()](#subsession_data).

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver's events to return.
`quarter`| Which quarter/season of the year to query
`show_races=1`<br>`show_quals=None`<br>`show_tts=None`<br>`show_ops=None`| A value of 1 includes the session type in the return.<br>A value of None excludes the session type from the results.
`show_official=1`<br>`show_unofficial=None`| Toggles official/non-official sessions  with values of `1` or `None`.
`show_rookie=1`<br>`show_class_d=1`<br>`show_class_c=1`<br>`show_class_b=1`<br>`show_class_a=1`<br>`show_pro=1`<br>`show_prowc=1`| Filters results by the license class that a series requires. Setting only `show_class_a` to 1 for the road category will only display results from the iGPS series, as that is the only series with an A class requirement.
`result_num_low=1`<br>`result_num_high=25`| The first result of the query to return and the last result of the query to return.
`sort=Sort.start_time.value`<br>`order=Sort.descending.value`| How to sort and order the data. The default is to sort the data with the most recent race as the first result. The `Sort` enum is from the `constants` module.
`data_format='json'`| Other values are currently unknown.
`category=Category.road.value`| Which category of race discipline to return. The `Category` enum is from the `constants` module.
`year=datetime.today().year`| Which year to query. The default sets to the current years data.
`race_week=None`| Which raceweek of the quarter/season to query.
`track_id=None`<br>`car_class=None`<br>`car_id=None`| Allows to filter results to a specific track, car class, car, or a combination of all three.
`start_low=None`<br>`start_high=None`| Filters results by the driver's starting position.
`finish_low=None`<br>`finish_high=None`| Filters results by the driver's finish position.
`incidents_low=None`<br>`incidents_high=None`| Filters results by the driver's number of incidents.
`points_champ_low=None`<br>`points_champ_high=None`|Filters results by driver's champ points awarded.




## irating()
>Utilizes the stats_chart class to return a list of iRating values that are used in the /CareerStats charts.
Accessing irating.current() will give the most recent irating of a user.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s irating to return.
`category`|Selects the race discipline. The `Category` enum from `constants` module can be used here.





## license_class()
>Utilizes the stats_chart class to return a list of license values that are used in the /CareerStats charts.
See the LicenseClass class for how to further use this data.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s stats to return.
`category`|Selects the race discipline. The `Category` enum from `constants` module can be used here.





## ttrating()
>Utilizes the stats_chart class to return a list of ttrating values that are used in the /CareerStats charts.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`| Which driver’s ttrating to return.
`category`|Selects the race discipline. The `Category` enum from `constants` module can be used here.





## last_races_stats()
>Returns stat summary for the driver's last 10 races as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s races to return.




## last_series()
>Returns a summary of stats about a driver's last 3 series as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s series to return.




## member_cars_driven()
>Returns which cars (list of `car_id`s) the member has driven.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s cars to return.




## member_division()
>Returns which division the driver was in for the specified season_id. ("was" because a season_id can be a season that has concluded)

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s division to return.
`season_id`|Which season to look at





## member_subsession_id_from_session()
>Returns which subsession_id that a member was in from a given session_id. This might be useful when you you know the session_id before the race session were split into subsessions, but otherwise subsession is usually included for the driver in other queries.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver to return.
`session_id`| Which session the driver was in.




## my_racers()
>Returns friends list for the person logged in. (gold star for least useful)

| Args/Kwargs| Description |
|:---|:---|
`cust_id=None`|
`friends=1`|
`studied=1`|
`blacklisted=1`|




## next_event()
>Returns information about the next event (from the requested time) for the series_id.

| Args/Kwargs| Description |
|:---|:---|
`series_id`|
`event_type=EventType.race.value`| Default is Race
`date=now_five_min_floor()`| Default is to use the same time format that iRacing's Race Guide uses, which is the current time rounded down the previous 5 minute mark.




## next_session_times()
>Returns the next 5 sessions with all of their attributes: start time, registered drivers, session parameters, etc.

| Args/Kwargs| Description |
|:---|:---|
`season_id`| Which season's sessions to return.





## personal_bests()
>Returns the drivers best laptimes for the given car, as seen on the /CareerStats page.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s laptimes to return.
`car_id`|Which car's laptimes to return for the driver.




## private_results()
>Returns private sessions that the driver has participated in.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`time_start_lower`<br>`time_start_upper`| Values must be in unix time converted to milliseconds
`lower_bound=`<br>`upper_bound=`|The first result of the query to return and the last result of the query to return.
`sort=`<br>`constants.Sort.session_name`| Which attribute to sort results by. <br>
`order=`<br>`ct.Sort.ascending`| Default is sort ascending



## race_guide(#todo)
>Returns all data used by the race guide page for the active seasons. Filters are identical to those found when visiting the race guide with a browser.

### Parameters

| Args/Kwargs| Description |
|:---|:---|
`unix_time=`<br>now_five_min_floor()|
`show_rookie=`None|
`show_class_d=`None|
`show_class_c=`None|
`show_class_b=`None|
`show_class_a=`None|
`show_class_pro=`None|
`show_class_prowc=`None|
`show_oval=`None|
`show_road=`None|
`show_dirt_oval=`None|
`show_dirt_road=`None|
`fixed_only=`None|
`multiclass_only=`None|
`meets_mpr=`None|
`hide_unpopulated=`None|
`hide_ineligible=`None|
`show_official=`None|




## race_laps_all()
>Returns information about all laps of a race for *every* driver. The class of car can be set for multiclass races. To specify laps of a single driver, use race_laps_driver().

| Args/Kwargs| Description |
|:---|:---|
`subsession_id`|
`car_class_id=None`|




## race_laps_driver()
>Returns data for all laps completed of a single driver. sim_sess_id specifies the laps from practice, qual, or race.

| Args/Kwargs| Description |
|:---|:---|
`cust_id` (arg)|  Which driver’s laps to return of the race.
`subsession_id` (arg)| Subsession ID of the race.
`sim_sess_id=`<br>`ct.SimSessionType` (kwarg)| Which part of the session




## season_from_session()
>Returns the `season_id` for a given `session_id`. That is this endpoints only purpose.

| Args/Kwargs| Description |
|:---|:---|
`session_id`|




## season_standings()
>Returns the championship point standings of a series. This is the same data found in /statsseries.jsp.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|
`race_week=None`|
`car_class_id=None`|
`club_id=None`|
`division=None`|
`start=1`| Sets first row to return. (not zero-indexed. 1 here equals the first entry.)
`end=25`| Sets last row to return. (not zero-indexed. 1 here equals the first entry.)
`sort=(constants)`|
`order=(constants)`|



## series_race_results()
>Returns summary info for the specified season_id and race_week. race_week only accepts a single week to return, it does not have a "return all" value.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|
`race_week`| Race week 1None3




## stats_chart()
>Returns a list in the form of time:value for the race category specified. It's the data used in the charts from the driver profile.
| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`category`|
`chart_type`|



## subsession_data()
>Returns extensive data about a session. This endpoint contains data points about a session that are unavailable anywhere else.

| Args/Kwargs| Description |
|:---|:---|
`cust_id`|Which driver’s stats to return.
`subsession_id`|



## team_standings()
>Returns championship point standings of Teams.

| Args/Kwargs| Description |
|:---|:---|
`season_id`|
`car_class`|
`car_id=None`|
`race_week=None`|

## total_registered_all()
>Broken at the moment
~~Returns a list of every upcoming session and the number of drivers that have registered. This data is used in the small text next to each series name in /Series.do that shows number of registered drivers for that series.~~

| Args/Kwargs| Description |
|:---|:---|





## world_records()
>Returns laptimes with the requested paramaters. Filters can also be seen on the /worldrecords.jsp page on the membersite.

| Args/Kwargs| Description |
|:---|:---|
`year`|
`quarter`|
`car_id`|
`track_id`|
`cust_id`|