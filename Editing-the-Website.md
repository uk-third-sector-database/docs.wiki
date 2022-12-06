# Editing the Website

Editing the project's [website](https://uk-third-sector-database.github.io/) is slightly more tricky than editing the [landing blurb](https://github.com/uk-third-sector-database/docs/wiki/Editing-the-Account's-profile-page). Different headers and functionalities require _slightly_ different steps, so lets break them down step-by-step.

## Account

* To edit the website, you will need to have a personal account which is a member of this organisational account. Contact [crahal](https://github.com/crahal) or [DiarmuidM](https://github.com/orgs/uk-third-sector-database/people/DiarmuidM) to be added to this account accordingly.

* All of the changes need to be made in the [uk-third-sector-database.github.io](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io) repository _within this account_.


## Editing the site's metadata

### To edit the site's profile picture/logo

1. To edit the 'profile picture'/logo of the site, you need to add a new image into the [images](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/tree/master/images) subdirectory.
2. In the [config.yml](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_config.yml) file, change the filename which pertains to line ~84: "avatar" (e.g. replace "charity-data-logo.png" with the filename of the file which you uploaded in step 1.

### To edit other metadata

3. Simply edit other fields of the [config.yml](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_config.yml) as appropriate. Noteable things which we might want to edit include the 'name', 'bio', 'twitter', etc.

### Editing 'static' _pages:

Editing pages which are relatively static -- i.e. ones that dont get updated with regular blog posts -- is fairly simple and consistent across three of the main tabs at the top of the header. That is, for the 'about' landing page, the 'Meet the Team' page, and the 'Data' page.

4. Navigate to the [_pages]([uk-third-sector-database.github.io](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/_pages/) subdirectory in the [uk-third-sector-database.github.io](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io) repository.
5. Then, find the [about.md](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_pages/about.md), [meet-the-team.md](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_pages/meet-the-team.md) and [data.md](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_pages/data.md) files respectively.
6. To edit these individual pages, simply click into the files and then click the pencil icon.
7. Make any changes as you think appropriate, and then 'committ' your changes at the bottom of the page, leaving a comment on the committ as appropriate.

### Editing the 'dynamic' pages

Three of the headers at the top of the page relate to things which can be dynamically updated, one by one. These are [publications](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/tree/master/_publications), [talks](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/tree/master/_talks) and [posts](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/tree/master/_posts). Editing these pages to add new talks, publications, and posts is slightly more complicated:

8. Copy and paste data from an existing, talk, publication or post into a new text file.
9. Make edits to this new file as appropriate to reflect the new entry which you are seeking to add to the website.
10. Add this to the subdirectory at the appropriate place, calling the new file something akin to "2022-12-05-paper-title-number-1.md" or "2022-12-05-blog-post-1.md"
11. It is essential that you i.) do not delete the existing files this repository, and that you rename your the new file with a '.md' extension.
12. The website will now index these new additions to each of these three types of pages dynamically, and display them at the appropriate part of the website.

### Editing the header

Editing the header of the website (e.g. the 'Blog Posts', 'Talks', 'Data', 'Publications' and 'Meet the Team' at the top) is slightly more difficult.

13. To do this, you need to edit the [navigation.yml](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_data/navigation.yml) file in the [_data](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_data) subdirectory.
14. Add or remove title and url combinations as appropriate.
15. Note that `uk-third-sector-database.github.io/_data` is _not_ the place to edit the information about the database constructed by the project. This is a repository which hosts meta-data\configuration data _about the site_. To change information on the 'Data' page _of the site_, be sure to navigate to `_pages/data` as discussed above.
16. Be sure to set up the corresponding pages (either static or dynamic as described above) when editing `navigation.yml`, or this will otherwise lead to the site's [404.md](https://github.com/uk-third-sector-database/uk-third-sector-database.github.io/blob/master/_pages/404.md) error page.

