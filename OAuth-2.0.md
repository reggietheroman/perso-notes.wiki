# OAuth 2.0 Notes

### Roles
1. Resource Owner - User
2. Client - Application
3. Resource Server - API
4. Authorization Server -API 
  
---
### OAuth 2.0 Dance
*These steps will be a bit different for other grant types but the general idea should be the same*  
**Step 1**  
```
|             | ===[(A) Authorization Request]===> |      | 
| Application |                                    | User |
|             | <===[(B) Authorization Grant]====  |      |
```
  
**Step 2**  
```
|             | ===[(A) Authorization Grant]===> |                      | 
| Application |                                  | Authorization Server |  
|             | <======[(B) Access Token]======= |                      |  
```
  
**Step 3**   
```
|             | =======[(A) Access Token]=======> |                 |  
| Application |                                   | Resource Server |  
|             | <====[(B) Protected Resource]==== |                 |  
```
  
**1.A**  
Application asks user for permission to access data from some other api (ex: Mobile game asking you to approve its connection to facebook to create an account)  
  
**1.B**  
If the user approves the application, the application receives an authorization grant (ex: when the user clicks the ok button, facebook returns an authorization grant to the mobile game)  
  
**2.A**  
Application uses the grant token (ie authorization grant) to request an access token from the authorization server (ex: application uses the grant token to ask the facebook api for an access token)  
  
**2.B**  
Authorization server returns an access token if the authorization grant is valid (ex: facebook api returns an access token if the grant token is valid)  
  
**3.A**  
Application uses the access token for every request to the resource server (ex: Every time the mobile game needs information about the user, it makes a request to facebook with the access token)  
  
**3.B**  
Resource server returns the requested information (ex: The facebook api returns the requested data)  

---
### Further reading
1. https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2
