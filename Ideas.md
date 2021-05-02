These ideas are unsorted. Some of them are good ideas, some of them are hairbrained. Some don't make sense together combined into the same bot. That's OK, we'll figure it out along the way.

## The Movie List Data Source
### The Discord Channel
It's easy, it's right there, it's implemented. Downside is it's hard to collaboratively maintain, since Discord users can't edit each other's chat messages.
### Google Docs
Collaborative editing! Yay! Bot can't read it yet, but I don't see any reason why it couldn't. Easy, effective, free.
### Custom webpage
MovieCat could have its own custom webpage where people can edit the movie list. 
The list could be rank ordered (drag'n'drop re-ordering).
Movie list can be exported (and imported) as spreadsheet, so no worries about data getting lost.  
Fun things this could enable:
* Everyone can give a star rating to the movies/shows according to how much they like them
* Ratings can be private so no feelings get hurt (depends on what ppl want, can be public too)
* The bot could suggest a movie/show that everyone that's chatted in #movies in the last say (4 hours) has rated highly
* The bot could keep track of when a movie was last streamed, so it can suggest a movie that hasn't been streamed lately
* Movies can be tagged with any number of genres/categories

## Commands
### Existing commands
* `~movie` - random movie from the list of all movies  
* `~categories` - lists all categories and the number of movies in each

### New command ideas
* `~movie [categories]` - random movie chosen only from the desired [categories]
    * e.g. `~movie trashy or campy or sci-fi`  would pull a random movie from any category that had any of those words in them
    * e.g. `~movie trashy sci-fi` would pull a movie from a category that had both the words "sci-fi" and "trashy" in the category name
* `~categories [categories]` - lists all categories that match [categories]
* `~vote` - start an in-discord vote (via reaction emojis) for a randomly chosen movie
* `~vote [list of movies]` - start an in-discord vote from a supplied list of movies
* `~vote [categories]` - start an in-discord vote on ~3 movies chosen randomly from [categories]


