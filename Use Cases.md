# Table of Contents
* Requests
  1.  [US1.1.1: Request Rides](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010101)
  2. [US1.2.1: See Current Requests](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010201)
  3. [US1.3.1: Notify Rider Request Accepted](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010301)
  4. [US1.4.1: Cancel Requests](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010401)
  5. [US1.5.1: Contact Driver](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010501)
  6. [US1.6.1: Estimate Fare](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010601)
  7. [US1.7.1: Confirm Request](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010701)
  8. [US1.8.1: Confirm Driver](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010801)
* Status
  1. [US2.1.1: See Request Status](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-020101)
* User Profile
  1. [US3.1.1: Show User Profile](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-030101)
  2. [US3.2.1: Edit User Profile](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-030201)
  3. [US3.3.1: Retrieve Contact](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-030301)
* Searching
  1. [US4.1.1: Browse By Location](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-040101)
  2. [US4.2.1: Browse By Keyword](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-040201)
* Accepting
  1. [US5.1.1: Accept Request](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-050101)
  2. [US5.2.1: View Accepted](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-050201)
  3. [US5.3.1: View Rider Acceptance](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-050301)
  4. [US5.3.1: Notify Driver Accepted](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-050401)
* Offline Behaviour
  1. [US8.1.1: View Accepted Offline](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-080101)
  2. [US8.2.1: View Requests Offline](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-080201)
  3. [US8.3.1: Request Upon Reconnect](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-080301)
  4. [US8.4.1: Accept Request Upon Reconnect](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-080401)
* Location
  1. [US10.1.1: Specify Start End](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-100101)
  2. [US10.2.1: View Start End](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-100201)


## Requests

### UC 01.01.01

Item          | Description
:-----------: | :----------------
Title         | Rider request ride
Primary Actor | Rider
Goal          | Request rides between two locations
Trigger       | The rider clicks the request ride button
Precondition  | The rider knows the pickup location and destination
Postcondition | On success the rider sends a ride request
Basic Flow    | <ul><li>Rider enters pickup location and destination</li><li>System suggest user the estimate fair</li><li>Rider may accept the price or specify another price</li><li>Rider sends out the request</li><li>System sends request to drivers</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li><li>System fails to send request</li></ul>
Related Artifacts | US 01.01.01 US 01.06.01 US 10.01.01
Test Cases    | [RLC1](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller) [RLC6](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### UC 01.02.01

Item          | Description
:-----------: | :----------------
Title         | Rider checks current request
Primary Actor | Rider
Goal          | See current open requests
Trigger       | The rider clicks the view current requests button
Precondition  | The rider would like to see current requests he has opened
Postcondition | On success the user may see open request
Basic Flow    | <ul><li>Rider clicks the button</li><li>System loads open request</li><li>Rider sees current open request</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li><li>System fails to load request</li></ul>
Related Artifacts | US 01.02.01
Test Cases    | [RLC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### UC 01.03.01

Item          | Description
:-----------: | :----------------
Title         | Notify rider request is accepted
Primary Actor | Rider
Goal          | Notify rider request is accepted
Trigger       | The driver accepts ride request
Precondition  | The rider already requests a ride
Postcondition | On success the rider may see a message that indicates the request has been accepted by the driver
Basic Flow    | <ul><li>System promots a dialog or notification bar indicates rider that the request has been accepted</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Related Artifacts | US 01.03.01 US 05.01.01
Test Cases    | [RLC3](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller) [RLC10](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### UC 01.04.01

Item          | Description
:-----------: | :----------------
Title         | Rider cancel request
Primary Actor | Rider
Goal          | Cancel requests
Trigger       | The rider clicks the cancel request button of the corresponding request
Precondition  | The rider already send a request and would like to cancel it
Postcondition | On success the request will be cancel
Basic Flow    | <ul><li>Rider clicks the view current requests button</li><li>Rider clicks the request to cancel</li><li>Rider click the confirm request button</li><li>System cancels the ride request</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li><li>System fails to cancel request</li></ul>
Related Artifacts | US 01.02.01 US 01.04.01
Test Cases    | [RLC4](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller) [RLC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### UC 01.05.01

Item          | Description
:-----------: | :----------------
Title         | Rider contacts driver
Primary Actor | Rider
Goal          | Call or email the driver who accepted a request
Trigger       | The rider clicks the contact driver button
Precondition  | The rider already request a drive and the request has been accepted, also the rider would like to contact the driver
Postcondition | On success the rider may talk or send an email to the driver
Basic Flow    | <ul><li>Rider clicks the view current requests button</li><li>Rider clicks the correpond request</li><li>System promots rider whether he would like to email or call the driver</li><li>Rider clicks the email or call button</li><li>System would contacts the driver</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li><li>System fails to load driver profile</li></ul>
Related Artifacts | US 01.05.01 US 01.02.01 US 03.01.01 US 03.03.01
Test Cases    | [ESC1](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller) [RLC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller) [ESC1](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller)

### UC 01.06.01

Item          | Description
:-----------: | :----------------
Title         | Rider confirms the request is completed
Primary Actor | Rider
Goal          | Confirm completion of request and pay
Trigger       | The rider clicks the complete request button
Precondition  | The rider arrives at the destination, and would like to complete the order
Postcondition | On success the rider confirmed the request, and the driver gets the money
Basic Flow    | <ul><li>Rider clicks the view current requests button</li><li>Rider clicks the correponds request</li><li>System promots rider to complete the request</li><li>Rider comfirms completion</li><li>System gives money to the driver</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li><li>System fails to confirm request</li></ul>
Related Artifacts | US 01.02.01 US 01.07.01
Test Cases    | [RLC7](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller) [RLC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### UC 01.07.01

Item          | Description
:-----------: | :----------------
Title         | Rider confirms a driver's acceptance
Primary Actor | Rider
Goal          | Confirm driver's acceptance; rider can choose if there are more than one drivers accept the request
Trigger       | The rider selects one of those drivers
Precondition  | The rider already sent a request, and there are more than one driver accepts simultaneously
Postcondition | On success the rider accepts the request
Basic Flow    | <ul><li>Rider clicks the view current requests button</li><li>Rider clicks the correponds request</li><li>Rider may see a list of accepted driver</li><li>Rider clicks one of them</li><li>System promots rider to confirm</li><li>Rider confirms</li><li>System updates it to the server</li></ul>
Exceptions    | <ul><li>Application lost connection to the server</li><li>System fails to confirms the request</li></ul>
Test Cases    | [RLC8](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller) [RLC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

## Status

### US 02.01.01

Item          | Description
:-----------: | :----------------
Title         | US2.1.1_SeeRequestStatus
Primary Actor | User
Goal          | Display status of request the user is involved in
Trigger       | The user clicks the request from the request list
Precondition  | The user has an opened request
Postcondition | On success the user may see a dialog that contains the information about the request
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC9](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

## User Profile

### US 03.01.01

Item          | Description
:-----------: | :----------------
Title         | US3.1.1_ShowUserProfile
Primary Actor | User
Goal          | Have a profile with unique username and user contact info
Trigger       | The user clicks the view profile button
Precondition  | The user would like to look at his profile
Postcondition | On success the user may see his username and contact information
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [ESC1](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller)

### US 03.02.01

Item          | Description
:-----------: | :----------------
Title         | US3.2.1_EditUserProfile
Primary Actor | User
Goal          | User can edit their contact info
Trigger       | The user clicks the edit button at the profile page
Precondition  | The user would like to edit his contact information
Postcondition | On success the user's contact information should be changed
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [ESC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller)

### US 03.03.01

Item          | Description
:-----------: | :----------------
Title         | US3.3.1_RetrieveContact
Primary Actor | User
Goal          | Enable user to retrieve contact info for a username when presented
Trigger       | The user clicks rider's or driver's name at some place, including [US2.1.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-020101), [US1.8.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010801), [US1.5.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010501)
Precondition  | The user would like to check out others contact information
Postcondition | On success the user may see the contact information of corresponding user
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [ESC1](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller)

## Searching

### US 04.01.01

Item          | Description
:-----------: | :----------------
Title         | US4.1.1_BrowseByLocation
Primary Actor | Driver
Goal          | Browse and search for requests by location
Trigger       | The driver clicks the search by geo-location button
Precondition  | The driver would like to browse and search for open requests by geo-location, and there is open request exist.
Postcondition | On success the driver may see a list of matching requests
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [ESC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller)

### US 04.02.01

Item          | Description
:-----------: | :----------------
Title         | US4.2.1_BrowseByKeyword
Primary Actor | Driver
Goal          | Browse and search for requests by keyword
Trigger       | The driver clicks the search by keyword button
Precondition  | The driver would like browse and search for open requests by keywords, and there is open request exist
Postcondition | On success the driver may see a list of matching requests
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [ESC3](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#elasticsearchcontroller)

## Accepting

### US 05.01.01

Item          | Description
:-----------: | :----------------
Title         | US5.1.1_AcceptRequest
Primary Actor | Driver
Goal          | Accept a request
Trigger       | The driver clicks the accept request button.
Precondition  | The driver would like to accept the request and agrees to the terms (ie. fare, distance, etc.)
Postcondition | On success, the driver can see that they have accepted the request and a notification is sent to the rider: [US1.3.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010301).
Exceptions    | <ul><li>Application lost connection to the server</li><li>Rider cancels request</li></ul>
Test Cases    | [RLC10](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 05.02.01

Item          | Description
:-----------: | :----------------
Title         | US5.2.1_ViewAccepted
Primary Actor | Driver
Goal          | View list of accepted requests with descriptions and locations
Trigger       | The driver presses view accepted requests button
Precondition  | The driver wishes to view one (or all) of their accepted requests
Postcondition | On success, the driver is provided a list of their accepted requests, with their details, as per [US2.1.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-020101)
Exceptions    |<ul><li>Rider cancels request</li></ul>
Test Cases    | [RLC9](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller), [RL11](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 05.03.01

Item          | Description
:-----------: | :----------------
Title         | US5.3.1_ViewRiderAcceptance
Primary Actor | Driver
Goal          | See if rider accepted driver's offer
Trigger       | The rider accepted the driver
Precondition  | The driver accepted a request
Postcondition | On success, the driver must now fulfill their commitment to the rider
Exceptions    | <ul><li>Application lost connection to the server</li><li>Rider rejects the driver</li><li>Rider cancels request</li></ul>
Test Cases    | [RLC12](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 05.04.01

Item          | Description
:-----------: | :----------------
Title         | US1.5.1_NotifyDriverAccepted
Primary Actor | Driver
Goal          | Notify driver if ride offer was accepted
Trigger       | The rider accepted the driver's offer as per [US1.8.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010801)
Precondition  | The driver accepted a request and the rider agrees to their offer
Postcondition | On success, the driver may see a message that indicates they have been selected
Exceptions    | <ul><li>Application lost connection to server</li><li>Driver was not selected</li></ul>
Test Cases    | [RLC13](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

## Offline Behaviour

### US 08.01.01

Item          | Description
:-----------: | :----------------
Title         | US8.1.1_ViewAcceptedOffline
Primary Actor | Driver
Goal          | See previously accepted requests when offline
Trigger       | The driver clicks an accepted request
Precondition  | The driver is offline and wishes to view a request
Postcondition | On success, the driver can view a request they have accepted (while previously online) as per [US2.1.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-020101)
Exceptions    |
Test Cases    |

### US 08.02.01

Item          | Description
:-----------: | :----------------
Title         | US8.2.1_ViewRequestsOffline
Primary Actor | Rider
Goal          | View previously made requests when offline
Trigger       | Rider presses view current requests button while offline
Precondition  | The rider is offline and wishes to view their requests made while previously online
Postcondition | On success, the offline rider should see the requests they made while online
Exceptions    |
Test Cases    |

### US 08.03.01

Item          | Description
:-----------: | :----------------
Title         | US8.3.1_RequestUponReconnect
Primary Actor | Rider
Goal          | Make requests while offline that will be sent once reconnected
Trigger       | The rider sends a request while disconnected.
Precondition  | While offline, the rider generates and sends a request
Postcondition | On success, the generated request should send automatically upon reconnecting
Exceptions    |
Test Cases    |

### US 08.04.01

Item          | Description
:-----------: | :----------------
Title         | US8.4.1_AcceptRequestUponReconnect
Primary Actor | Driver
Goal          | Accept requests while offline that will be sent once reconnected
Trigger       | The driver presses the accept button while offline
Precondition  | The driver is offline and accepts a ride request
Postcondition | On success, the acceptance will be sent automatically upon reconnecting. Generates a notification to rider: [US1.3.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010301)
Exceptions    |
Test Cases    |

## Location

### US 10.01.01

Item          | Description
:-----------: | :----------------
Title         | US10.0.1_SpecifyStartEnd
Primary Actor | Rider
Goal          | Specify start and end locations on a map for a request
Trigger       | The rider clicks the select start/end buttons
Precondition  | The rider generates a request
Postcondition | On success, the rider should be able to specify their desired start/end and should be able to review the locations before sending request
Exceptions    | <ul><li>Application disconnected from server</li><li>Invalid location</li><li>Error with map API</li></ul>
Test Cases    | [RLC18](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 10.02.01

Item          | Description
:-----------: | :----------------
Title         | US10.2.1_ViewStartEnd
Primary Actor | Driver
Goal          | View start and end locations on a map for a request
Trigger       | The driver opens the request to see its details
Precondition  | The driver searches for ride requests and selects one
Postcondition | On success, the driver should see, on a map, the start and end locations of the request
Exceptions    | <ul><li>Application disconnected from server</li><li>Error with map API</li></ul>
Test Cases    | [RLC19](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)
