

    Skip to content
    Skip to breadcrumbs
    Skip to header menu
    Skip to action menu
    Skip to quick search

Quick Search

    Browse
    Rolly Noel

    Dashboard
    BOO
    …
    Internet Recipes

    Edit
    Share
    Add
    Tools

Internet Recipes
Skip to end of metadata

    Added by Bryan Kelly, last edited by Bryan Kelly on Aug 05, 2007  (view change)
    show comment

Go to start of metadata

Various recipes for the Net.
LikeBe the first to like this
Labels

    None
    Edit Labels

2 Child Pages
Page: Gecko and Glade mini-browser Page: Identify web server
1 Comment
Hide/Show Comments

    User icon: salubrium

    Oct 29, 2008
    Matthew Campbell

    In Ubuntu (Ibex), the examples are listed here:

    $ cd /usr/share/doc/boo/examples/asp.net

    You are able to type

    $ xsp2

    and then from your browser you can run any of the "inline" samples

    http://localhost:8080/InlineBooButtonClick.aspx http://localhost:8080/InlineBooExpression.aspx http://localhost:8080/InlineBooHelloAspNet.aspx

    If you want to run the code behind samples (the ones with the aspx AND aspx.boo page) then you need to compile it and place it in the bin directory

    A good start is:

    $ booc -t:library -o:ScriptRunner.dll ScriptRunner.aspx.boo
    $ mkdir bin
    $ cp ScriptRunner.dll bin/

    from your browser:

    http://localhost:8080/ScriptRunner.aspx

    You can then use this to play around with some boo as if it were the booshell (booish)

    Thanks to Cedric for helping me out in IRC on this.
        Permalink
        Like

User icon: Add a picture of yourself
Write a comment…

Powered by a free Atlassian Confluence Open Source Project License granted to Codehaus. Evaluate Confluence today.

    Powered by Atlassian Confluence 4.2.2, the Enterprise Wiki
     ·  Report a bug
     ·  Atlassian News

