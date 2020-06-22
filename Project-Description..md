Welcome to the PayZap_PaymentGateway_Project wiki!

# Overview :-
 This application is a simple Payment Gateway app, that receives payment from customers through card payment. It includes all the steps of a real card transaction from validation to authentication, by sending value to the "payment network provider" and "issuing bank". 


## Package, Class and Variable Definition :-

**src/main/java/com.payzap** - > Contains two classes, **PayzapApp** and **PayZapController**. 
 _PayzapApp_ - > contains the main class of the project. We run this class to start the server.
_PayZapController_ - > It is annotated with @Controller, and it contains all the methods where 
                                                the mapping with the JSP pages are done.


**src/main/java/com.payzap.beans** - > Contains the POJO classes required in the project. The POJO classes for this project are : **MerchantBean, IssuingBankBean, HDFCBean, JPMCBean, BOIBean, SBIBean**.

### MerchantBean Variables :-  
It contains 2 variables, _**cardNumberFormat**_ (String) and _**networkName**_ (String).The string _cardNumberFormat_ stores the number format of the card number on the card, which indicates which network the card belongs to. Similarly the string networkName stores the name of the network the cardNumberFormat it indicates to. The class has been annotated with @Entitiy, to mark that the class forms a table in the Data Base in the name of "_merchantdata_". 

### IssuingBankBean :-
It also contains two variables, _**bankID**_ (String) and _**bankName**_ (String). the String _bankID_ stores the ID of the issuing bank, while _bankName_ stores the name of the name of the issuingBank. This class hass also been annotated with @Entity, and hence it forms a table in the name of "issuingbankdata" in the Data Base.


