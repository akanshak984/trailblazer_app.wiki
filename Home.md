### Notes

**Encode a payload**

`payload = {name: "Akansha"}`

`token = JWT.encode(payload, SECRET_KEY_BASE)`

**Decode a token** (key base to decode should be same as the one used to encode)

`JsonWebToken.decode(token, SECRET_KEY_BASE)`

`{name: "Akansha"}` (i.e payload)

**Routes of current application:**

`sign_up_users POST   /users/sign_up(.:format)       users#sign_up`

`sign_in_users POST   /users/sign_in(.:format)       users#sign_in`

**To generate `SECRET_KEY_BASE`** (Write below code in terminal)

`require 'securerandom'`

`SecureRandom.hex(64)`

**Enter the generated `SECRET_KEY_BASE` in `.env` file to use in application**

`token = JWT.encode(payload, ENV['SECRET_KEY_BASE'])`

`JWT.decode(token, ENV['SECRET_KEY_BASE'])[0]`

**If used bycrypt for password**, don't need to match the password.

In the current application,

To Sign in,
```
result = User::Operation::SignIn.call({params: {email: "abc@gmail.com", password: "abc"}})
```
`user.authenticate(password)` returns false if password incorrect

To sign up,
```
result = User::Operation::SignUp.call({params: {user: {email: "abcdefg@gmail.com", `
mobile_number: "1234567", password: "abc", name: "abc"}}})
```
`result[:"contract.default"].errors.full_messages` returns array
