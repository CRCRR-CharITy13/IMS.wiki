## Initial Project

The project was initially (pre-July 2022) a Python program which as running as a local app.

From July 2022 - October 2022, an effort was done to convert the Python program to a web-based solution.

We have since taken up the project with a brand-new focus, as outlined in Design Documentation[].

# Roadmap

## Phase 1
The conversion of the Excel spreadsheet into an equivalent web-based solution.
- [x] Create a database
    - [x] Create the schema of entities
    - [x] Design the relationships
- [X] Create an API
    - [x] Create the router
    - [x] Connect with the database
    - [x] Manage authentication
    - [X] Create CRUD functions for each of the entities
        - [x] Items
        - [x] Locations
        - [x] Clients
        - [x] Orders
        - [X] Donors
        - [X] Donations
    - [x] Manage locations (addition and removal of items to locations)
    - [X] Manage transaction items (addition and removal of items to transactions)
    - [x] Create logs
- [x] Create a front-end
    - [x] Create login & registration pages
    - [x] Implement a sidebar
    - [x] Connect front-end to API
    - [X] Create pages for each entity
        - [x] Items & Locations
        - [X] Transactions
        - [X] Clients & Donors
        - [x] Admin
        - [x] Logs
    - [X] Implement CRUD method functionality to each page
        - [x] Items & Locations
        - [X] Transactions
        - [X] Clients & Donors
        - [x] Admin
        - [x] Logs

## Phase 2
Further features for the application, mainly focused on interaction with the Woocommerce storefront.
- [ ] Woocommerce connectivity
    - [ ] Fetch and update transactions according to store
    - [ ] Update the stock of items in the store
- [ ] Transactions refresh
    - [ ] Add concept of fulfillment of transaction
    - [ ] Create invoices based on transaction
- [ ] Items refresh
    - [ ] Handle ghost items (reserved by transaction but not taken)

## Phase 3
Analytics & UX improvements
- [ ] Analytics
    - [ ] Reports of various statistics
    - [ ] Generate PDFs and Excel Spreadsheets
- [ ] Generate tax write offs
- [ ] Implement import & export of data
     - [ ] Items
     - [ ] Transactions
     - [ ] Clients & Donors
- [ ] UX
    - [ ] Complete review of workflow
    - [ ] Update according to the comments
- [ ] Graphical updates
    - [x] Dark mode
    - [ ] Create a more unique and complete design concept