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

ARP Wave is basically a system to manage a routine of exercises.  :grimacing:

## 2. Technologies

Ruby v2.7.4

Rails v6.1.4

Mysql2 v0.5.3

## 3. Running ARP Wave

First, is necessary to clone the project from main branch: `git@github.com:sygnalgroup/arp-wave-api.git`

After clone, got to the project folder and run `bundle` and then `yarn` commands to install all gems of the project.

Run `rails db:create` to create the project database.

Run `rails db:migrate` to apply all Schema alterations.

To use this project properly, is necessary to replace the credential files inside the project. Ask for an administrator the updated credential files, then go to project folder **Config** > **Credentials** and replace the files. With system console, run `EDITOR=nano rails credentials:edit --environment development` command to edit **YOUR** database information access (username and password).

On terminal, run `rails s` and in another terminal tab run `./bin/webpack-dev-server` and the system should be able to be used at any navigator with the link `http://localhost:3000/`. Another way to execute this project is running `foreman start -f Procfile.dev`, then will not be necessary use two different terminals.

## 4. System Resources

**4.1 Dashboard tab**

Dashboard tab will show the quantity of Protocols, Users, Devices em Subscribers are registered on the system. Except Subscribers, the other cards has a button named "View all", who redirects you to the respective tab.

**4.2 Devices**

This tab shows all devices registered on the system and let you register new devices.

**4.2.1 New Device:**

Before the table where the devices are registered, is available a button named New device where you can register a fresh new device, with Name, First digits, Description, Price and an image. On this screen, another two buttons are available: Back to Device list and Save. Back to Device list will send you back to device list and Save button will register the new device on the system.

**4.2.2 Show:**

Show button will redirect you to a page where you will see all the device information's. Yet on this page, a drop down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete.

Back button will redirect you to the device list page.

Edit button let you edit all the information about the device.

Delete button will open a alert box asking if you are sure you want to delete. If click yes, the device will be deleted immediately, if click cancel, the alert box will be closed and you will see the Show screen again.

**4.3 Categories**

This tab will show all the exercises categories created on the system. Will be showed Name, Description and if the category is active or not. Two other buttons are available: New category and Show.

**4.3.1 New Category:**

Before the table where the categories are registered, is available a button named New category where you can register a fresh new category, with Name, Description, an image and a checkbox to set the category to active or inactive. On this screen, another two buttons are available: Back to Category list and Save. Back to Category list will send you back to category list and Save button will register the new category on the system.

**4.3.2 Show:**

Show button will redirect you to a page where you will see all the category information's. Yet on this page, a drop down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete.

Back button will redirect you to the category list page.

Edit button let you edit all the information about the category.

Delete button will open a alert box asking if you are sure you want to delete. If click yes, the category will be deleted immediately, if click cancel, the alert box will be closed and you will see the Show screen again.

**4.4 Users**

This tab will show all the users registered on the system. Will be showed Name, Email and phone of each user. Two other buttons are available: New user and Show.

**4.4.1 New Users**

Before the table where the users are registered, is available a button named New user where you can register a fresh new user, with Name, Last Name, Email, Phone, Role name, if it is commercial or not and a checkbox to set the user to active or inactive. 

On this screen, another two buttons are available: Back to Category list and Save. Back to Category list will send you back to category list and Save button will register the new category on the system.

**4.4.2 Show:**

Show button will redirect you to a page where you will see all the user information's. Yet on this page, a drop down button is available on the top right corner, named Actions. That button has 3 options: Back, Edit and Delete. 

Back button will redirect you to the users list page.

Edit button let you edit all the information about the user.

Delete button will open a alert box asking if you are sure you want to delete. If click yes, the user will be deleted immediately, if click cancel, the alert box will be closed and you will see the Show screen again.

Another button available is New Device, who let you add a device for this user with a Device and his Serial Number (both fields are required).

Two tables are displayed after Show User table: Devices and Protocols.

Devices show all devices used by this user and the serial number of each device. Protocols show all protocols used by this user, the renew button, Answers and Logs of each protocol.

A Log will count when the user join and click in the image of the question.

**4.5 Protocols**

This tab will show all the protocols registered on the system. Will be displayed Name, Status, Price, Renew Price, Type and Image. Two other buttons are available: New protocol and Show.

**4.5.1 New Protocol**

Before the table where the protocols are registered, is available a button named New protocol where you can register a fresh new protocol, with Name, Description, Type of protocol, Category, Device, Price of protocol, Renew price,Status, Image and Video. 

On this screen, another two buttons are available: Back to Protocol list and Save. Back to Protocol list will send you back to protocol list and Save button will register the new protocol on the system.

### 5. System Rules

Dashboard: Draft protocols are not counted in the Total Protocols card.

Devices: If a device is deleted, **all** protocols who are using this device will be **deleted permanently** too.

Categories: If a category is deleted, **all** protocols who are using this category will be **deleted permanently** too.

Users: If a user is tagged with Commercial box when created, a new session will be available for him on Library. On this new session, he needs to fulfill some videos to be prepared to be a seller of the system.

If a user is not tagged with Active box when created or after edit, he will not be able to login on the system and the message "User are blocked, contact the admin." will be displayed.

Answers and Logs panels can be accessed **only** by admin and super admin.

### 6. Releases
### 7. Next Steps