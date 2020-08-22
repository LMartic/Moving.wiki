The project was created to resemble a system of Booking jobs for Moving Companies since I am currently working in that field. All made to meet requirements for a school project. 

Architecture: 
Moving - API
Application
Domain
EfDataAccess
Implementation

- The project is created with 3 User Roles Sales Agent, Manager, Contractor.
- The idea is that Sales Agents can create and update both jobs and customers, without the ability to Delete them and Managers have all other permissions. The contractor has an option to add and delete Job Reviews.

- Each field has validation. Authorization is done with JWT tokens and use case privileges.
- HTTP responses are done with status codes. 
- Search for UseCaseLogs by Actor, Date from and to, and UseCaseName. Search for Customers by their Name and Jobs by Customer Names. With pagination implemented. 
- Search for Job Reviews by Customer that booked the job
-Sending E-mail once the user Registered.
- Using Automapper to map dto objects.
- Upload images for Jobs. 
- Swagger implemented.


