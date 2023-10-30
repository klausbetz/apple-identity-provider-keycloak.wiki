**Prerequisites**
- Postman
- Chrome (or any other browser than Safari, as it handles Sign-in-with-Apple differently)
- Ruby
- https://webhook.site

**Phase 1 - Authorization Code**
1. Open https://webhook.site in order to get your Webhook URL, which we will use as Redirect-URL
2. Add the Webhook URL to your Service in your Apple Developer Account
3. Prepare the authorization URL
   - `https://appleid.apple.com/auth/authorize?client_id=<Service ID>&redirect_uri=<redirect uri e.g. https://webhook.site/...>&response_mode=form_post&response_type=code id_token&scope=name email`
4. Open the URL in Chrome
5. A Login Form from Apple should appear

If you see the Apple Login Form ...
- ... the Service ID exists
- and the Redirect URL is configured correctly for the Service

**Phase 2 - Exchange the `authorization_code` for Apple `access_token` and `refresh_token`**
1. Prepare the `client_secret` for the next request
   - https://developer.okta.com/blog/2019/06/04/what-the-heck-is-sign-in-with-apple#how-sign-in-with-apple-works-hint-it-uses-oauth-and-oidc
   - `gem install jwt`
   - Create client_secret.rb
```ruby
require 'jwt'

key_file = 'key.txt'
team_id = ''
client_id = ''
key_id = ''

ecdsa_key = OpenSSL::PKey::EC.new IO.read key_file

headers = {
  'kid' => key_id
}

claims = {
	'iss' => team_id,
	'iat' => Time.now.to_i,
	'exp' => Time.now.to_i + 86400*180,
	'aud' => 'https://appleid.apple.com',
	'sub' => client_id,
}

token = JWT.encode claims, ecdsa_key, 'ES256', headers

puts token
```
   - Paste your P8 Key into `key.txt` in the same directory
   - Execute `ruby client_secret.rb` to retrive your `client_secret`
2. Send the Token-Request using Postman to `POST https://appleid.apple.com/auth/token`
   - `x-www-form-urlencoded` body
   - Set following attributes
      - client_secret
      - client_id: your Service ID
      - code: authorization_code from the previous phase in the webhook UI
      - grant_type: authorization_code
      - redirect_uri: your webhook URL
3. You should retrieve your token pair from Apple

If Phase 2 doesn't work, it is likely that your Team ID, Key ID or P8-Key are invalid.  
Verify the generated client_secret using [jwt.io](https://jwt.io) and verify whether your Key ID, Team ID and Service ID match.
