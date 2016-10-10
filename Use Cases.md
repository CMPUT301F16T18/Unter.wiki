## Requests

### US 01.01.01

Item          | Description
:-----------: | :----------------
Title         | US1.1.1_RequestRides
Primary Actor | Rider
Goal          | Request rides between two locations
Trigger       | The rider clicks the request ride button
Precondition  | The rider already selects the pickup location and destination
Postcondition | On success the rider may see a dialog to confirm the request
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC1](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 01.02.01

Item          | Description
:-----------: | :----------------
Title         | US1.2.1_SeeCurrentRequests
Primary Actor | Rider
Goal          | See current requests that have open
Trigger       | The rider clicks the view current requests button
Precondition  | The rider would like to see current requests he has opened
Postcondition | On success the user may see a list of open requests
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC2](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 01.03.01

Item          | Description
:-----------: | :----------------
Title         | US1.3.1_NotifyRiderRequestAccepted
Primary Actor | Rider
Goal          | Notify rider if request if accepted
Trigger       | The driver accepts ride request
Precondition  | The rider already request a ride
Postcondition | On success the rider may see a message that indicates the request has been accepted by the driver
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC3](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 01.04.01

Item          | Description
:-----------: | :----------------
Title         | US1.4.1_CancelRequests
Primary Actor | Rider
Goal          | Cancel requests
Trigger       | The rider clicks the cancel request button of the correponding request
Precondition  | The rider already send a request and would like to cancel it
Postcondition | On success the rider may see a message that indicates the request has been cancel
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC4](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 01.05.01

Item          | Description
:-----------: | :----------------
Title         | US1.5.1_ContactDriver
Primary Actor | Rider
Goal          | Phone or email the driver who accepted a request
Trigger       | The rider clicks the contact driver button
Precondition  | The rider already request a drive and the request has been accpeted, also the rider would like to contact the driver
Postcondition | On success the rider may talk or send an email to the driver
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    |

### US 01.06.01

Item          | Description
:-----------: | :----------------
Title         | US1.6.1_EstimateFare
Primary Actor | Rider
Goal          | Get estimate of fare to offer driver
Trigger       | The rider clicks the request ride button
Precondition  | The rider already selects pickup location and destination
Postcondition | On success may see a dialog to confirm the estimated fare
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC6](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 01.07.01

Item          | Description
:-----------: | :----------------
Title         | US1.7.1_ConfirmRequest
Primary Actor | Rider
Goal          | Confirm completion of request and enable payment
Trigger       | The rider clicks the complete request button
Precondition  | The rider arrives at the destination, and would like to complete the order
Postcondition | On success the rider may see a message indicate the order is completed and the payment has been charged
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    | [RLC7](https://github.com/CMPUT301F16T18/Unter/wiki/Test-Cases#requestlistcontroller)

### US 01.08.01

Item          | Description
:-----------: | :----------------
Title         | US1.8.1_ConfirmDriver
Primary Actor | Rider
Goal          | Confirm driver's acceptance; rider can choose if >1 driver accepts
Trigger       | The rider selects one of those drivers who accept the request
Precondition  | The rider already send a request, and there are more than 1 driver accpts simultaneously
Postcondition | On success the rider may see a message indicates the acceptance has been accept
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    |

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
Test Cases    |

## User Profile

### US 03.01.01

Item          | Description
:-----------: | :----------------
Title         | US3.1.1_ShowUserProfile
Primary Actor | User
Goal          | Have a profile with unique username and user contact info
Trigger       | The user clicks the view profile buttom
Precondition  | The user would like to look at his profile
Postcondition | On success the user may see his username and contact information
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    |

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
Test Cases    |

### US 03.03.01

Item          | Description
:-----------: | :----------------
Title         | US3.3.1_RetrieveContact
Primary Actor | User
Goal          | Enable user to retrieve contact info for a username when presented
Trigger       | The user clicks rider's or driver's name at some place, including [US2.1.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-020101), [US1.8.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010801), [US1.5.1](https://github.com/CMPUT301F16T18/Unter/wiki/Use-Cases#us-010501)
Precondition  | The user would like to check out others contact information
Postcondition | On success the user may see the contact information of coresponded user
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    |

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
Test Cases    |

### US 04.02.01

Item          | Description
:-----------: | :----------------
Title         | US4.2.1_BrowseByKeyword
Primary Actor | Driver
Goal          | Browse and search for requests by keyword
Trigger       | The driver clicks the search by keywoard button
Precondition  | The driver would like browse and search for open requests by keywords, and there is open request exist
Postcondition | On success the driver may see a list of matching requests
Exceptions    | <ul><li>Application lost connection to the server</li></ul>
Test Cases    |

## Accepting

### US 05.01.01

Item          | Description
:-----------: | :----------------
Title         | US5.1.1_AcceptRequest
Primary Actor | Driver
Goal          | Accept a request
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 05.02.01

Item          | Description
:-----------: | :----------------
Title         | US5.2.1_ViewAccepted
Primary Actor | Driver
Goal          | View list of accepted requests with descriptions and locations
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 05.03.01

Item          | Description
:-----------: | :----------------
Title         | US5.3.1_ViewRiderAcceptance
Primary Actor | Driver
Goal          | See if rider accepted driver's acceptance
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 05.04.01

Item          | Description
:-----------: | :----------------
Title         | US1.5.1_NotifyDriverAccepted
Primary Actor | Driver
Goal          | Notify driver if ride offer was accepted
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

## Offline Behaviour

### US 08.01.01

Item          | Description
:-----------: | :----------------
Title         | US8.1.1_ViewAcceptedOffline
Primary Actor | Driver
Goal          | See previously accepted requests when offline
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 08.02.01

Item          | Description
:-----------: | :----------------
Title         | US8.2.1_ViewRequestsOffline
Primary Actor | Rider
Goal          | View previously made requests when offline
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 08.03.01

Item          | Description
:-----------: | :----------------
Title         | US8.3.1_RequestUponReconnect
Primary Actor | Rider
Goal          | Make requests while offline that will be sent once reconnected
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 08.04.01

Item          | Description
:-----------: | :----------------
Title         | US8.4.1_AcceptRequestUponReconnect
Primary Actor | Driver
Goal          | Accept requests while offline that will be sent once reconnected
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

## Location

### US 10.01.01

Item          | Description
:-----------: | :----------------
Title         | US10.0.1_SpecifyStartEnd
Primary Actor | Rider
Goal          | Specify start and end locations on a map for a request
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |

### US 10.02.01

Item          | Description
:-----------: | :----------------
Title         | US10.2.1_ViewStartEnd
Primary Actor | Driver
Goal          | View start and end locations on a map for a request
Trigger       |
Precondition  |
Postcondition |
Exceptions    |
Test Cases    |
