These ideas are unsorted. Some of them are good ideas, some of them are hairbrained. Some don't make sense together combined into the same bot. That's OK, we'll figure it out along the way.

## The Movie List Data Source
### The Discord Channel
It's easy, it's right there, it's implemented. Downside is it's hard to collaboratively maintain, since Discord users can't edit each other's chat messages.
### Google Docs
Collaborative editing! Yay! Bot can't read it yet, but I don't see any reason why it couldn't. Easy, effective, free.
### Custom webpage
MovieCat could have its own custom webpage where people can edit the movie list. 
The list could be rank ordered (drag'n'drop re-ordering).
Movie list can be exported (and imported) as csv/excel so no worries about data getting lost.
* Fun things this could enable:
    * Everyone can give a star rating to the movies/shows according to how much they like them
    * Ratings can be private so no feelings get hurt (depends on what ppl want, can be public too
    * The bot could suggest a movie/show that everyone that's chatted in #movies in the last say (4 hours) has rated highly
    * The bot could keep track of when a movie was last streamed, so it can suggest a movie that hasn't been streamed lately

## Commands
### Existing commands

Random movie from a subset of categories.  e.g. `~movie trashy or campy or sci-fi`  would pull a random movie from any category that had any of those words in them
- Instead of Google Docs, maintain a webpage where people can enter movies and categorize them. Ppl can 'star' the movies they like, then you can do `~