# API List
## USER
### Register
Register new user with mobile phone number, to complete the process you need to call Verify API

### Verify
Enter the verification number in SMS message and get the access token

### Login
Login with mobile phone number, to complete the process you need to call Verify API

### Logout
Destroy access token

### Check Token
Check if an API token is valid

### Renew Token
Renew Token with token and token secret

### Update Profile
Update user profile

### Checkin
User checkin and earn reward

## ASSET
### Add Credit Card
Add a credit card to user account

### Remove Credit Card
Remove a credit card from user account

### List Card
List all cards own by current user

### Give Card
Give a card to another user, to complete the process another user need to call Receive Card or Return Card API

### Receive Card
Receive a card and write a receipt

### Return Card
Return a card if you do not want this