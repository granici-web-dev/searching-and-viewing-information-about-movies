# searching-and-viewing-information-about-movies
Web application for searching and viewing information about movies.

Main interface:

Search bar:
Input field for searching movies by title
“Find” button
“Favorites” link (counter)

Sidebar filters:
Genre filter (checkboxes): drama, comedy, action, science fiction
Filter by year (from and to)
Filter by IMDb rating (from 0 to 10)
“Reset filters” button

Main area:
Grid of movie cards
Counter of movies found: “24 movies found”
“Show more” button (load next movies) \*\*

Each card contains:
Movie poster (image)
Movie title
Release year
Genres (tags)
IMDb rating (stars or number)
Short description (first 100 characters)
“More” button
“Add to favorites” button

When you click “More details,” the following is displayed:
Large poster
Full title
Director
Actors (main)
Full description
Film duration
Rating
“Trailer” button (opens YouTube in a new window)
“Back to list” button

“Favorites” page:
Separate page/tab
List of movies added to favorites
Option to remove from favorites
Saving to LocalStorage

Use OMDb API (The Open Movie Database):
Free key: can be obtained at omdbapi.com (1000 requests per day)
Movie search: http://www.omdbapi.com/?s=avatar&apikey=ваш_ключ
Movie details: http://www.omdbapi.com/?i=tt0499549&apikey=ваш_ключ

Interface states:
Loading: shows a spinner during search
No results: “No movies found, try changing your query”
Error: “An error occurred while loading data”
Empty favorites: “You haven't added any movies to your favorites yet”

Movie data example:
{
“Title”: “Inception”,
‘Year’: “2010”,
“Genre”: “Action, Adventure, Sci-Fi”,
‘Director’: “Christopher Nolan”,
“Actors”: “Leonardo DiCaprio, Joseph Gordon-Levitt, Ellen Page”,
‘Plot’: "A thief who steals corporate secrets. ..",
‘Poster’: “https://m.media-amazon.com/images/M/MV5BMjAxMzY3NjcxNF5BMl5BanBnXkFtZTcwNTI5OTM0Mw@@._V1_SX300.jpg”,
“imdbRating”: “8.8”,
“Runtime”: “148 min”
}

Additional features:
Sorting: by year, rating, title
Pagination: page-by-page display
Dark theme
Export favorites to JSON
Random movie (Lucky Me button)
Collapse

Friday, December 19th

