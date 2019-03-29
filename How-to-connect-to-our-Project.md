To connect to our server we use http basic auth.

We send our local user url in the http header`X-Request-User-ID` which can be retrieved in the django view using `request.META.get('HTTP_X_REQUEST_USER_ID')`