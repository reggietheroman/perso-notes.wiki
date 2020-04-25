# OAuth 2.0 Notes

### Roles
1. Resource Owner - User
2. Client - Application
3. Resource Server - API
4. Authorization Server -API 

### OAuth 2.0 Dance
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
  
1.A - Application asks user for permission to access data from some other api (ex: Mobile game asking you to approve its connection to facebook to create an account)
1.B - If the user approves the application, the application receives an authorization grant (ex: when the user clicks the ok button, facebook returns an authorization grant 'token' to the mobile game)
2.A - Application 
2.B - 
3.A - 
3.B - 


### Further reading
1. https://www.digitalocean.com/community/tutorials/an-introduction-to-oauth-2
