
# ARP Wave Manual

## Summary
### 1. What is ARP Wave?
### 2. Technologies
### 3. Running ARP Wave
### 4. System Resources
**4.1 Dashboard**

**4.2 Devices**

**4.2.1 New Device**

**4.2.2 Show (Device)**

**4.3 Categories**

**4.3.1 New Category**

**4.3.2 Show (Category)**

**4.4 Users**

**4.4.1 New User**

**4.4.2 Show (User)**

**4.5 Protocols**

**4.6 Library**

**4.7 Payments**

**4.8 Support**

**4.9 Terms of use**
### 5. System Rules
### 6. Releases
### 7. Next Steps

## 1. What is ARP Wave?

ARP Wave is a system to manage a routine of exercises.  :grimacing:

## 2. Technologies

Ruby v2.7.4

Rails v6.1.4

Mysql2 v0.5.3

## 3. Running ARP Wave

First, is necessary to clone the project from the main branch: `git@github.com:sygnalgroup/arp-wave-api.git`

After cloning, got to the project folder and run `bundle` and then `yarn` commands to install all gems of the project.

Run `rails db:create` to create the project database.

Run `rails db:migrate` to apply all Schema alterations.

To use this project properly is necessary to replace the credential files inside the project. Ask for an administrator for the updated credential files, then go to the project folder **Config** > **Credentials** and replace the files. With the system console, run the `EDITOR=nano rails credentials:edit --environment development` command to edit **YOUR** database information access (username and password).

On the terminal, run `rails s` and in another terminal tab run `./bin/webpack-dev-server`; the system should be able to be used at any navigator with the link `http://localhost:3000/`. Another way to execute this project is by running `foreman start -f Procfile.dev`, then will not be necessary to use two different terminals.

## 4. System Resources

**4.1 Dashboard tab**

The Dashboard tab will show the number of Protocols, Users, Devices em Subscribers registered on the system. Except for Subscribers, the other cards has a button named "View all", which redirects you to the respective tab.

**4.2 Devices**

This tab shows all devices registered on the system and lets you register new devices.

**4.2.1 New Device:**

Before the table where the devices are registered, is available a button named New device where you can register a fresh new device, with Name, First digits, Description, Price, and an image. On this screen, another two buttons are available: Back to Device list and Save. Back to Device list will send you back to the device list and the Save button will register the new device on the system.

**4.2.2 Show:**

The Show button will redirect you to a page where you will see all the device information. Yet on this page, a drop-down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete.

The Back button will redirect you to the device list page.

The Edit button lets you edit all the information about the device.

The Delete button will open an alert box asking if you are sure you want to delete. If you click yes, the device will be deleted immediately, if you click cancel, the alert box will be closed and you will see the Show screen again.

**4.3 Categories**

This tab will show all the exercise categories created on the system. It will be shown the Name, Description, and if the category is active or not. Two other buttons are available: New category and Show.

**4.3.1 New Category:**

Before the table where the categories are registered, is available a button named New category where you can register a fresh new category, with Name, Description, an image, and a checkbox to set the category to active or inactive. On this screen, another two buttons are available: Back to Category list and Save. Back to Category list will send you back to the category list and the Save button will register the new category on the system.

**4.3.2 Show:**

The Show button will redirect you to a page where you will see all the category information. Yet on this page, a drop-down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete.

The Back button will redirect you to the category list page.

The Edit button lets you edit all the information about the category.

The Delete button will open an alert box asking if you are sure you want to delete. If you click yes, the category will be deleted immediately, if you click cancel, the alert box will be closed and you will see the Show screen again.

**4.4 Users**

This tab will show all the users registered on the system. Will be shown the Name, Email, and phone of each user. Two other buttons are available: New user and Show.

**4.4.1 New Users**

Before the table where the users are registered, is available a button named New user where you can register a fresh new user, with Name, Last Name, Email, Phone, Role name, if it is commercial or not, and a checkbox to set the user to active or inactive. 

On this screen, another two buttons are available: Back to Category list and Save. Back to Category list will send you back to the category list and the Save button will register the new category on the system.

**4.4.2 Show:**

The Show button will redirect you to a page where you will see all the user information. Yet on this page, a drop-down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete. 

The Back button will redirect you to the user's list page.

The Edit button lets you edit all the information about the user.

The Delete button will open an alert box asking if you are sure you want to delete. If you click yes, the user will be deleted immediately, if you click cancel, the alert box will be closed and you will see the Show screen again.

Another button available is New Device, which let you add a device for this user with a Device and his Serial Number (both fields are required).

Two tables are displayed after the Show User table: Devices and Protocols.

Devices show all devices used by this user and the serial number of each device. Protocols show all protocols used by this user, the renew button, Answers, and Logs of each protocol.

A Log will count when the user joins and click on the image of the question.

**4.5 Protocols**

This tab will show all the protocols registered on the system. Will be displayed Name, Status, Price, Renew Price, Type, and Image. Two other buttons are available: New protocol and Show.

**4.5.1 New Protocol**

Before the table where the protocols are registered, is available a button named New protocol where you can register a fresh new protocol, with Name, Description, Type of protocol, Category, Device, Price of protocol, Renew price, Status, Image, and Video. Images and Videos can be uploaded when a protocol is being created, or use any available in the library.

On this screen, another two buttons are available: Back to Protocol list and Save. The Back to Protocol list will send you back to the protocol list and the Save button will register the new protocol on the system.

The last table on this page is to show (if chosen or uploaded) the video of the new protocol.

**4.5.2 Show:**

The Show button will redirect you to a page where you will see all the protocol information. Yet on this page, a drop-down button is available on the top right corner, named Actions. That button has 4 options: Back, Edit, Clone, and Delete. 

The Back button will redirect you to the protocol's list page.

The Edit button lets you edit all the information about the protocol.

The clone button will make a clone of the protocol, changing only the name for _YourProjectName_-CLONED for identification purposes only and the users registered on the original protocol will not be cloned.

The Delete button will open an alert box asking if you are sure you want to delete. If you click yes, the protocol will be deleted immediately, if you click cancel, the alert box will be closed and you will see the Show screen again.

The New day button will redirect you to a new page. On this page, you need to put a name for the new day. Two buttons are available: back and Save. The Back button will redirect you back to the Show Protocol page and Save will add the new day on the Days table.

The Days table will show all the days registered on this protocol only.

On the side of each day, there is an up arrow button. By clicking this button, it is possible to reorder the protocol day order in the table.

The New Step button is a button available on the side of each day too. By clicking this button, you will be redirected to the New Step page. On this page, you need to put a Name and a Description obligatorily. An explanation about the new step is optional same as Image and Video. A button save is available to register the new step and the button Back to return to the Protocol page.

The Clone button of the Day will work similarly to Protocol Clone, it will copy the day changing only the name to _DayName_ - cloned. 

The Show button (which stays beside the clone button) will redirect you to a page where all information about the step is described. On this page, you will see what day are you working on, and manage the steps. A table with the steps of the day will be shown, and 5 buttons will be available: Rules, Show, Edit, and delete for each step. Another button available is New Step, to create new steps for the day. Rules button will open a modal that shows all the rules of the step and there are 2 buttons available: New Step Rule to add a new rule and for each step on the list, will exist a Delete button. When clicking New Step Rule, the modal will expand and one by one 4 drop-down buttons will be shown when a previous field is chosen: first is Day, second is Step of rule, third is Question and the last is Option. To add the new Step Rule, click on Add button (which appears when the modal expands). To make the modal come back to normal size without closing it, just click on the red circle with a "-" signal on it. Clicking on the New Question button will redirect you to a page where a table will be available, with all questions about the step. A button named New question will be available, which opens a modal, where you can put a Title, Subtitle, Question type, an Image, and a Video for this new quest. An important resource of this modal is the Add KeyShort button, which will use/quote the answer from another day in the middle of the text. 

The Edit button will redirect you to another page, where the name of the day can be changed. 

The delete button will delete de day and all information about this specific day. Before deleting it, a window will open asking if you really want to delete it, if you click yes, the day will be deleted if click Cancel the window will close without deleting it.

The New User button will open a modal to add a new user to this protocol. In this modal, will be available a drop-down button with all users registered on the system.

The users table will show all users registered on this protocol. For each user of the table, will be available a button to renew the protocol date, Show Answers, Logs, and the expire date.

The Renew button will open a modal where you can change (renew) the protocol date. Another button named Update is available to apply the new date.

The Show Answers button will show the Days, the Steps of each day, and the questions of each step from each user of this protocol.

The logs button will show the name of the user, the day, the step, the action he did (if open the protocol, saw the image, or watch the video), and the date when he did it.

**4.6 Library**

This tab will show all the videos and images registered on the system. Will be displayed Name ad Type. Two other buttons are available: New Media and Show.

**4.6.1 New Media**

Before the table where the videos and images are registered, a button named New Media is available where you can register a new media, with Name and Media Type. Three other buttons are available on this page: Choose file, choose an image or video to be uploaded and registered, Back to library list, will return to media's list, and the Save button to add the new media on the library.

**4.6.2 Show**

The Show button will redirect you to a page where you will see all the media information. Yet on this page, a drop-down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete. 

The Back button will redirect you to the media list page.

The Edit button lets you edit the name of the media.

The Delete button will open an alert box asking if you are sure you want to delete. If you click yes, the media will be deleted immediately, if you click cancel, the alert box will be closed and you will see the Show screen again.

**4.7 Payment**

This tab will show all the information about payments on the system. Will be displayed the name of the user, when was paid, kind of service, Status, Amount, Summary, and the Show button for every payment.

**4.7.1 Show**

The Show button will redirect you to a page where you will see all the Payment information. Yet on this page, a drop-down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete. 

The Back button will redirect you to the payments list page.

The Edit button lets you edit Kind, Status, Amount, and Summary of the Payment.

The Delete button will open an alert box asking if you are sure you want to delete. If you click yes, the payment will be deleted immediately, if you click cancel, the alert box will be closed and you will see the Show screen again.

**4.8 Support**

This tab will show all the information about support on the system. Will be displayed the name of the user, when was requested, the email, type of support, Status, Amount, Summary, and the Show button for every payment.

## 5. System Rules

<u>Dashboard</u>: Draft protocols are not counted in the Total Protocols card.

<u>Devices</u>: If a device is deleted, **all** protocols who are using this device will be **deleted permanently** too.

<u>Categories</u>: If a category is deleted, **all** protocols who are using this category will be **deleted permanently** too.

<u>Users</u>: If a user is tagged with a Commercial box when created, a new session will be available for him on Library. In this new session, he needs to fulfill some videos to be prepared to be a seller of the system.

If a user is not tagged with the Active box when created or after editing, he will not be able to log in to the system and the message "User is blocked, contact the admin." will be displayed.

Answers and Logs panels can be accessed **only** by admin and super admin.

## 6. Releases
## 7. Next Steps