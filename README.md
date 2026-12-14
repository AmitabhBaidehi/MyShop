MyShop — ASP.NET MVC eCommerce Demo
MyShop is a sample eCommerce web application built with ASP.NET MVC. It demonstrates a layered architecture with separate projects for domain models and contracts, business services, data access, and the web UI.
Project status: This is a legacy learning/demo application targeting .NET Framework 4.6.1. It is not production-ready without further security, payment, configuration, and compatibility reviews.

Features
Storefront
- Browse the product catalogue.
- Filter products by category.
- View individual product details.
- Add products to a shopping basket and remove them.
- View basket items, quantities, and totals.
- Proceed through the checkout flow.
Customer Accounts
- Register and sign in using ASP.NET Identity.
- Manage account and password-related settings.
- Checkout requires an authenticated customer account.
Administration
- Admin dashboard.
- Create, edit, and delete products.
- Create, edit, and delete product categories.
- View orders and update order statuses.
- Admin controllers are protected using the Admin role.
Payment Disclaimer
The current checkout controller contains a payment-processing placeholder. It marks an order as Payment Processed in the demo flow, but the repository does not implement a real payment gateway integration. Do not treat this as live payment processing.
Technology Stack
Area	Technology
Web application	ASP.NET MVC 5.2.3
Runtime	.NET Framework 4.6.1
Language	C#
ORM	Entity Framework 6.2
Database	Microsoft SQL Server
Dependency injection	Unity
Authentication	ASP.NET Identity 2 / OWIN
UI	Razor, Bootstrap 3, jQuery
Unit testing	MSTest 1.2


Versions are based on the project and NuGet configuration files in this repository.
Solution Structure
The Visual Studio solution is located at MyShop/MyShop.sln.
Project	Responsibility
MyShop.Core	Domain models, repository/service contracts, and view models
MyShop.Services	Basket and order business services
MyShop.DataAccess.SQL	Entity Framework context, SQL repository, and database migrations
MyShop.DataAccess.InMemory	In-memory repository implementation
MyShop.WebUI	ASP.NET MVC application, controllers, Razor views, authentication, and dependency registration
MyShop.WebUI.Tests	Controller tests using MSTest


The web application currently registers SQL repository implementations through Unity. The in-memory repository is included as an alternative implementation.
Prerequisites
- Windows
- Visual Studio with ASP.NET web development support
- .NET Framework 4.6.1 Developer Pack / targeting pack
- SQL Server or SQL Server Express
- NuGet package restore support
Getting Started
1. Clone the repository:
   git clone https://github.com/AmitabhBaidehi/MyShop.git
2. Open MyShop/MyShop.sln in Visual Studio.
3. Restore the solution's NuGet packages.
4. Make sure a SQL Server instance is available.
5. Update the DefaultConnection connection string in MyShop/MyShop.WebUI/Web.config.
   The checked-in configuration currently points to localhost\SQLEXPRESS and a database named MyShop.
6. Apply the existing Entity Framework migrations. In Visual Studio Package Manager Console, select MyShop.DataAccess.SQL as the default project and run:
   Update-Database -StartUpProjectName MyShop.WebUI
   The repository contains explicit migrations; automatic migrations are disabled.
7. Set MyShop.WebUI as the startup project and run the application.
If your SQL Server instance, permissions, or database name differ, update the connection string before applying migrations.

Running Tests
Build the solution, then run the tests through Visual Studio Test Explorer.

Test project: MyShop.WebUI.Tests

The test project uses MSTest.
Configuration and Security Notes
- The Entity Framework connection string is named DefaultConnection.
- Do not commit production credentials or environment-specific secrets.
- Admin functionality requires a user assigned to the Admin role. No default admin credentials are documented in this repository.
- The checkout flow is demonstrative and requires a trusted payment provider integration before processing real transactions.
- Review authentication, authorization, input validation, file uploads, error handling, and deployment configuration before exposing the application publicly.
Contributing
1. Create a feature branch.
2. Keep changes focused and include tests where practical.
3. Build the solution and run the available tests.
4. Open a pull request describing the change and any required configuration updates.
License
No license is currently specified in this repository. Unless a license is added, the source should not be assumed to be available for unrestricted reuse.
