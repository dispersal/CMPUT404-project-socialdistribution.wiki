When adding users to a private post, we have an an input text box with autocomplete to query for local users based on the users input. This autocomplete makes an AJAX call to our server on each keystroke, in order to populate the suggestions for the user based on the current term in the input box. The AJAX call makes a GET request to the server ("frontend/posts/searchauthor/?query="), and returns a JSON list of local users that satisfy the search term.
This can be accessed by navigating to "https://dispersal-app.herokuapp.com/frontend/posts/create/" with an authenticated user, and setting "Visibility" on the form to "Private", which will display the autocomplete text box.

We also implemented pulling a user's GitHub history to use AJAX. Navigating to your profile ("https://dispersal-app.herokuapp.com/frontend/author/youruserid/posts/)" while authenticated, and clicking the "Pull Github" button will make an AJAX call that creates a GET request to GitHub's event api ("https://api.github.com/users/yourprofile/events"), parsing the JSON response and creating posts accordingly.

We have multiple other usages of AJAX in our application, such as making a post and clicking the submit button ("https://dispersal-app.herokuapp.com/frontend/posts/create/"), or clicking the logout button on the navbar.


