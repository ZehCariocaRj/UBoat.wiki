Long stuff incoming

Long stuff incoming
Installation :

Install Xampp
* You need PHP 7.0 strictly don't complain later
* Install PMA because we are lazy ( thank me later )

 Database Config :

* Make a database named 'uboat'
* Rename uboat.sql located in /Panel/uboat.sql to uboat.sql.zip
* Now import uboat.sql.zip in PhpMyAdmin to the database uboat you created

![](https://camo.githubusercontent.com/87a1c65977cb86b13011a645bdca194d6556bccd/68747470733a2f2f696d6167652e6962622e636f2f646d6a657a542f53637265656e73686f745f31312e706e67)

Panel Config :

* Locate /Panel/private/config/config.php
* Now edit it the url localhost/PHP/ with your C2 host url

** now look for the keyword "db" **

1. username :- your mysql user
2. password :- your mysql password
3. host :- leave it as it is
4. dbname :- It's the database you created earlier remember " uboat " ?

![](https://camo.githubusercontent.com/6a89b275af494dd7928292bf903ce31182de6dd0/68747470733a2f2f696d6167652e6962622e636f2f68364279746f2f53637265656e73686f745f31322e706e67)

Login Config :

Now choose a user/password credential for the login

* Say for example :-
1. user :- root
2. password :- root Kay ?
* For generating the password locate to /Panel/test.php

https://camo.githubusercontent.com/0d6ba1fe3b712f6215f161c64ff9673d9545438a/68747470733a2f2f696d6167652e6962622e636f2f6e4e76534b542f53637265656e73686f745f31332e706e67

You can change the keyword root to your desired password We are using root since we chose to here :p

* Visit www.url.com/Panel/test.php from your browser and copy the generated hash 

https://camo.githubusercontent.com/1cf78799a0c689e6963ddc7705c953a19c5f5d11/68747470733a2f2f696d6167652e6962622e636f2f6279584765542f53637265656e73686f745f31342e706e67

You are almost done !!

* Now open PhpMyAdmin and locate the table user in database you created uboat
* Change the hash in the password column

https://camo.githubusercontent.com/eca76e59b428c3e55c7f4ca4211ba58d1757c03e/68747470733a2f2f696d6167652e6962622e636f2f6d6b7638746f2f53637265656e73686f745f31352e706e67

** Yay everything done **

* -> Now login by visiting http://url.com/Panel/login
Once you login you'll get something like this

![](https://camo.githubusercontent.com/c9bd0a23766cf9829815c190fee6ee07b1ee78fa/68747470733a2f2f707265766965772e6962622e636f2f6556645765542f53637265656e73686f745f372e706e67)