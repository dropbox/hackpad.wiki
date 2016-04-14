Welcome to the hackpad wiki!

## Login with Google account:
1. Create Project at  https://console.developers.google.com/
2. Create credentials at https://console.developers.google.com/apis/credentials

    * JavaScript Source http://yourhackpad.com
    * Redirection URI: http://yourhackpad.com/ep/account/openid

3. Add config in etherpad/etc/etherpad.local.properties 
    ```
    googleClientId = Your ClientId
    googleClientSecret = Your ClientSecret
    ```

4. Restart hackpad and login with your google account :smile: 