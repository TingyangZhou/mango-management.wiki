## Sign Up
* I want to be able to create a new account for the site as an un-registered user.
* When I am on the /signup page: I can enter my email address and password to create an account
* Website should log me in upon new account creation.
* When I enter invalid data into the sign-up form: I would like the website to inform me of invalid data I have input and indicate the bounds of that input.
* I would like the website to outline the requirements for the password as I begin to type it in, validating as I go!


## Login 
* Implement a login form for user authentication.
* Include a demo-user login option for testing and exploring the application without creating a new account.
* When I enter invalid data on the login form, I would like the site to inform me that I have entered Invalid Credentials without being too specific.

## After Login, landing page displays the dashboard with the following features:
* Navigation Bar: Located at the top of the page, it includes links to Dashboard, Properties, and Invoices.
* Profile Dropdown Menu: When logged out, it displays Sign In and Sign Up buttons. When logged in, it greets the user and provides a Log Out button.
* Dashboard: the left panel displays collection statistics, including income information. The right panel shows occupancy statistics.
	
## Properties (Feature 1: CRUD)
### View all Properties:
* The Properties link in the navbar takes users to a Properties List Page.
* From there, users can select a specific property to view its Property Detail Page.
	
### Create Property: 
* User can add a new property by clicking on 'new property' button. After creating a new property, automatically return to property  list page.
	
### View Property Detail:
* Clicking on a specific property in the property list takes the user to a property detail page. This page serves as the central hub for managing everything related to a property, including its tenants and leases. 
* This page contains basic info about the property, with buttons to edit/delete a property. 
* If there is no active lease nor tenants associated with this property, it will have an 'Delete Property' button
	
### Update Property:
* On property detail page, I should be able to update a property detail by clicking "edit property" button.
	
### Delete a Property:
* On property detail page, I should be able to delete a property by clicking "delete property" button.
	
## Leases (Feature2 : CRUD):
	
### Read lease
* on a property detail page, I should be able to view the active lease associated with this property.
	
### Add Lease
* There is a button to create a lease directly linked to this property. Users can specify details like start and end dates, deposit, rent, and associated tenant. 
* Button is hidden if the property already has an active lease.
	
### Edit lease: 
* Update lease: user can click on "Edit lease" button to edit the current lease.
* Terminate lease: lease will be automatically be inactive if expired or the owner can terminate the lease by clicking the "terminate" button.
	
### Delete lease
* I should be able to delete a lease if I click on the "delete lease" button	
	
## Tenants (Feature 3: CRUD):
	
### Read list of tenants
* On property detail page, I should be able to see a table that lists all tenants associated with this property, with options to edit or delete each tenant.
### Add/Edit Tenant
* Button to  add or edit a tenant directly linked to this property. This opens a form modal where users can enter tenant information, automatically associating the tenant with the property.
### Remove tenants
* There is a 'remove' button next to the tenant's name.
* I should not be able to remove all the tenants if there is an active lease
	
## Invoice Section (Feature 4: CRUD):
### Read invoices
* Clicking on "Invoice" in navigation bar will lead you to a list of invoices.
* I should be able to see the status of each invoice as paid, unpaid, or overdue.
* If I click on one invoice, it should take me to the invoice detail page.
	
### Create new invoice
* A new Invoice button on the top right in invoice page. If you click that button, a new invoice page shows up that allows user to create a new invoice.
### Update an invoice
* In invoice detail page, a user can click  "Mark as paid" button to confirm a payment. If the invoice is paid, the status will be switched to paid.
### Delete an invoice
* A user can delete an invoice by clicking "delete" button in invoice detail page.
		
	
	
		

