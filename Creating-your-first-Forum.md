##Basic Setup
Once you have installed the module you will notice a new item in your Dashboard Menu called "Forum", by clicking on this you will be presented with a Forum menu in the dashboard.

First create a new Forums Home Page.  This page acts as the landing page with a description of the forum(s) it contains and groups the related forums into category.

Once a forums home page is made, add some categories to it.  The categories group the individual forms that (are added next) by general topic.  Forums are then added to the categories.  

The basic structure is as follows

* Forums Home Page
-* Category1
--* Forum1
---* Thread1
----* Post1
----* Post2
--* Forum2
---* [...]
-* Category2
--* Forum3
--* Forum4
       [...]

Once this is setup the forums are ready for use, minus setting user permissions.

##Permissions 
Permissions in this module are changed from the original NGM.Forum module.  The permissions are specific to the forums (rather than general to orchard), allowing a finer grain of control over who does what.

###User Permission
General users require "Create threads and posts" permission.  Add this permission to the authenticated user role to allow authenticated users to make threads and posts in the forums.

If a custom role is made for general forum users, make sure the role also has 'Access site front-end' permission, found under "Orchard.Framework Feature".

###Moderator/Administrative Permission
In the list of permissions there are 'own' and regular permissions.  "Own" type permissions allows user to make and manage (do the permission's action) in their own forums versus the regular type of permissions that allows a user to make and manage all forums.

What most permissions do is self apparent but special note should be made of the following:

Edit of posts: this permission is optional and should only be given if it is desired that users can edit their posts in a forum.  The forums will work perfectly well without editing abilities.

Moderate inappropriate posts: also requires "Access admin panel" permissions, found under "Orchard.Framework Feature".









Filling in the relevant details will create a forum. From here you can navigate to that forum and start creating threads.