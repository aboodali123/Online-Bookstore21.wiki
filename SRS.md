# Table of content

1. [Introduction](#Introduction)
1. [Actors / Roles](#Actors-/-Roles)
1. [Context](#Context)
1. [Use case](#Use-case)
1. [Funcitional Requirements](#Funcitional-Requirements)
1. [Quality Attributes](#Quality-Attributes)
1. [Constraints](#Constraints)
1. [Assumptions](#Assumptions)

# Introduction

In the bustling heart of our community lies a haven for all those who cherish the magic of literature - Pages & Prose. With shelves that stretch toward the heavens and the scent of ink lingering in the air, our bookstore is more than just a gathering of books; it's a sanctuary where stories come alive and imaginations take flight.

Step through our doors and embark on a journey through literary realms both familiar and uncharted. From the classics that have withstood the test of time to the latest releases that stir the soul, Pages & Prose houses a treasure trove of tales waiting to be discovered.

## What is an online bookstore?

Welcome to our online bookstore! Whether you're an avid reader, a student, or someone looking for a good read, we've got you covered. Our virtual shelves are stocked with a wide range of books spanning various genres, from gripping thrillers to , thought-provoking non-fiction to enchanting fantasy.

Browse through our curated collections or search for your favorite authors and titles. With convenient browsing options and secure payment methods, finding and purchasing your next literary adventure has never been easier.

# Actors
Customer: It is the target group and is responsible for purchasing, payment, and search operations.

Author:  An author who has their books available on the online bookstore. 

# context diagram

![WhatsApp Image 2024-05-18 at 21 53 14_e689330b](https://github.com/aboodali123/Online-Bookstore21/assets/163131975/8e4751c6-7371-44b0-8685-d32f1bfe7daa)

# use case
 
![WhatsApp Image 2024-05-18 at 19 32 13_c4fb7226](https://github.com/aboodali123/Online-Bookstore21/assets/163131975/f23e8e2f-4704-4ddc-b081-006b4dbb3872)

# use case description


| use case name | User name and password |
---|---|
|Primary Actors| Customer |
|Secondary Actors|  login |
|Precondition| The password must meet certain criteria to ensure security This often includes requirements such as a minimum length a mix of uppercase and lowercase letters numbers and special characters These criteria help strengthen the password against potential attacks
|postcondition| The user is able to reset their password to a new one securely The old password is invalidated and the new password is updated in the database The user can log in using the new password.
|Description| A username is a unique identifier chosen by the user during the registration process It serves as the user's identity when logging into the online bookstore's system Usernames are often used in conjunction with passwords to authenticate users and grant them access to their accounts Usernames can be alphanumeric and may contain special characters, depending on the system's requirements Usernames are typically publicly visible within the bookstore's system, allowing users to interact with each other, such as leaving reviews or participating in discussions

| use case name | Choose book |
---|---|
|Primary Actors| Customer |
|Secondary Actors| None |
|Precondition| The bookstore's database must contain a selection of books available for browsing and purchase The system should display accurate and up-to-date information about each book including title author description
|postcondition| If the user chooses to add a book to their cart The selected book is successfully added to the user's shopping cart The total price of the user's cart is updated to reflect the addition of the selected book The user is provided with options to continue shopping or proceed to checkout.
|Description| Upon accessing the online bookstore's website or application, users are presented with a user-friendly interface designed to facilitate book discovery Users can navigate through various sections such as "Featured Books" "Best Sellers" "Genres" or "Search" to explore the bookstore's collection.

| use case name | shopping basket |
---|---|
|Primary Actors| Customer |
|Secondary Actors| None |
|Precondition| The user must be authenticated, either by logging into their existing account or proceeding as a guest (with limited functionalities) If the user is a guest, they may be prompted to create an account during the checkout process to proceed with their purchase.
|postcondition| After the user adds an item to the shopping basket The selected book is successfully added to the user's shopping basket The total quantity and cost of items in the shopping basket are updated accordingly The user may proceed to checkout or continue shopping with the updated shopping basket.
|Description| Upon adding the first item to the shopping basket, a visible icon or button representing the shopping basket appears in the user interface typically located in the header or navigation bar Clicking on the shopping basket icon or button opens a dropdown or modal window displaying the contents of the user's shopping basket.

| use case name | buying |
---|---|
|Primary Actors| Customer |
|Secondary Actors| bank |
|Precondition| The user must have selected one or more items to purchase and added them to their shopping basket The shopping basket should display the selected items their quantities and the total cost allowing the user to review their choices before proceeding.
|postcondition| After the user completes the purchase an order confirmation page or message is displayed confirming that the transaction was successful The confirmation includes details such as the order number purchased items total cost and estimated delivery date
|Description| After adding desired books to the shopping basket the user proceeds to checkout by clicking on the "Checkout" button or a similar option.

| use case name | Add books |
---|---|
|Primary Actors| Author |
|Secondary Actors| edit books |
|Precondition| The online bookstore's database must include the books authored by the specific author Books authored by the author should be properly categorized and listed within the system.
|postcondition| After the user selects and adds books authored by the specific author to their shopping basket The selected books are successfully added to the user's shopping basket The shopping basket reflects the addition of the author's books including their titles quantities and prices.
|Description| The system displays a list of books authored by the selected author Each book listing includes essential information such as title cover image author name description price and format options.






# Functional Requirements
 Functional requirements for an online bookstore typically include features and capabilities that enable users to browse, search for, purchase, and manage books. Here's a breakdown:

1.User Registration and Authentication:
Users should be able to create accounts, log in, and log out securely.
Password recovery/reset functionality should be provided.

2.Browse and Search Functionality:
Users should be able to browse books by category, genre, author, or other criteria.
A search function should allow users to find books by title, author, keyword, etc.
Filtering options (e.g., price range, publication date) can enhance the browsing experience.

3.Shopping Cart:
Users should be able to add books to their shopping carts for later purchase.
The cart should display the total price and allow users to modify quantities or remove items.

4.Checkout Process:
A streamlined checkout process should guide users through entering shipping and payment information.
Multiple payment options (credit/debit cards, PayPal, etc.) should be supported.
Users should receive confirmation emails after successful purchases.

5.User Profiles and Order History:
Users should have profiles where they can manage personal information, view order history, and track shipments.
Order history should include details such as order date, items purchased, and status (e.g., 

6.WIshlist/Favorites:
Users should be able to save books they're interested in for future reference.
Wishlist functionality allows users to keep track of desired items and receive notifications for price drops or availability.

# Quality Attributes
 Quality attributes for an online bookstore encompass various characteristics that contribute to the overall user experience, performance, reliability, security, and maintainability of the platform. Here are some key quality attributes:

1.Usability: The website should be intuitive and easy to navigate, with clear navigation paths and user-friendly interfaces. This includes accessibility considerations for users with disabilities.

2.Performance: The website should load quickly, with minimal latency for browsing, searching, and purchasing books. Performance optimizations should be implemented to handle peak traffic loads efficiently.

3.Reliability: The bookstore should be available and functional 24/7, with minimal downtime for maintenance or updates. Robust error handling and recovery mechanisms should be in place to handle exceptions gracefully.

4.Scalability: The platform should be able to scale horizontally or vertically to accommodate increasing numbers of users, books, and transactions without sacrificing performance or reliability.

5.Security: Strong security measures should be implemented to protect user data, including personal information, payment details, and browsing history. This includes encryption, secure authentication mechanisms, and protection against common web vulnerabilities.

# Constraints
Constraints for an online bookstore can arise from various factors, including technical limitations, regulatory requirements, budgetary constraints, and business considerations. Here are some common constraints:

1.Budget: The development and maintenance of the online bookstore must operate within a specific budget, limiting the resources available for infrastructure, development, marketing, and other expenses.

2.Technology Stack: Constraints may exist regarding the choice of technology stack, such as programming languages, frameworks, and hosting platforms. These constraints could be driven by factors like existing infrastructure, developer expertise, or licensing costs.

3.Regulatory Compliance: The online bookstore must comply with relevant laws and regulations governing e-commerce, data protection, taxation, and intellectual property rights. For example, compliance with GDPR, PCI DSS (Payment Card Industry Data Security Standard), and copyright laws may impose constraints on data handling, security practices, and content distribution.

# Assumptions
1.Internet Connectivity: Users accessing the online bookstore are assumed to have a reliable internet connection to browse, search for, and purchase books online. Limited internet access or connectivity issues may impact the user experience and accessibility of the platform.

2.Device Compatibility: The online bookstore is assumed to be compatible with various devices, including desktop computers, laptops, smartphones, and tablets. Users are expected to access the platform using modern web browsers and operating systems.





