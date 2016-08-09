This information includes templates for developing applications in C/C++ and Python. Client applications subscribe to events — server applications publish events. Applications can act as both clients and servers, and can publish and subscribe to events.

#### Interactions between Client and Server Applications
![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/oe_evtflow_cs.png)

#### Interactions between Publisher and Subscriber Applications
![](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/images/oe_evtflow_ps.png)

## Python Templates
* **Server Application** — Template for the structure of a server (object owner), including the transaction callback handler for set, create, delete, action operations, and a separate handler for get operations (see [python-server-template.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-server-template.py)).

* **Client Application** — Template for the structure of a client application, including the execution of a get request (see [python-client-application-template.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-client-application-template.py)).

* **Event Publisher Application** — Template for the structure of an event publisher (see [python-event-publisher-application.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-event-publisher-application.py)).

* **Event Subscriber Application** — Template for the structure of an event subscriber. The application registers for events, and then waits for events in a loop (see [python-event-subscriber-application.py](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/python-event-subscriber-application.py)).

## C/C++ Templates
* **Server Application** — Templates for the structure of a CPS server (object owner), including read and write functions for get operations (read function, xyz_read); set, create, delete, action operations (xyz_write); and rollback of failed transactions (xyz_rollback) (see [c-template-server-application.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-template-server-application.c)).

* **Client Application** — Templates for the structure of a client application, including read and write functions for get requests (building keys and object lists), and set requests (using a transaction) (see [c-client-template.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-client-template.c)).

* **Event Publisher Application** — Template for the structure of a CPS event publisher, including the initialization of the event service, connection to the SONiC Object Library service, and the event publish operation. You must de-allocate or delete the object after it is published (see [c-template-event-publisher-application.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-template-event-publisher-application.c)).

* **Event Subscriber Application** — Template for the structure of an event subscriber, including initialization of the event service and event processing thread, and registration of the event handler function and event processing callback. The key list specified in the registration is used to determine the events delivered to the application — list contains a single element (see [c-template-event-subscriber-application.c](https://github.com/amybuck/SONiC-NAS/blob/gh-pages/c-template-event-subscriber-application.c)).