🛒 Product Management System (Maven Project)

A simple Product Management Web Application built using Java + Maven that allows users to:

Add a product

Enter product details (Name, Price, Quantity)

Submit the form

Automatically redirect back to the previous page

Display the added product details on the same page

📌 Features

Maven-based project structure

Add Product form

Fields:

Product Name

Product Price

Product Quantity

Redirects to previous page after submission

Displays added product details

Clean MVC architecture

Easy to extend

🏗️ Technologies Used

Java

Maven

Servlet/JSP

HTML/CSS

Apache Tomcat Server

📂 Project Structure
product-management/
│
├── pom.xml
├── src/
│   └── main/
│       ├── java/
│       │   └── com/product/app/
│       │       ├── controller/
│       │       │   └── ProductController.java
│       │       ├── model/
│       │       │   └── Product.java
│       │       └── service/
│       │           └── ProductService.java
│       │
│       └── webapp/
│           ├── index.jsp
│           ├── addProduct.jsp
│           └── display.jsp
│
└── README.md

<img width="419" height="262" alt="Screenshot 2026-02-25 090907" src="https://github.com/user-attachments/assets/6dd6802d-a12d-4fd6-afd6-1dc94eb30ffd" />

🧾 Product Fields
Field Name	Type
name	String
price	double
quantity	int
🔁 Application Flow

User opens Add Product Page
<img width="617" height="340" alt="Screenshot 2026-02-25 090922" src="https://github.com/user-attachments/assets/ba52e56f-d783-404a-8f25-b0697ca363e8" />

Enters:

Product Name

Price

Quantity

Clicks Submit

Data is sent to servlet/controller

Product is processed

User is redirected back to previous page
<img width="841" height="394" alt="Screenshot 2026-02-25 101506" src="https://github.com/user-attachments/assets/c5b11d8b-4c1f-4613-b08f-68b79078c340" />

Entered product details are displayed

🔄 Redirect Logic

After adding a product:

The application uses server-side redirect

The same page reloads

Product details appear below the form
