
# Introduction
## What is an online bookstore?

Welcome to our online bookstore! Whether you're an avid reader, a student, or someone looking for a good read, we've got you covered. Our virtual shelves are stocked with a wide range of books spanning various genres, from gripping thrillers to , thought-provoking non-fiction to enchanting fantasy.

Browse through our curated collections or search for your favorite authors and titles. With convenient browsing options and secure payment methods, finding and purchasing your next literary adventure has never been easier.

# Actors
Customer : It is the target group and is responsible for purchasing, payment, and search operations.

Author :  An author who has their books available on the online bookstore. 

# use case
 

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


# Use case 
![image](https://github.com/aboodali123/Online-Bookstore21/assets/163131975/ffda561b-0a6c-480b-aa23-14480f6aa5fb)

# use case description

| use case name | online book store |
---|---|
|Primary Actors| Customer |
|Secondary Actors| Author |
|Precondition| Customer must be logged into the online bookstore.
|             | Author availability must be known.
|postcondition| Customer must choose the book.
|             | Customer must add the book to the shopping basket.
|Normali Flow | Customer chooses the preferred book.
|             | Customer provides buying step.
|             | Buying confirmation is received.
|             | Customer selects desired data book.
|             | Platform checks book availability for the selected date and time.
|             | Customer provides payment details.