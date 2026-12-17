# Student 20 - FSD-II Practical Exam

## Program 1 (E07): JSP and Servlet Student Registration Form

Folder: `Student20_P1`

Develop a basic student registration workflow using a JSP/HTML form, a servlet and a result JSP. Collect roll number, name, course, semester and city. The servlet must read the submitted values, validate required fields, store the values as request attributes and forward the request to the result JSP using RequestDispatcher.forward(). Display a confirmation page or a clear validation message.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H05): Online Shopping Order Workflow Using RequestDispatcher and Redirect

Folder: `Student20_P2`

Develop an online shopping order application using JSP/HTML and servlets. The order form must collect customer details, product, quantity and delivery option. An OrderServlet validates the input, calculates item total, discount and delivery charge, then places the calculated values in request attributes and forwards to an OrderSummary JSP using RequestDispatcher.forward(). For invalid input, use sendRedirect() to return to the order form with an appropriate status indicator. Demonstrate and explain getParameter() versus getAttribute(), forward versus redirect, and the difference in request handling.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).
