# API List
## USER
### Register
Register new user with mobile phone number, to complete the process you need to call Verify API
```file
API: https://api.cafeca.cc/api/v1/register
METHOD: POST
HEADER:
  Content-Type: application/json

BODY:
  {
    "mcc": "+886"
    "mobile": "0987654321"
  }

SUCCESS:
  {
    "success": true,
    "data": {
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab"
    }
  }

ERROR: Invalid mobile country code / mobile number
  {
    "success": false,
    "code": "00000001",
    "message": "Invalid mobile country code / mobile number"
  }

ERROR: Try too many times
  {
    "success": false,
    "code": "00000002"
  }
```

### Verify
Enter the verification number in SMS message and get the access token
```file
API: https://api.cafeca.cc/api/v1/user/:UID/verify/:code
METHOD: POST
HEADER: -
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {
      "token": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "tokenSecret": "a70fda6bf6605269"
    }
  }

ERROR:
```

### Login
Login with mobile phone number, to complete the process you need to call Verify API
```file
API: https://api.cafeca.cc/api/v1/login
METHOD: POST
```

### Logout
Destroy access token

### Check Token
Check if an API token is valid

### Renew Token
Renew Token with token and token secret

### Get Profile
Get user profile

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