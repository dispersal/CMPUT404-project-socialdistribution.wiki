To use Dispersal:

## Frontend

**Feeds**

`frontend/posts/feed/` displays all posts with that are visible to the currently authenticated user.

`frontend/posts/public/` displays all posts marked with a visibility of public.

Within the feeds, clicking comment will direct the user to a detailed view of that post, and allow the user to comment on that post. Hitting enter will submit that comment, and to view your newly created comment you must refresh the page.

Clicking an authors name of a post will direct you to that authors feed/profile.

If a post is external (not created by a local user), there will be an icon displaying that the post is foreign, and hovering over the icon will indicate where the post originated from.

`frontend/author/authorid/posts/` displays a feed with all posts created by that user, as well as that users profile. If you are viewing your own feed, you have the option to edit your profile, or pull in your github activity. NOTE to pull in your github activity, you must enter your github username in your profile.

**Post Creation**

`frontend/posts/create/` allows a user to create a post, with only title and content being required. The user can then set the visibility, content type, and upload images. 

To add a user to a private post, set the visibility type to private. An input box will appear, that allows the user to search for local users. Clicking add user will add the currently displayed user to see that post.
Submitting the form will create the post, and redirect the user to their feed.

**Friend Requests**

`frontend/friendrequest/` will display all friend requests you have received, with the option to accept or decline the friend request.

**Navbar**

Dispersal has a main navbar with the following buttons: Your feed (posts visible to you), public feed (all public posts), your author feed (your profile and your posts), your friend requests, and a button to log out.

## Admin Actions

To get to any of the admin settings go to the admin panel at `https://dispersal-app.herokuapp.com/admin` and log in as an admin account.

**Updating Site Options**
To edit the site preferences regarding serving other servers images and posts go to the Site Preferences portion of the admin panel and update the settings to reflect what you want to occur. 

**Adding nodes**
To add an external node, navigate to the Servers portion, which will bring up a form to add a server. Enter the server hostname in the url entry and add the url for the root api endpoint such as `http://example.com` with no trailing slashes. Add the username and password that of an account created on that external node.

**Approving Users**
To approve a newly registered user to use your app, as an admin navigate to `https://dispersal-app.herokuapp.com/approve`. From here there will be a list of unapproved users. To approve a user, simply click on their username, and that user will be automatically approved.

