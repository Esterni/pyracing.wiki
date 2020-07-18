## active_op_counts()
Returns info for all active open practice sessions.
## all_subsessions()
Returns all subsession IDs related to the one provided. (IDs for the other splits)
## car_class_by_id()
Returns CarClass data by provided a CarClassID
## career_stats()
Returns driver career stats as seen on the driver profile page.
## current_seasons()
Returns data about all SeasonIDs. A SeasonID is unique to a series for a specific year:quarter, so in 1 year a series will have gone through 4 different SeasonIDs.
## driver_stats()
Returns a list of drivers that match the given parameters. This is the backend source for /DriverLookup.Do AKA 'Driver Stats. This function can be used to search drivers by name. It is the easiest method to obtain driver information.
## event_results()
Returns a list of event results as seen from [My Series Results](https://members.iracing.com/membersite/member/results.jsp). Contains the summary information about the results of the event. For detailed information about a specific session, see: `subsession_data()`.
## irating()
Utilizes the stats_chart class to return a list of iRating values that are used in the /CareerStats charts. Accessing get_irating().current will give the most recent irating of a custID.
## last_races_stats()
Returns stat summary for the driver's last 10 races as seen on the /CareerStats page.
## last_series()
Returns a summary of stats about a driver's last 3 series as seen on the /CareerStats page.
## license_class()
Utilizes the stats_chart class to return a list of license values that are used in the /CareerStats charts. See the LicenseClass class for how to further use this data.
## member_cars_driven()
Returns which cars (list of `car_id`s) the member has driven.
## member_division()
Returns which division the driver was in for the specified season_id. ("was" because a season_id can be a season that has concluded)
## member_subsession_id_from_session()
Returns which subsession_id that a member was in from a given session_id.
## my_racers()
Returns friends list for the person logged in. (gold star for least useful)
## next_event()
Returns information about the next event (from the requested time) for the series_id.
## next_session_times()
Returns the next 5 sessions with all of their attributes: start time, registered drivers, session parameters, etc.
## personal_bests()
Returns the drivers best laptimes for the given carID, as seen on the /CareerStats page.
## private_results()
Returns private sessions that the driver has participated in.
## race_guide()
Returns all data used by the race guide page for the active seasons. Filters are identical to those found when visiting the race guide with a browser.
## race_laps_all()
Returns information about all laps of a race for *every* driver. The class of car can be set for multiclass races. To specify laps of a single driver, use race_laps_driver().
## race_laps_driver()
Returns data for all laps completed of a single driver. sim_sess_id specifies the laps from practice, qual, or race.
## season_from_session()
Returns the seasonID for a given sessionID. That is this endpoints only purpose.
## season_standings()
Returns the championship point standings of a series. This is the same data found in /statsseries.jsp.
## series_race_results()
Returns the race results for a seasonID. raceWeek can be specified to reduce the size of data returned.
## stats_chart()
Returns a list in the form of time:value for the race category specified. It's the data used in the charts from the driver profile. 
## subsession_data()
Returns extensive data about a session. This endpoint contains data points about a session that are unavailable anywhere else.
## team_standings()
Returns championship point standings of Teams.
## total_registered_all()
Returns a list of every upcoming session and the number of drivers that have registered. This data is used in the small text next to each series name in /Series.do that shows number of registered drivers for that series.
## ttrating()
Utilizes the stats_chart class to return a list of ttrating values that are used in the /CareerStats charts.
## world_records()
Returns laptimes with the requested paramaters. Filters can also be seen on the /worldrecords.jsp page on the membersite.
## yearly_stats()
Returns the breakdown of career stats by year, as seen on the driver profile page.