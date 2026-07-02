# Project Overview

This application is built with a modern full-stack architecture using:

* **Frontend:** Angular
* **Backend:** Express.js
* **Databases:** MongoDB and MySQL
* **State Management:** RxJS Subjects
* **Third-Party API:** Open-source Currency Exchange Rates API

## Getting Started

1. Register a new account or log in with your existing credentials.
2. After logging in, you will be redirected to the Orders.

## Orders

The default view after login displays your **Orders** page, where you can view all the orders associated with your account.

To create a new order:


* Click the option to create an order.
* Select one or more products from the product selection popup.
* Submit the order.

Each user can manage their own orders independently.

## Products

Navigate to the **Products** tab to view the list of available products.

Features include:

* View all available products.
* Create new products.
* The product catalog is shared across all users, meaning any product that is created becomes available to everyone.

## Currency Exchange

The application includes a **Currency Exchange** page that demonstrates third-party API integration.

This feature uses an open-source Currency Exchange Rates API to fetch and display the latest exchange rates.

After logging in, you can access this page from the navigation menu.

## State Management

The frontend uses **RxJS Subjects** for state management to enable reactive communication between Angular components. This allows application state and data updates to be shared efficiently without unnecessary API calls.

## Technology Stack

### Frontend

* Angular
* RxJS

### Backend

* Express.js
* REST APIs

### Databases

* MongoDB
* MySQL

## Features

* User registration and authentication
* Product management
* Order creation and management
* Shared product catalog
* Currency exchange rate integration using a third-party API
* Reactive state management with RxJS Subjects
* RESTful backend architecture
