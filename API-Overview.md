#Blue-API
A Java API for accessing [The Blue Alliance](https://www.thebluealliance.com/). Due to requirements from TBA, you must passe strings identifying the publisher, name, and version of the software using this API. Don't think too hard about it, just make sure you pass sensible values.

##Synchronous API - `SynchronousBlueAPI`
This API provides **blocking** requests to TBA. Blocking requests halt the flow of your program until they return, so this API will stop code flow until the TBA servers respond to your request. 

Constructor: `new SynchronousBlueAPI(String publisher, String app, String version)`

##Asynchronous API - `AsyncBlueAPI`
This API does not block code flow. All work happens on a separate thread, and information is passed to an object implementing `BlueRequester`, specified in the API's constructor. 

Constructor: `new AsyncBlueAPI(BlueRequester requester, String publisher, String app, String version)`

##Async API Listener - `BlueRequester`
The asynchronous API sends all received responses to a `BlueRequester`. Data is returned in JSON format as specified in [The Blue Alliance API Docs](https://www.thebluealliance.com/apidocs). 

###Interface Methods to Implement:
    void onResponse(String response);
    void onError(Exception e);

##Offline API - `OfflineBlueAPI`
Documentation coming soon...

##Methods Available
**A note on team keys and event keys:** A team or event key is a key used by TBA to reference specific entities. Team keys are in the form `frc1902` and event keys are in the form `2016flor`. 

    /*
     * Team Requests
     */
    public List<Team> getTeamPage(int page) - Get a page of 500 teams, zero-indexed. 
    public List<Team> getAllTeams() - In SynchronousBlueAPI only. Get a list of all teams. 
    public Team getTeam(int teamNum) - Get a specific team from the specified team number. 
    public Team getTeam(String teamKey) - Get a specific team from the specified TBA ID. 
    public List<Event> getTeamEvents(int team) - Get a list of events the specified team has participated in THIS CURRENT SEASON. 
    public void getTeamEvents(int team, int year) - Get a list of events the specified team participated in, in the specified year. 
    public List<Award> getTeamEventAwards(int team, String event) - Get a list of awards for the specified team at the specified event. 
    public List<Match> getTeamEventMatches(int team, String event) - Get a list of events for the specified team at the specified event.

    /*
     * Event Requests
     */
    public List<Event> getAllEvents(int year) - Get all events from the specified year. 
    public Event getEvent(int year, String event) - Get the event with the specified name in the specified year. 
    public Event getEvent(String eventKey) - Get the event with the specified event key. 
    public List<Team> getEventTeams(int year, String event) - Get all teams from the event with the specified event name in the specified year
    public List<Team> getEventTeams(String eventKey) - Get all teams from the event with the specified event key. 
    public List<Match> getEventMatches(int year, String event) - Get all matches from the event with the specified event name and the specified year. 
    public List<Match> getEventMatches(String eventKey) - Get all matches from the event with the specified event key. 
    public Stats getEventStats(int year, String event) - Get stats from the event with the specified name in the specified year. 
    public Stats getEventStats(String eventKey) - Get stats from the event with the specified event key. 
    public List<StrongholdRanking> getEventRankings(String eventKey) - Get rankings from the event with the specified event key. ONLY WORKS FOR 2016 EVENTS. 
    public List<Award> getEventAwards(int year, String event) - Get all awards from the event with the specified name in the specified year. 

    /*
     * History Requests
     */
    public List<Award> getHistoryAwards(int team) - Get all awards won by a team with the specified team number. 