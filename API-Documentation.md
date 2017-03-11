# Server Side

## Testing the Trustworthiness of a User:
### Request:
54.202.247.3/api/get_trust **POST**

Run on login
This request returns a number from 0 to 1 which describes how much the server trusts that the user is who they say they are. 
Submit a post request with a JSON formatted string containing the user’s id, the current session of the user, and your server API key. 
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
    # bad API key
elsif res.code == '404'
    if res.body == 'Invalid User'
        # user does not exist
    elsif res.body == 'Invalid Session'
        # session does not exist
end
```

### Error Codes:
**200 OK:**
Successfully found trust level.  The trust level is in the body of the response as a string encoded float between 0 and 1.  
**401 Unauthorised:**
Your server API is invalid make sure you passed the server API key and not the client one.  
**400 Bad Request:**
You probably are missing an argument or misnamed one.  Make sure you have the arguments uid, sid, and ak.  
**404 Not Found:**
If “Invalid User” is in the request body the user ID is invalid.  If “Invalid Session” is in the body the session ID is invalid.  
**501 Not Implemented:**
No tracking and analysis plugins are installed in the API server.  Note for API server admins:  This may mean that there are no modules in the modules folder or that none of them have been enabled with the config.py file.  

## Registering a User:
### Request:
54.202.247.3/api/reg_usr **POST**

Registers a new user.  And saves data that has been collected about them.  
Using a post request submit a JSON formatted string containing the user’s id, the current session of the user, and of course your server API key. 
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
If “Invalid User” is in the request body the user ID is invalid.  If “Invalid Session” is in the body the session ID is invalid.  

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
If “Invalid User” is in the request body the user ID is invalid.  If “Invalid Session” is in the body the session ID is invalid.  


# Client Side Scripts:
## To Collect Data on a Page:
Put on signup page and behind login page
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
Put on the add a device page.  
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