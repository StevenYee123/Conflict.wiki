## Frontend Routes 
Component Organization: 
* `Root`
    * `App`
    * `NavBar`
    * (Main Component Goes Here)
* The following components in `App` will be defined underneath `NavBar` 
    * `/`
       * `Splash`
    * `/login`
       * `loginForm`
    * `/signup`
       * `signupForm`
    * `/servers`
       * `ServersIndex`
    * `/servers/:id`
       * `ServersShow`
    * `/servers/:id/channels`
       * `ChannelsIndex`
          * `/channels/:id`
             * `ChannelsShow`
          * `channels/:id/messages`
             * `messagesIndex`
    * `/dm_message`
       * `DmMessageIndex`
    * `/users`
       * `UsersIndex`