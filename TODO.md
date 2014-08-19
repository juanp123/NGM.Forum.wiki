- [x] Review security - removed the general orchard permissions and added forums specific permissions for finer control over who does what.
- [x] Review use of editor views on the front end  
       - As of 1.8 there is no easy way to make alts and re-style the parts like on the front-end
       - https://orchard.codeplex.com/discussions/434112
       - https://orchard.codeplex.com/workitem/19479
       - restyled using a named alt in placement info within a rule matching the content type
- [x] Refactor inappropriate posts to be keyed by user name rather than id (?)
       - will leave as is, although not as efficient, it removes the dependency on user name
- [x] Performance and caching
       - seems adequate as-is but haven't tested with lots of data.  Most page loads are 200ms to 500ms
         running on SQLCE and a low memory/slow localhost.
- [x] More testing -- bug free (?)
- [ ] Import/Export not up to date


NICE TO HAVE:
- [ ] Filter the inappropriate posts based on user permission (i.e. view all or only 'own' if forum owner )
      - currently anyone with moderator/admin permissions can review inappropriate posts for all forums
- [ ] Permissions to control which forums a user can post to.  As-is a user can have permission to post to all forums or none.
