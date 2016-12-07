To manage the available trips go to http://localhost:8000/.

You can then select a trip to manage and you’ll be brought to a page to add or remove flights that match the trip departure and destination airports.

There’s no front-end interface to present the list of airports although there are 2 api endpoints to list or paginate the results:
* /api/airports
* /api/airports/paginated