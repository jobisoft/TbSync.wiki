It is indeed possible to use TbSync with self signed certificates, but you have to import the certificate of the signing authority (CA or root) or the certificate of the server itself into Thunderbird:

* In Mozilla Thunderbird, go to Tools > Options > Advanced > tab Certificates.
* Click on View Certificates and go to tab "Signing Authorities" or "Servers".
* Click on Add Exception.
* Enter the name of your mail server and click on Get Certificate.
* Save the exception. 