# API List
## USER
### Register
Register new user with mobile phone number, to complete the process you need to call Verify API
You can try to login and send SMS 1 time in 5 minutes, 3 times in a day.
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
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "next": 1564828222214
    }
  }

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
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
    "code": "00000002",
    "message": "Try too many times, please retry after 472 seconds"
  }
```

### Login
Login with mobile phone number, to complete the process you need to call Verify API.  
You can try to login and send SMS 1 time in 5 minutes, 3 times in a day.
```file
API: https://api.cafeca.cc/api/v1/login
METHOD: POST
HEADER: 
  Content-Type: application/json

BODY:
  {
    "mcc": "+886",
    "mobile": "0987654321"
  }

SUCCESS:
  {
    "success": true,
    "data": {
      "UID": "bd5e5eb049f3907175f54f5a571ba6b9fdea36ab",
      "next": 1564828222214
    }
  }

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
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
    "code": "00000002",
    "message": "Try too many times, please retry after 472 seconds"
  }
```

### Verify
Enter the verification number in SMS message and get the access token
```file
API: https://api.cafeca.cc/api/v1/token/:UID/:code
METHOD: GET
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

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid code
  {
    "success": false,
    "code": "00000003",
    "message": "Invalid code"
  }
```

### Logout
Destroy access token
```file
API: https://api.cafeca.cc/api/v1/logout
METHOD: GET
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS:
  {
    "success": true,
    "data": {}
  }

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Check Token
Check if an API token is valid
```file
API: https://api.cafeca.cc/api/v1/token/verify
METHOD: POST
HEADER:
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
BODY: -
SUCCESS: 
  {
    "success": true,
    "data": {}
  }

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token
  {
    "success": false,
    "code": "00000004",
    "message": "Invalid token"
  }

ERROR: Token expire
  {
    "success": false,
    "code": "00000005",
    "message": "Token expire"
  }
```

### Renew Token
Renew Token with token and token secret
```file
API: https://api.cafeca.cc/api/v1/token/renew
METHOD: POST
HEADER: 
  Token: bd5e5eb049f3907175f54f5a571ba6b9fdea36ab
  Content-Type: application/json
BODY:
  {
    "tokenSecret": "a70fda6bf6605269"
  }

SUCCESS:
  {
    "success": true,
    "data": {
      "token": "e2e8c9dd31582f3d2b84c2ee12f467ddaaa0eba4",
      "tokenSecret": "2781478c7c8dc0c5"
    }
  }

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }

ERROR: Invalid token / tokenSecret
  {
    "success": false,
    "code": "00000006",
    "message": "Invalid token / tokenSecret"
  }
```

### Get Profile
Get user profile
```file
API: https://api.cafeca.cc/api/v1/user/profile
METHOD: GET

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Update Profile
Update user profile
```file
API: https://api.cafeca.cc/api/v1/user/profile
METHOD: PUT

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Checkin
User checkin and earn reward
```file
API: https://api.cafeca.cc/api/v1/user/checkin
METHOD: POST

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

## ASSET
### Add Credit Card
Add a credit card to user account
```file
API: https://api.cafeca.cc/api/v1/user/credit
METHOD: POST


ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Remove Credit Card
Remove a credit card from user account
```file
API: https://api.cafeca.cc/api/v1/user/credit/:CCID
METHOD: DELETE

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### List Card
List all cards own by current user
```file
API: https://api.cafeca.cc/api/v1/user/card
METHOD: GET

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }

### List Unused Card

### List Used Card

### Card Detail

### Card Location
```

### Give Card
Give a card to another user, to complete the process another user need to call Receive Card or Return Card API
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/give
METHOD: POST

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Take Card
Take a card and write a receipt
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/take
METHOD: POST

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

### Return Card
Return a card if you do not want this
```file
API: https://api.cafeca.cc/api/v1/user/card/:CAID/return
METHOD: POST

ERROR: Unknown exception
  {
    "success: false,
    "code": "00000000",
    "message": "Unknown exception"
  }
```

## OPERATING
###