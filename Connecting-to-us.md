# To connect to use please contact us for login information and will will provide it for you.    
We use HTTP basic authentication so you will need to send a header in the form   
`Authorization: Basic ZGV2OjEyMzQ=` for a user with the username and password of dev:1234.    

## Authenticating your servers users 
When forwarding requests to us on behalf of a user on your server for example when getting posts from the `author/posts/` endpoint you must send a header  `X-Request-User-ID: <yourserver>/author/id` that will allow us to request to your server to get the author information for your user.  

