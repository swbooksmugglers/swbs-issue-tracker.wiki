# Sign In Workflow

## Rules:

Email must be valid email format.
Password must meet the following criteria:
- MIN = 8
- MAX = 64

## Client Side Validation

Client side validation occurs when Sign In button is clicked.

On client side validation failure
1. If email format is invalid, display error message
2. If password is < MIN display error
3. If user tries to enter > MAX display error
4. These should not trigger a backend call for sign in

## Server Side Validation

Server side validation must occur at the API level. This will prevent an invalid email or password being used when calling the signin API. If invalid valid parameters are used, return an error.

## Success Workflow

1. Valid email format must be entered into the Email input
2. Valid password between MIN and MAX characters must be entered
3. Sign In button clicked
4. Sign In credentials (Email & Password) are validated against the values in the database
5. Validated credentials will generate a JWT that is valid for JWT_EXPIRY_MINUTES (environment variable) duration.
6. The app will redirect to the Home Page on success
