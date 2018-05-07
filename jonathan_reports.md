Jonathan Weinstein  

Week 4:
===

May 6:
* Cleaned up StoryController.index/2
* Added js to show remaining characters for append-input textarea in story's index.html.eex
* Added controller, view, routing, and index page to support viewing a story by id. Namespace for all that is "single". Also added a form to home's index.html.    

May 4th:
* Rewrote most of story's index.html.eex.
* Added another button, one for passing on, and one for continuing.
* Changed http request to POST from GET. (or should it be PUT? idk...) (also see CSRF comment?)
* Submitting continue now updates title too, instead of just body.
* When redirects after submission, send "submission receieved message" flag and display that at top of main index.
* Wrote elixir function make_proper_title() that capitalizes the first letter of most words and lowercases the rest.
  Exception to that rule are articles and words like "and", "or", "to", unless one of those is first word.
  Also condenses consecutive spaces to a single space.

* Opened issue #18 about handling of finishing stories.

Total hours this week: 8  
Total hours on project: 16

Week 3, ending Sunday April 29:
===

Added some routing and examples of passing data between client/server. Discussed next steps and created tasks for project in group meetings. Got some controller, view and eex rendering going for story. Added psql notes `demopop.sql`. Tested project before demo tomorrow, caught and added work around for compilation error from (untested?) pulled changes.

Total hours this week: 3  
Total hours on project: 8

Week 2
===

### April 21:
Added button to landing page to view a finished story by id and added corresponding Phoenix router and stub handler.
Split response code up.
Tried to get messages going back and forth, but isn't straightforward since there are no types. Need to post some questions tomorrow.  

### April 20:
2+ hours getting it to build on Linux Mint, adding instructions to README.md, and reading up on Phoenix framework docs.  

### April 19:  
Spent 3 hours trying to get elixir 1.4, erlang with crypto and phoenix running. Before I failed to install esl-erlang,  
but doing `sudo apt install elixir` without it would install elixir with components of some erlang. Problem is it is elixir 1.1.0dev. I then installed v1.4 from the git release, but ran into errors trying to get phoenix going because I'm missing erlang crypto components.  

Just going to develop on Windows like the others then. Won't revisit this unless need this to build on some kind of Linux distro (Horstmann's machine?).

Total hours this week: 5
Total hours on project: 5

Week 1
===

### Saturday and Sunday April 14 and 15:  

Installed elixir and wrote a test program Extra/Notes.ex to get the hang of some things.  
Discussed project with team.  
Forked repo form Tyler.  

Total hours this week: 2  
Total hours on project: 2  