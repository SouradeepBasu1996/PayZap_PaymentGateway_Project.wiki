Welcome to the PayZap_PaymentGateway_Project wiki!

# Overview :-
 This application is a simple Payment Gateway app, that receives payment from customers through card payment. It includes all the steps of a real card transaction from validation to authentication, by sending value to the "payment network provider" and "issuing bank". 


## Package, Class and Variable Definition :-

**src/main/java/com.payzap** - > Contains two classes, **PayzapApp** and **PayZapController**. 
 _PayzapApp_ - > contains the main class of the project. We run this class to start the server.
_PayZapController_ - > It is annotated with @Controller, and it contains all the methods where 
                                                the mapping with the JSP pages are done.


**src/main/java/com.payzap.beans** - > Contains the POJO classes required in the project. The POJO classes for this project are : **MerchantBean, IssuingBankBean, HDFCBean, JPMCBean, BOIBean, SBIBean**.

