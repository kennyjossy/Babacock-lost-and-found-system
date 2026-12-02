Member One – Architecture
Architectural Layer and Overview
My focus is on the Backend Application and Data Access Layer. This tier forms the core engine of the
Babcock Lost and Found System, handling everything from incoming item reports to database
persistence. Specifically, it manages the submission of lost or found reports, runs matching logic to
connect missing items with recovered ones, enforces ownership verification protocols, and securely
stores all records in the database.
A primary goal of this layer is to streamline the recovery process for users by automatically cross￾referencing new reports against existing entries to see if a missing item has already been turned in. At
the same time, it acts as a safeguard against fraudulent claims by requiring strict ownership
verification before an item is approved for return. By systematically processing user submissions and
managing data flow, this layer bridges the gap between the user-facing application and the underlying
database, ensuring records are reliably stored, updated, and retrieved on demand. To make
identification accurate and efficient, the backend accepts detailed metadata for every report—
including item descriptions, last known or recovery locations, timestamps, and uploaded photographs
—giving rightful owners and administrators clear proof of identity.
Core Backend Components
API / Routes
The routing layer acts as the entry point for all client requests, receiving incoming data from users
and directing it to the appropriate backend handlers. For instance, when a student submits a report
for a misplaced item, the API endpoint captures critical payload details—such as the item category,
physical description, the reporter's contact credentials, and the last known location—and forwards
this structured data into the processing pipeline.
Business Logic
This layer serves as the decision-making core of the application, where raw user input is evaluated
and acted upon. Within the Lost and Found Management System, the business logic validates
incoming reports, executes search and matching algorithms to flag potential pairs between lost and
found entries, and manages the verification workflow. Its overarching purpose is to accelerate item
discovery while guaranteeing that recovered property is released strictly to its verified owner.
Authentication & Middleware
Security and access control are enforced through dedicated middleware functions that intercept
requests before they reach core system operations. In this platform, the authentication layer verifies
that students log in with valid institutional credentials before they can submit reports, claim items, or
view sensitive records. This protects student privacy, prevents unauthorized tampering, and secures
personal user data from external threats.
Member One – Architecture Page 1 of 2
Data Access Layer (DAL)
The Data Access Layer manages all direct communication between the backend application and the
database. It abstracts database queries to cleanly insert new lost and found records, fetch search
results, and update item statuses—such as transitioning an item from reported to recovered or
returned once ownership is confirmed.
Technology Stack Justification
For the backend implementation, I selected Node.js paired with the Express framework. JavaScript's
event-driven, non-blocking architecture in Node.js makes it well-suited for efficiently handling
concurrent requests, processing form submissions and image uploads, and maintaining fast
communication with the database without bottlenecks.
Pairing Node.js with Express provides a minimalist, flexible structure that simplifies the creation and
organization of RESTful API routes and custom middleware. This modular setup makes the Lost and
Found Management System much easier to build, scale, and maintain as a team. Ultimately, this
stack allows us to deliver a responsive, reliable platform where students can quickly report and track
their belongings while keeping their personal credentials and claim histories protected against
unauthorized access.
Member One – Architecture Page 2 of 2
