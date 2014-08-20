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

##Permissions 
Permissions in this module are changed from the original NGM.Forum module.  The permissions are specific to the forums (rather than general to orchard), allowing a finer grain of control over who does what.

###User Permission
General users require "Create threads and posts" permission.  Add this permission to the authenticated user role to allow authenticated users to make threads and posts in the forums.

If a custom role is made for general forum users, make sure the role also has 'Access site front-end' permission, found under "Orchard.Framework Feature".

###Moderator/Administrative Permission
In the list of permissions there are 'own' and regular permissions.  "Own" type permissions allows user to make and manage their own forums.  Regular type permissions apply to all forums.  

To allow a user to have their own forum, create a new role using 'own' type permissions.  Add all 'own' type permissions plus 'Create threads and posts' and tweak from there as necessary.  A user with this permission can then create new forums via the dashboard.

###Permissions in General
What most permissions do is self apparent but special note should be made of the following:

Edit of posts: this permission is optional and should only be given if it is desired that users can edit their posts in a forum.  The forums will work perfectly well without editing abilities.

Moderate inappropriate posts: This permission can be given to any user and allows them to administer the list of posts and threads reported by other users. To administer the list the user must also be able to see the thread and posts in the forum so ensure they have permission to see the front-end as well.  This permission also requires "Access admin panel" permissions, found under "Orchard.Framework Feature".

The forum module allows for many forums home pages. For instance on one site there could be many forum home pages such as both an 'Automotive Repair' page and a 'Small Appliance Repair' page, each with their own set of forums.  If a user has 'Manage forums' permissions, it applies to all forums. The current permissions setup do not allow giving a user permission for only a specific forum.

##Moderating Posts
General forum users can report inappropriate posts and threads.  A special section in the dashboard shows a list of all posts and threads reported by the users. There reports contain a user submitted description of why the post is inappropriate.

Moderators (users with appropriate permissions), via the dashboard, can view the individual reports and decide if the post or thread is truly inappropriate.  Notes can be entered to track the status of the report as necessary.  Once a post is marked as inappropriate, the post is hidden from general view but remains viewable by moderators.  

All inappropriate reports go into one common list.  The reports are not filtered per forum.  Having one common list allows anyone with 'Moderate inappropriate post" permissions to contribute to moderating reports in any forum.   The ability to allow a specific user to moderate only specific forums is not a currently implemented feature.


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