- [x] Review security - removed the general orchard permissions and added forums specific permissions for finer control over who does what.
- [ ] Review use of editor views on the front end
            - As of 1.8 there is no way to make alts and re-style the parts
             https://orchard.codeplex.com/discussions/434112
             https://orchard.codeplex.com/workitem/19479
- [ ] Filter the inappropriate posts based on user permission (i.e. view all or only own )
- [ ] More testing
- [ ] Performance and caching
- [ ] Refactor inappropriate posts to be keyed by user name rather than id (?)
       - will leave as is, although not as efficient, it removes the dependency on user name

NICE TO HAVE:

- [ ] Permissions to control which forums a user can post to.  As-is a user can have permission to post to all forums or none.