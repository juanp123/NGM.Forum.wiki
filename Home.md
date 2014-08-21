## Introduction

The Orchard Forums module introduces the ability to create a highly extensible set of Forums. 

##Basic Setup
Once you have installed the module you will notice a new item in your Dashboard Menu called "Forum", by clicking on this you will be presented with a Forum menu in the dashboard.

First create a new Forums Home Page.  This page acts as the landing page with a description of the forum(s) it contains and groups the related forums into category.

Once a forums home page is made, add some categories to it.  The categories group the individual forms that (are added next) by general topic.  Forums are then added to the categories.  

The basic structure is as follows

* Forums Home Page
     - Category1
          - Forum1
               - Thread1
                    - Post1
                    - Post2
          - Forum2
          - [...]
     - Category2
          - Forum3
          - Forum4
          - [...]

Once this is setup the forums are ready for use, minus setting user permissions.

The forum module allows for many forums home pages. For instance on one site there could be many forum home pages such as an 'Automotive Repair' home page as well as a 'Small Appliance Repair' page.  Each home page will have its dedicated set of categories and forums.  

There are some limitations regarding permissions and administration so verify they meet your requirements. At current it is not possible to assign particular users to *only* one set of forums contained in a home page.  Users with permission to post and make threads can do so on *all* forums on the site.  Likewise administration of inappropriate posts is done on all forums as a whole rather than having moderators dedicated to administrating only a particular set of forums. 

##Permissions 
Permissions in this module are changed from the original NGM.Forum module.  The permissions are specific to the forums (rather than general to orchard), allowing a finer grain of control over who does what.

##Editor Type
The threads and posts can be customized to use an html editor or a plain text editor.  To configure this option select the content item that is used for the posts and set the PostPart's Flavor settings to either 'html' or 'text'.  Note that a version of TinyMCE is included directly in the forums (not Orchard's) as the default html editor.  As of 1.7.x Orchard is many versions behind the latest versions of TinyMCE hence why it was included. If you wish to use a different html editor it should be simple enough to change with some simple coding. 

###User Permission
General users require "Create threads and posts" permission.  Add this permission to the authenticated user role to allow authenticated users to make threads and posts in the forums.

If a custom role is made for general forum users, make sure the role also has 'Access site front-end' permission, found under "Orchard.Framework Feature".

###Permission Type - own versus regular
In the list of permissions there are 'own' and regular permissions.  "Own" type permissions allows user to make and manage their own forums.  Regular type permissions apply to all forums.  For example a user with 'ManageForums' manage all forums on the site, whereas a user with 'ManageOwnForums' can only manage the Forums Home page (and content there-in) that they create.  

To allow a particular user to make their own forums home page (plus add categories and individual forums) create a new role using the 'own' type permissions.  Add all 'own' type permissions plus 'Create threads and posts' and tweak from there as necessary.  A user with this permission can then create new forums via the dashboard.

###Permissions in General
What the majority of the permissions do is self apparent but special note should be made of the following:

Edit of posts: this permission is optional and should only be given if it is desired that users can edit their existing posts in a forum.  The forums will work perfectly well without editing abilities.

Moderate inappropriate posts: This permission can be given to any user and allows them to administer the list of posts and threads reported by other users. To administer the list the user must also be able to see the thread and posts in the forum so ensure they have permission to see the front-end as well.  This permission also requires "Access admin panel" permissions, found under "Orchard.Framework Feature".

##Moderating Posts
General forum users can report inappropriate posts and threads.  A link exists on each thread and post to report is as inappropriate.  To submit a report the user clicks the link and enters a note describing why the post/thread is inappropriate.  Only *one* report is allowed per thread/post at a given time in order to keep the number of entries manageable.

Moderators/Administrator see the reports via the the forum menu in the dashboard.  From this list of reports the mods/admins see the description submitted by the user and can view the thread or post by following a link to view it in the forum.  After reviewing the post/thread the admin/mod can mark the thread as inappropriate or ignore the report.   The report is finalized by marking is 'resolved' which removes it from the list of pending report. Notes can be entered to track the status of the report as necessary until it is resolved.  Posts and threads marked as inappropriate are not shown to general users but remains viewable by moderators.  

All reports go into one common list.  The reports are not filtered per forum.  Having one common list allows anyone with 'Moderate inappropriate post" (or that can manage forums) to contribute to moderating reports in *any* forum.   Because all moderators work on the same list the forums should be faster and easier to moderate.  At present there is no way to have dedicated moderators for just one set of forums. 

When a moderator/administrator views the forums, they mark threads and posts as inappropriate directly.  General user see a 'Report inappropriate' whereas mods and admin see a 'mark inappropriate'.  This speeds up administration because mods/admins do not have to first report a thread/post.

##Subscriptions
Users can subscribe to threads.  Subscribed threads appear in a list allowing the user to see if the thread has new posts since it was last read.  Optionally the user can choose to have an email notification sent to them when a subscribed thread receives a new post.  This option can be toggled on and off per thread.  

The new post notification message is customizable via a template found in the dashboard under the forum menu.  The text of the notification can be changed and optional token injected into the text, such as site name, thread url, etc.  

If your orchard system has user profiles with the user's preferred culture, the notification will be sent in their preferred language. The notification message is translatable in a po file.  If the .po file contains a translation for the user's preferred culture, the subscription will be sent in that language otherwise the default site culture will be used.  See 'extension points' below for more information

##Extension Points
It is anticipated that many orchard systems will have user with preferred culture (language) and preferred time zone.   The forums themself do not add this functionality to the user but instead are made to be easily integrateable when the functionality exists. There are two implemented interfaces, one for user's preferred culture and another for the user's preferred time zone that are made specifically for this purpose. The implementation of these interfaces by default returns UTC as the time zone and the sites default culture. To integrate your own user's preferences, inject your own service for timezone/culture into the classes and return your user specific values instead of the defaults.  



### Setup
* [Theming](https://github.com/jon123/NGM.Forum/wiki/Theming)

### Advanced Concepts

* Thread and Post Types
* Creating a Forum with no standard parts

### Integrate external modules
*This modules are from the original NGM.Forum and in theory should work with this branch of the forum but have not been tested.
* Using NGM.Favorite
* Using NGM.ContentViewCounter
* Using NGM.VoteUpDown
* Using NGM.Wave (This uses the advanced NGM.SignalR module)
* Using NGM.OperationalTransformation (Similar to [ShareJS](http://sharejs.org/) but for Orchard using Google's Diff-Patch-Match and NGM.SignalR)