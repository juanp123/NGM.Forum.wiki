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
General forum users can report inappropriate posts and threads.  A link on each forum and thread can be clicked to report the post or thread as inappropriate.  The user must describe what is inappropriate to finish the process.  Note that only *one* report is allowed per thread/post at a given time in order to keep the number of entries manageable.

Moderators/Administrator have access to a section in the dashboard that shows the list of all reports made by general users.   From the list the mod/admin can view the given post or thread in the regular forum and then choose to mark it as inappropriate or reject the report.  Once the report is marked as 'resolved' it is removed from the list of pending reports.  Notes can be entered to track the status of the report as necessary until it is resolved.  

Once a post or thread is marked as inappropriate, it is hidden from general users but remains viewable by moderators.  

All reports go into one common list.  The reports are not filtered per forum.  Having one common list allows anyone with 'Moderate inappropriate post" (or that can manage forums) to contribute to moderating reports in *any* forum.   This ability to moderate all forum reports is both a feature and a limitation.  Because all moderators can work on the same list the forums should be faster/easier to moderate however it does not allow more fine grained control such as dedicated moderators for a particular forum.

When a moderator/administrator views the forums they mark forms as inappropriate directly, avoiding the extra step of needing to report a post before resolving it.  Mods/Admins create a report and resolve it at the same time.  The 'report inappropriate post' link that regular users see is changed to a 'mark inappropriate post' for moderators/administrators.

### Setup
* [Theming](https://github.com/Jetski5822/NGM.Forum/wiki/Theming)

### Advanced Concepts

* Thread and Post Types
* Creating a Forum with no standard parts

### Integrate external modules

* Using NGM.Favorite
* Using NGM.ContentViewCounter
* Using NGM.VoteUpDown
* Using NGM.Wave (This uses the advanced NGM.SignalR module)
* Using NGM.OperationalTransformation (Similar to [ShareJS](http://sharejs.org/) but for Orchard using Google's Diff-Patch-Match and NGM.SignalR)