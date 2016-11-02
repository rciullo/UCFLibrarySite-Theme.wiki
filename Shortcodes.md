# Shortcodes

Below are all of the shortcodes that have been created for the UCF Libraries Wordpress theme and how to use them.

## Searches


**[OneSearch]** - Adds the QuickSearch bar to a page.

Example: `[OneSearch]`
  

**[onesearch-articles]** - Adds an ebscohost search bar that only searches articles.

Example: `[onesearch-articles]`
  

**[search-catalog]** - Adds a search bar to search the catalog.

Example: `[search-catalog]`


**[search-videos]** - Adds a search bar to search the catalog for only videos.

Example: `[search-videos]`


**[search-website]** - Calls the Wordpress website search form template.

Example: `[search-website]`


## Tabs

**Homepage Tabs** - Creates a jquery tab box for the homepage.

Example:

  [homepage-tab-container name="One, Two, Three, Four"]

    [homepage-tab-pane name=""]

     Content

    [/homepage-tab-pane]

    [homepage-tab-pane name="One"]

     Content

    [/homepage-tab-pane]

    [homepage-tab-pane name="Two"]

     Content

    [/homepage-tab-pane]

    [homepage-tab-pane name="Three"]

     Content

    [/homepage-tab-pane]

    [homepage-tab-pane name="Four"]

     Content

    [/homepage-tab-pane]

  [/homepage-tab-container]

**Bootstrap Tabs** - Creates bootstrap tabs within this shortcode. (note numbers and icons options are optional)

'[tab-container names="name1, name2, name3" numbers="(0), (1), (2)" icons="search, book, question-sign"]

[tab-pane name="name1"]

Tab content here

[/tab-pane]

[tab-pane name="name2"]

 Tab content here

[/tab-pane]

[tab-pane name="name3"]

 Tab content here

[/tab-pane]

[/tab-container]'

