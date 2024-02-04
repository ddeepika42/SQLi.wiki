## 1. Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
This lab contains a SQL injection vulnerability in the product category filter. When the user selects a category, the application carries out a SQL query like the following:
**SELECT * FROM products WHERE category = 'Gifts' AND released = 1**

To solve the lab, perform a SQL injection attack that causes the application to display one or more unreleased products.

-Modify the category parameter, giving it the value **'+OR+1=1--**
* 1=1 part is a condition that always evaluates to true.
* So, when combined with the comment indicator (--), it's an attempt to manipulate a query to always return true, which could be used to bypass authentication or retrieve unauthorized data.

-The response in the category=Accessories consists of products such as
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/454ac5db-f8fe-49aa-8ddb-2fa5ba8b2868)

-The response now contains one or more unreleased products. 
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/6537bc99-03c4-4ddd-861c-bb3d9715be49)

## 2. Lab: SQL injection vulnerability allowing login bypass
 This lab contains a SQL injection vulnerability in the login function.

To solve the lab, perform a SQL injection attack that logs in to the application as the **administrator** user. 

-Perform SQLi attack and login in as administrator user.
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/2b2df46b-a7cb-46fb-bc4d-09f3630f8cd6)

-Navigate to the login page, through My Account in the webpage
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/64136279-b17b-4900-8e8f-0dc15ea9324a)

-Perform a SQLi for the user **administrator**
-Give the username as administrator'--, password as any name(eg. admin)

-SQL injection, the attacker is trying to manipulate a query by injecting this string to comment out the rest of the original query.

-SELECT * FROM users WHERE username = 'administrator'-- AND password = 'some_password';

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/f26e1156-be4b-467b-b958-29eb10d21f8f)

## 3. Lab: SQL injection attack, querying the database type and version on Oracle
 This lab contains a SQL injection vulnerability in the product category filter. You can use a UNION attack to retrieve the results from an injected query.

To solve the lab, display the database version string. 

-Burp Suite acts as an intercepting proxy, allowing users to intercept and modify HTTP requests and responses between the browser and the web server.

-The query is returning two columns, both of which contain text, using a payload like the following in the category parameter = Accessories.

![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/507686ca-3dd7-4825-b74a-af4486fcd030)

-Display the payload database version
![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/16f4ed60-9326-4e60-97f5-ac6414e71d44)


![image](https://github.com/ddeepika42/SQL-Injection-1/assets/59677495/14e6d33c-fa39-4b33-80dd-be60bc86facb)