### Umbraco Installation and Setup Guide

Go to https://our.umbraco.org/documentation/Getting-Started/Setup/Install/
Choose WebMatrix Installation to install Umbraco

a. The WebMatrix installation is the recommended process for this guide

WebMatrix Installation

1. Go to http://www.microsoft.com/web/webmatrix/ and download WebMatrix 3 for free.

2. Once installed, launch WebMatrix.

3. From the three options shown, choose the option New. Then choose App Gallery.
 
4. In the search box in the top right hand corner, type "Umbraco".
 
5. From the results select the item marked Umbraco CMS. Click Next.
6. In the Site Name box give your site an appropriate name and click Next again.
The list of items may be more than just Umbraco as shown in the screenshot. This is because WebMatrix uses the Web Platform installer behind the scenes to install Umbraco and will also download any other software that is required in order for the website to run.

7. The next screen presents you with two options for the database to be used by Umbraco. Choose the option marked SQL CE Server (Installed) and click Next. This is the quickest and easiest option to get started with Umbraco - especially for small sites - and uses a file stored on disk as the database.
 
If you need to migrate your database from SQL CE Server to the full edition of SQL Server, you can do it at a later point.

8. Accept the licensing terms and conditions by clicking I Accept.
9. WebMatrix will download the required files to run Umbraco. Once done you will see a confirmation message.
 
10. To host Umbraco on Microsoft Azure, select your Umbraco site files afterwards and click Publish on top right. Then sign in with your Microsoft Azure account (You may register for a month long trial account). This will then publish the Umbraco CMS website files onto the Microsoft Azure hosted site and URL.

11. Wait until the publishing completes, you should then be able to access the URL that popups to give you access to your Umbraco website