# Client Side Scripts:
## To Collect Data on a Page:
If any action on a page could require the user to be verified you must include the following script to collect data.  I would suggest putting it on the signup page and on any page behind the login page.  
```HTML
<script>
var hijackingPreventionCK = "<Client API Key>";
var sessionCookie = /<Regular Expression for Session ID Cookie>/g;
var hijackingPreventionSID = sessionCookie.exec(document.cookie)[1];
</script>
<script src="http://54.202.247.3/static/js/send.js"></script>
<script src="http://54.202.247.3/dynamic/collect.js"></script>
```

## To Confirm User Identity:
Put this script on the page to add a new devices.  You will need a page to add new devices if you do not want users to get locked out because they are using a different computer.  
```HTML
<div id="<target id>"></div>
<script>
var hijackingPreventionCK = "<Client API Key>";
var sessionCookie = /<Regular Expression for Session ID Cookie>/g;
var hijackingPreventionSID = sessionCookie.exec(document.cookie)[1];
hijackingPreventionUserVerify(hijackingPreventionSID, <target div>);
</script>
<script src="http://54.202.247.3/static/js/validate.js"></script>
```


# Server Side:

## Testing the Trustworthiness of a User:
### Request:
54.202.247.3/api/get_trust **POST**

This request returns a number from 0 to 1 which describes how much the server trusts that the user is who they say they are. 

To use it submit a post request with a JSON formatted string containing the user’s id, the current session of the user, and your server API key. 
### JSON data:
```JSON
{"uid":<userID>, "sid":<sessionID>, "ak":<API key>}
```

### Ruby example:
```ruby
require 'net/http'

uri = URI('http://54.202.247.3/api/get_trust')
req = Net::HTTP::Post.new(uri, 'Content-Type' => 'application/json')
req.body = {uid: '<user ID>', sid: '<session ID>', ak:"<server API key>"}.to_json
res = Net::HTTP.start(uri.hostname, uri.port) do |http|
   http.request(req)
end

trust = 0
if res.code == '200'
    # success
    trust = res.body.to_f
elsif res.code == '401'
    # bad request
elsif res.code == '401'
    # bad API key
elsif res.code == '501'
    # server not set up
end
```

### Error Codes:
**200 OK:**
Successfully found trust level.  The trust level is in the body of the response as a string encoded float between 0 and 1.  
**401 Unauthorised:**
Your server API is invalid make sure you passed the server API key and not the client one.  
**400 Bad Request:**
You probably are missing an argument or misnamed one.  Make sure you have the arguments uid, sid, and ak.  
**501 Not Implemented:**
No tracking and analysis plugins are installed in the API server.  Note for API server admins:  This may mean that there are no modules in the modules folder or that none of them have been enabled with the config.py file.  

## Registering a User:
### Request:
54.202.247.3/api/reg_usr **POST**

Registers a new user.  And saves data that has been collected about them.  

To invoke, send a post request with a JSON formatted string containing the user’s id, the current session of the user, and of course your server API key. 
### JSON data:
```JSON
{"sid":<sessionID>, "uid":<userID>, "ak":<API Key>}
```
### Error Codes:
**200 OK:**
User was successfully registered.  
**401 Unauthorised:**
Your server API is invalid make sure you passed the server API key and not the client one.  
**400 Bad Request:**
You probably are missing an argument or misnamed one.  Make sure you have the arguments uid, sid, and ak.  
**404 Not Found:**
If “Invalid Session” is in the body the session ID is invalid.  

## Send User Device Confirmation Code:
### Request:
54.202.247.3/api/val_usr **POST**

This API call is used to start the process of adding a trusted device by sending the user a confirmation code.  It should be called prior to serving the user the add device page. 
### JSON data:
```JSON
{"sid":<sessionID>, "uid":<userID>, "ak":<API Key>, "email":<User Email>}
```

### Error Codes:
**200 OK:**
Email has been sent to the user.  
**401 Unauthorised:**
Your server API is invalid make sure you passed the server API key and not the client one.  
**400 Bad Request:**
You probably are missing an argument or misnamed one.  Make sure you have the arguments uid, sid, email, and ak.  
**404 Not Found:**
If “Invalid Session” is in the body the session ID is invalid.  