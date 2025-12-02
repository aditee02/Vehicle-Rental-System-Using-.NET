1. Project Overview
Project Name: Vehicle Rental System
Description:
The Vehicle Rental System is a web-based application where users can both rent out their own vehicles and book vehicles for rent. The platform provides a streamlined process for renting vehicles, securing payments, and generating booking confirmations in PDF format. It ensures a secure environment for users with encrypted password storage and JWT (JSON Web Token) authentication. The system also manages the entire vehicle booking lifecycle from search to booking and provides a downloadable PDF receipt after booking completion.



2. Technologies Used
Frontend: .NET (Razor Pages/MVC)
Backend: .NET Core
Database: SQL Server (using SSMS for management)
Authentication: JWT (JSON Web Token) authentication
Encryption: Passwords stored in the database are encrypted using hashing algorithms (e.g., SHA-256, BCrypt)
Other Tools: PDF generation library (e.g., iTextSharp or Rotative for PDF generation)


3. System Architecture
Data Flow:

User Registration/Login: User signs up or logs in using their credentials, which are authenticated using JWT.
Vehicle Listing: Users can list their vehicles for rent by providing details such as vehicle type, availability, and pricing.
Booking Process: Renters can search for available vehicles, book a vehicle, and make a payment.
PDF Generation: After booking, a PDF receipt with booking details is automatically generated and available for download.


Vehicle Rental System Documentation
1. Project Overview
Project Name: Vehicle Rental System
Description:
The Vehicle Rental System is a web-based application where users can both rent out their own vehicles and book vehicles for rent. The platform provides a streamlined process for renting vehicles, securing payments, and generating booking confirmations in PDF format. It ensures a secure environment for users with encrypted password storage and JWT (JSON Web Token) authentication. The system also manages the entire vehicle booking lifecycle from search to payment and provides a downloadable PDF receipt after booking completion.
2. Technologies Used
Frontend: ASP.NET (Razor Pages/Blazor/MVC)
Backend: .NET Core
Database: SQL Server (using SSMS for management)
Authentication: JWT (JSON Web Token) authentication
Encryption: Passwords stored in the database are encrypted using hashing algorithms (e.g., SHA-256, BCrypt)
Other Tools: PDF generation library (e.g., iTextSharp or Rotativa for PDF generation)
3. System Architecture
Overview:
The Vehicle Rental System follows a client-server architecture. The frontend is powered by .NET technology (ASP.NET Core) that communicates with the backend through REST APIs. The backend uses SQL Server for data storage and JWT for authentication. After a vehicle booking is completed, the system generates a PDF receipt that can be downloaded by the user.

Data Flow:

User Registration/Login: User signs up or logs in using their credentials, which are authenticated using JWT.
Vehicle Listing: Users can list their vehicles for rent by providing details such as vehicle type, availability, and pricing.
Booking Process: Renters can search for available vehicles, book a vehicle, and make a payment.
PDF Generation: After booking, a PDF receipt with booking details is automatically generated and available for download.


4. Features
User Authentication: Secure login and registration using JWT tokens.
Password Encryption: User passwords are hashed and stored securely in the database to prevent unauthorized access.
Vehicle Listing: Users can list their vehicles with details like type, price, and availability.
Vehicle Search & Rent: Renters can search available vehicles and proceed with booking.
Booking Confirmation PDF: After a successful booking, a PDF receipt is generated with vehicle and transaction details.


5.Database Design
Database: SQL Server (managed via SQL Server Management Studio - SSMS)


6. Installation & Setup
Prerequisites:

.NET Core SDK (for building the backend and frontend)
SQL Server & SSMS for database management
PDF generation libraries (iTextSharp/Rotativa)
Backend Setup:

Clone the repository and open it in Visual Studio.
Configure the SQL Server connection in the appsettings.json.
Run the database migrations to set up the necessary tables.
Run the application using Visual Studio (Ctrl + F5).
Frontend Setup:

Configure Razor Pages or MVC Views for user interfaces like login, vehicle listing, and booking pages.
Ensure that the REST APIs are correctly configured to interact with the frontend.


7. User Interface
Login Page: Secure login with username and password.
Dashboard:
If Owner: Ability to list vehicles, view bookings, and earnings.
If Renter: Ability to search vehicles, view bookings, and download receipts.
Vehicle Listing Page: Allows users to search for available vehicles to rent.
Booking Confirmation Page: Displays booking details and a link to download the PDF receipt.


8. Security Measures
Password Encryption: Passwords are stored in an encrypted format using hashing algorithms (e.g., BCrypt/SHA-256).
JWT Authentication: Secure token-based authentication is used to protect API routes, ensuring only authorized users can access protected resources.

9. Known Issues & Limitations
Limited vehicle search filters; future updates could enhance the filtering system (e.g., filter by vehicle type, price range).
No support for multiple languages; currently, the system is in English only.

10. Future Enhancements
Add multi-currency support for international users.
Implement review and rating system for both renters and vehicle owners.
Provide push notifications for booking confirmations and reminders.

12. References
.NET Core Documentation
SSMS and SQL Server Documentation
JWT Authentication
