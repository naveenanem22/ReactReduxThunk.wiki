### How to pre-populate the data required in a form? and How to handle Loading Indicators?
Make the service calls inside the ComponentDidMount. Based on the ServiceCallStatus - request, success or failure - toggle the states of LoadingIndicators or Form components. Each Service call is different will have its own set of request, success and failure statuses in the store during the serivce call.

### Service Calls and Orchestration:
Guidelines: Each ServiceCall inside actions.js is different and cant be reused inside another service call.
If there is a need to make multiple RESTApi calls, orchestrate the same by creating a new Service Call.
Eg: Update and Assign Ticket
The above requirement is to Update status of the ticket from New to Open then update TicketAssignment table with Assignee details for the ticket. In this scenario, it is natural to re-use UpdateTicketAPICall and then make another service call to -ticket-management/tickets/{id} PUT. But as a result we will club all the LoadingIndicator mechanism.
Hence, for every service call that involves orchestrating two APIcalls, ALWAYS create an ORCHESTRATION method rather than re-using existing services. This cleanly separates the LoadingIndicator framework.

### How to navigate to one page to another page without refreshing the whole page?
Normally props are used to communicate between Parent and Child. But the communication to a form when it is loaded based on a URI, we need to use query-params. In order to achieve the above in SPA - where Header and Side-Navbar remains sticked and the body-content changes based on events - the MainPage layout is designed to contain, Header, Sidebar which will load and remain unchanged. The body content of the page will be updated based on the URI path and query parameters.

For example:
/ticketmanage/tickets -> Will reload the body with "ViewTicketsBundlesForm".
/ticketmanage/dashboard -> Will reaload the body with "DashboardForm".

Sometimes, when navigating from Dashboard to "ViewTicketsBundlesForm" by a click event on SideNav bar options, it is required to load the contents of the form with relevant data.
Eg: Click on MyTickets should load the tickets created by Manager
Eg: Click on AssignTickets should load the tickets that are NEW and need to be assigned to Engineers.
In both the above cases, the form remains the same but it should fetch details based on what is being clicked.

To handle such situations, the process is to append the URL path with a queryParam(key-value pair). The params will be extracted in the form's ComponentDidMount method and a relevant service call will be made. The result of service call will be updated to Store whose state is connected to Component will populate the data by re-render.

### Data processing:
Service or APICalls: Send and Receive response. Dispatch the response data to Success or Failure actions.
Actions: These will receive the raw-data from APICall methods. This is the place where the data need to be processed as per the needs of the components.
Reducers: Receive the processed data from Actions, and update the Store.
ServiceCallReducers: Updating flags of the Service call status. This helps in handling LoadingIndicator.
Store's state is mapped to Component's props. Props will populate the data post the APICall's completion.

### Making Service Call
To handle service calls based on some events, following is Industry-Standard:
1. Make a service in the ComponentDidMount or in an Event-handler
2. Create a ActionType in ActionTypes.js
3. Create an APICall method in Actions.js
4. Dispatch Success, Failure etc Actions inside APICall methods
5. Process the raw data received in the Actions.js
6. Then the processed data will be updated to Store from the Reducer

### Color Codes:
Hexadecimal color codes should be used across the application. Bootstrap colors will be used with their Hexadecimal representation to maintain consistency. Wherever the Bootstrap colors were used(already), will be gradually changed to Hexadecimal values.

### Utility Functions should be scoped:
All the utility functions have to be scoped to avoid global namespace pollution.