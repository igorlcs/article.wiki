# Stream Fitness Manual

## Summary
### 1. What is Stream Fitness?

Stream Fitness is a complete system to manage a gym or online classes focused on physical exercise activities. This system covers presence management, various forms of payment (either for membership or purchases at the store), competitions, financial management of the channel, store and competitions, management and support of coaches, among other options that can make the control more agile and efficient of your business.

### 2. Technologies

Ruby v2.5.1

Rails v6.0.3

Mysql2 v0.5.3

### 3. Running Stream Fitness

First, is necessary to clone the API project from the main branch: `git clone git@bitbucket.org:stream-fitness/stream-api.git`

After cloning, go to the project folder and run `bundle` and then `yarn` commands to install all gems of the project.

Run `rails db:create` to create the project database.

Run `rails db:migrate` to apply all Schema alterations.

To use this project properly is necessary to replace the credential files inside the project. Ask for an administrator for the updated credential files, then go to the project folder **Config** > **Credentials** and replace the files. With the system console, run the `EDITOR=nano rails credentials:edit --environment development` command to edit **YOUR** database information access (username and password).

When credentials were altered, run the `rails s` command to start the project.

This project work with another one made in React. To use the web functions, you will need to clone the Stream Web project: `git clone git@bitbucket.org:stream-fitness/stream-web.git`

After cloning, download and install Redis and ElasticSearch services then go to the project folder, run `npm install` and then `npm start`. When the `npm start` command is used after `rails s`, the console will ask you to use another port (like :3001) because :3000 is already in use by the API build, just press Y to use another one and the project will be available to test/work in the local link `localhost:3001`.

### 4. System Resources

**4.1 Dashboard**

This is one of the first screens of the system. Here you will see some general information about the profile logged. Below it, a bar will be shown with seven buttons: My Calendar, Invites, PRs, Benchmarks, Workouts, Account, and Edit Profile.

**4.1.1 My Calendar**

This bar will be available with three buttons: on the left will be the button with the day before, in the middle a button with today's date, and on the right a button with the next day.

Underneath this bar, will be shown a table with all classes available. If no classes were registered, a message "No classes for the selected day." will appear.

**4.1.2 Invites**

On this tab will be shown all invites made by the gym owner and/or coaches for workouts.

**4.1.2 PRs**

This tab will be used to save Personal Records of determined exercises chosen by the user on the list.

**4.1.3 Benchmarks**

This tab will let you save more than one kind of exercise (with one session) and make a graphic to observe performance.

**4.1.4 Workouts**

This tab will let you save one kind of exercise (with more than one session) 

**4.1.5 Account**

On this tab, will be available some clickable buttons show the account information.

Payment methods: will show all your credit cards.

Active memberships: will show all membership subscriptions and their status.

Children: will let you add your children to execute exercises.

Payments: Will show all payment history, including memberships, plan renews, values about partners, and competitions.

Favorites: Will show all channels thafavoritesr favorited.

Playlists: Show the playlists that were bought.

**4.1.6 Edit Profile**

On this tab, you can edit all your personal information and links.

**4.2 Classes**

On this tab, you will see the filter of the upcoming, recent, and registered streams available. Each one of these sessions has a button named "See All", which is to show all streams of the session.

**4.2.1 Filters**

The filter button allows you to select streams by: 

* Range Date (All, This Week, Next Week, and This Month)
* Languages (All, Arabic, Austrian, Bulgarian, Danish, Dutch, English, French, German, Greek, Hebrew, Hindi, Hungarian, Indonesian, Italian, Japanese, Latvian, Mandarin, Norwegian, Polish, Portuguese, Romanian, Russian, Slovak, Spanish, Swahili, Swedish and Ukrainian)
* Duration (All, 15 min, 20 min, 30 min, 45 min, 1 hour, 1 1/2 hours, and 2 hours)
* Type (All, CrossFit, Weight Lifting, Power Lifting, Olympic Lifting, HIIT, Personal Training, Yoga, Mobility, Kids Fitness, Adaptive Fitness, PiYo, Pilates, Barre, Martial Arts, Cardio, and Boxing)
* Age (All, 12 & Under, 13 - 17 Teens, 18 - 39 Adult, 40 - 60 Masters, and 60+ Legends)
* Intensity (All, Low, Moderate, Hight, and Varied)
* Equipment (All, Required, Optional, and Not Needed)
* Difficulty (All, Beginner, Moderate, Advanced, and All Levels)

**4.3 Channels**

On this tab, will be available first the featured channels. A button named "See all" will expand the tab, showing all the channels. Above the channels list box, you will see a search box, where you can find channels by name.

**4.4 Coaches**

On this tab, will be available first the featured coaches. A button named "See all" will expand the tab, showing all the coaches. Above the coaches list box, you will see a search box, where you can find coaches by name.

**4.5 Competitions**

This tab will show two boxes: Current and Recents. The tab current will show all competitions that are currently running. Recents box shows a list of all the competitions that are currently ended. Above the competitions list box, you will see a search box, where you can find competitions by name.

**4.6 More**

The "More" button will open a sidebar on the right side of the system with a whole range of options, but most of them are just for administrators.

**4.6.1 Manage Account**

This tab will open a modal named "My Channels" where you will choose what channel will be edited. Three things will be available on this modal: search box, Create Channel Button, and "Manage" button at the side of each channel of which you are the administrator or coach. Depending on what role you have, more or fewer menu tabs will be displayed, following this rule:

Admin: Manage Account, Create Competition, Partner, Edit Profile, Admin, and Sign out.

Coach: Manage Account, Create Channel, Create Competition, Edit Profile, and Sign Out.

Athlete: Edit Profile, and Sign Out.

**4.6.2 Create Channel** _(Only for Coach)_

This lateral menu will be shown only when a coach doesn't have access to more than one channel, otherwise, the side menu will display the "Manage Account" option and it will be shown as a button "+ Create Channel" inside the "My Channels" modal.

On this New Channel page, you will create a fresh new channel with the following information:

Channel Name, Description, Instagram, Contact Email, Country, State/Province, City, and Physical locations if the gym has a physical place - Name, Street, Street 2 (if more than 1 place), City, State/Province, Postal Code, and if it is Active (Yes or No radio button). Options videos from Youtube or Vimeo can be posted too, like a preview to show for either a coach or an athlete, that they are required to watch before being able to register for their first class.

Two background images for the channel can be uploaded, and the color buttons and font can be chosen too. Bellow it, can be set (until 6) pre-defined categories to indicate the subject of the channel. Languages can be chosen too right below. After this, boolean buttons will be set if the channel will be hidden from the public if it will accept payments or not, and if it will charge a fee in case there is a pause on membership. And the last option is a box to set a swag link, in case the gym wants to sell something will be shown the link.

**4.6.3 Create Competition**

Every competition will be linked to a channel, then the first thing on this tab will be to choose what channel this competition is. Then the name, description, start date, start time, end date, end time, and timezone. 

In Competition Settings, can be chosen: 

Location - online or in-person, or both;

Event type - competitor or team;

Heats - yes or no;

Visibility - public or private;

Release videos - after the event end or immediately;

Require Equipment Verification - yes or no;

How the leaderboard will be organized - High Score Wins or Low Score Wins;

Cost Person - the value for each person in the competition (?)

Donations - yes or no;

Multiple Divisions - yes or no;

Affiliate gym leaderboard - yes or no;

Can be chosen the color of the competition layout (buttons and font accent) and you can upload a background image, like the channel.

Can be chosen judges for the competition - **any** person can be chosen for this function.

Early Record Access will let the selected users record anything before the event starts.

**4.6.4 Partner**

This tab will add a partnership with a gym.

The first thing you will see on this page is a red button with a "+" symbol to add a new partner. When this button is pressed, a new modal will open to add the new partner with the following fields:

Select an Image;

Partner Name;

Company Address;

Company name;

Contact email;

Contact phone;

Shipping email;

Active; (This checkbox will define if the **whole partner** is active or not)

Stream Amount; (% or $ radio button) This value is how much % or $ will be sent to the Stream Fitness platform.

Gym Amount; (% or $ radio button) This value is how much % or $ will be sent to the channel/gym linked.

Details; (A text field to say something specific about the partnership)

Is important to say, that after creating a partnership, 2 buttons will be available on side of each one of them: a "V" and a pencil. By clicking on "V", all the alterations made on the bar under the partner list (Info, Store, Library, Programs, and Reports), will be done ONLY for this channel.

**Info:** This tab will show all info from the selected partner on the left side, and stripe info on the right.

**Store:** This tab is where can be added new categories, and discount codes will be added, and listed products to sell.

**Library:** This tab will show all the movements to create a program.

**Programs:** This tab has resources to be used.
 
 <u>Add Program:</u> Add a fresh new program, like a class.
 
 <u>Channel:</u> This button will show what channels are linked with the program.
 
 <u>Add Workout:</u> It will open a modal (like in the class channel) to create the whole workout for the program.
 
 <u>Pencil:</u> To edit the program.
 
 <u>Clone Week:</u> The same function of the class channel, will clone the week.

**Reports:** This tab will show all transactions made inside the partner area, and if the linked channel sells any partner item, that value will also be shown on this report.

**4.6.5 Edit Profile**

This tab is **EXACTLY** the same screen from the dashboard, but in another place to access.

**4.6.6 Admin**

This tab has some options inside: Text Service, Benchmarks, Personal Records, and Reports.

<u>Text Service:</u> Send Message box has a dropdown button named "From", which is pulled from Twilio and can't be edited on Stream Fitness. Can be chosen if the message will be sent by SMS, Email, or Push Notification. Underneath these radio buttons, exist a message field, where you can type the message and use some key shorts too. Yet on the Send Message box, an image can be uploaded.

<u>Stream Users:</u> That box shows  ALL the users of the system, separated by region: US users (specifically) and World Users.

<u>Message Lists:</u> This box is more "flexible" than others before. It's possible to create lists manually with the users you want and edit them anytime.

<u>Sent Messages:</u> This table will show the status of the messages sent. Column Text shows the message, Date shows the date and hour when the message was sent, status - Sent (green) or Queued (dark grey), the green people icon shows the number of people who received the message, the red people icon shows who did not receive the message, and the red button will export the list of the contacts of the message.

<u>Message Replies:</u> This table shows the whole replied message in the Body column, the Date and time, the Name of the user, the phone, and the Reply and Stop buttons.

<u>Benchmarks:</u> On this tab, an Administrator can create a benchmark for an individual user. 

<u>Personal Records:</u> On this tab, an Administrator can create a personal record for an individual user. 

<u>Reports:</u> this is a tab to show any report from a gym of the system. 

**4.6.7 Sign Out**

This tab will log you out of the system.

**4.7 Settings**

This tab can be accessed after clicking on the "Manage" button inside the left modal of the tab Manage account. Here you can edit all information on the channel.

**4.8 Plan**

On this tab, you can see and add the gym plan, payment methods, and keys. This tab shows too Gym Management, which is the total value of the plan + the keys and renewal date.

**4.9 Staff Access**

On this tab, the admin can invite and edit other people to be staff members between a Coach, Head Coach, Admin/Coach, and Admin.

**4.10 Membership**

Here is possible to create and edit the memberships of the channel. The first thing you can do is define the title, and description, if the plan will offer a special price for the first payment, if it will charge a tax amount, and the value of the membership and each tax. Underneath the membership creation, a menu for the upload of contracts will be available. 

On the right side, will be available some managing options.

Visible: Yes or No;

Renewable: Yes or No;

Allow cancel: Yes or No;

Limit 1 per user: Yes or No;

Type: Online or/and In Person;

Hybrid Access: checked or not;

Renewal increment: Day, Week, Month, Year;

Renews every Month: Choose the number;

Renew on 1st: Yes or No;

Expires in: No Expiration, Day, Week, Month, Year;

Limit use: Per Renewal Frequency, Per Week, Per Month. (_Each one of these options will open different fields to choose the number of specific frequencies)

Yet on this menu, is possible to add manually and see memberships. Will be available a button to add the memberships and a table showing all the memberships of the channel. On the membership table, will be shown the Title, a copy link button of the membership (for instant sharing), the period, price, the limit of uses (if that was defined), edit, active, viable, and the coupons.

**4.11 Schedule**

**4.11.1 Class Schedules**

On this tab, the first thing you will see is the recurring schedules, which can be deleted or extended the schedule. Will be shown other information like frequency, auto-renew, upcoming, and recorded. Another two buttons are available: Clone week and +Class. Underneath will be shown a table with the schedule.

**4.11.2 Templates**

This tab is where you can create and edit all templates for the channel. This template (when ready) will fill the form of creation.

**4.11.3 Programs**

This tab is where the Programs will be adding and/or buying the programs previously created in the partner area.


**4.11.4 History**

This tab will show the history of all workouts done at the gym.

**4.11.5 Movement Library**

This tab has 3 functions: Add, search and clone movements.

The first option will be to clone, on the button "Clone Stream Fitness Video Movements". A little modal will open up on the screen by clicking on this, asking if you want to clone the Stream Fitness movement library videos to your channel. If click yes, the whole library will be cloned, if click no, the modal will close and nothing will be changed.

Underneath the clone button, will be available a search bar to find a movement by the name. Under this, will be shown cards with pre-defined movements. You can add media to show how the movement should be executed. Yet on the card, you can change or delete the media of the movement.

**4.12 Members**

The area to manage the people who make part of the gym. 

You can put new members by clicking on "Add Members", with will open a modal where you can upload them or add them manually.

Another way to add members is by clicking on "Manual Pull". This will pull people from all the places tagged on the screen: Membership Actives, Membership Inactives, Followers, Imported, and Child.

Underneath the tags, a search bar is available to find a person by name. Under this, a table with all users found and their information.

**4.13 Playlist**

In this tab, you can add classes that can be sold for a better price, like a pack. By clicking on "+ Add New Playlist" a modal will open to choose the playlist name, if it will be active or not, and the package price.

A table will be shown underneath the add new playlist button, with the information cited above and how many users bought the playlist.

 _(Just a reminder: Channels makes 80% of all playlist purchases._
_Once a package is purchased by any athlete, classes can no longer be added to a list. Keep your list set to inactive until you have added all classes included in this paid package)_

**4.14 Reports**

This tab shows all financial reports of the channel.

**4.14.1 Membership Report**

Show a table with all the Active membership users and the plan.

**4.14.2 Revenue Report**

This is the most complete report. The first feature to be adjusted is the start and end date for the search. Underneath, will be shown the cards with the value of Membership, Store, Competitions, Playlist, and offline. Will be shown beside the cards, a big box with the following values already calculated by type: Income, Online and Offline, Channel Plan, Refunds, Credits Used, Taxes, Stripe Fees, Uncaptured Refunds, and Revenue.

Underneath values cards and total values, a Payments table will be shown what was sold, how it was paid, and the status, and values of charges, fees, and revenue.

After the Payments table, a bar graphic will be available, showing the income from the last 12 months with checkboxes to filter what values will be counted. These checkboxes are Membership, Store, Offline, Competitions, and Playlist.

And the last graphic is a bar graphic too, showing the revenue from the last 12 months.

**4.14.3 Failed Payments**

This tab will show all payments that failed. The table will show the following information about the payment: Type, Date, Method, Status, total, and the Sale Tax.

**4.14.4 Class Performance**

This tab shows first on the top 2 cards: "Best times for current channel users" and "Best times for all stream users". These cards are a comparison between the actual channel and all the other channels.

Underneath the two best time cards, there is available a table, with shows the detailed performance of all classes from the channel with the following info: ID, Name, Type, Coach, Date, In-Person, Online, check-ins, On Demand, Total, and Views.

The last table is a Summary by class name. This table will list separated by class name and with the following information: Name, Classes, In-Person, Online, Check-ins, On-Demand, Total, and Views.

**4.14.5 At-Risk Members**

This report shows members who attended classes in the past, but who stopped attending.

_**4.14.6 Coaches reports**_

_It will be removed._

**4.14.6 Store Orders**

This screen shows a table with all orders made in the store of gym. Can set a data range to filter that. At the side of the data range, a drop-down button will be available to filter the list by category (based on the channel categories).

This table will display the Username, Product, Option, Date, Delivery, Offline, Qty (quantity), Price, and Total.

**4.14.7 Waivers**

This screen shows the list of all those who need or who have already accepted the terms of the channel. Next to each name, the status (yes or no) is displayed and then a red button (Check) or a green button (Uncheck) based on the status it is in.

**4.14.8 Birthday Report**

This report lists the users registered on the channel with their birthdays. The table will show the Username, Phone, Email, and Birthday.

**4.14.9 Attendance Report**

This report shows a table with all attendance of each user of the channel. the table will display the name and number of check-ins.

**4.15 Communication**

This tab has services linked to sending messages to channel users.

**4.15.1 Messages tab**

This screen shows the message service in three blocks: Send Messages, Checkbox of the user's group, and Sent Messages.

'Send Message' will have 3 radio buttons to choose from: SMS, Email, or Push Notification. On the message field, you can put a text and/or use the Keyshorts by clicking on them. Also, an Upload Image button will be available. If the Email checkbox is checked, two new fields will be available: subject and Add Attachment. If Push notification is checked, Upload Image and Add Attachment will not be available.

Next to "send message", users' checkboxes are separated into Staff, Membership Inactive, Membership Active, Customer, Imported, Child, Custom, and Competitions.

Underneath Messages and Checkboxes will be displayed a table with the status of the messages sent. Will be shown Text, Date, Method, Status, a Green person icon, a red person icon, and 2 more buttons at the end: A red button with a white person icon that opens a modal with the user info (text, Name, Email, phone, and status) and the red button with white papers will copy the message sent.

**4.15.2 Anouncements tab**

In this tab is possible to create an announcement for all the people registered on the channel. A table with all the announcements will be displayed with Text, Start Date, End Date, Clone, and Edit buttons. After creation, the announcement cannot be deleted.

**4.15.3 Automated tab**

This tab is the place where you can set automated messages to be sent based on the "event" that you choose. In the automated template, the following field will be available (and they are mandatory/required) will be filled: Subject, Message (key shorts available for messages), Type (Recurring, Member Anniversary, First Membership, Registration Lapse, Total Chasses Range, Total classes Overal), Frequency (Week, Month and year and start date). Next to this template, a box with channel members will be available to check. A vídeo link can be used on this same modal.

Underneath this modal, a table will be displayed listing all the automated messages created with the following information: Text, Start Date, Type, Last, Method, Frequency, Remove and View buttons.

### 5. System Rules

A cooldown (1 minute) is applied for all kinds of purchases, except for channel plans.
### 6. Releases
### 7. Next Steps