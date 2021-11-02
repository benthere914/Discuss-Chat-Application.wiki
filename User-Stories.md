# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the `/signup` page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
          * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear demo user button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to the home page
         * So that I can easily log out to keep my information secure.
### Editing User
* As a logged in user, I want to be able to edit my account info (password, email, profile picture)
   * While on any page of the site:
      * I can click a button to show a modal that allows me to edit my account info
         * So I can update my profile as desired

## Servers
### Viewing Servers
* As a logged in user, I want to be able to view servers that I can join
   * When I'm on the `/guild-discovery` page:
      * I can view and search for existing servers to join
          * So I can easily join servers
* As a logged in user that has joined at least one server, I want to be able to view the servers that I've joined 
   * When I'm on the `/channels` page:
      * I can view the servers I have joined
          * So I can quickly view servers and their associated channels

### Creating Servers
* As a logged in user, I want to be able to create a server
   * When I'm on any page (because the server side bar will always be visible):
      * I can create a server 
          * So I can create a server for people to join

### Editing Servers 
* As a logged in user, I want to be able to edit a server that I own
   * When I'm on the `/channels/:serverId` page:
      * I can edit the server name
          * So I can change the name of the server

### Deleting Servers
* As a logged in user, I want to be able to delete a server that I own
   * When I'm on the `/channels/:serverId` page:
      * I can delete the server
          * So I can delete the server

## Channels
### Viewing Channels
* As a logged in user, I want to be able to view channels associated with a server
   * When I'm on the `/channels/:serverId/:channelId` page:
      * I can view the channels in the server
          * So I can quickly view channels and navigate between them

### Creating Channels
* As a logged in user, I want to be able to create a channel for a server that I own
   * When I'm on the `/channels/:serverId` page:
      * I can create a channel 
          * So I can create a channel for the server

### Editing Channels 
* As a logged in user, I want to be able to edit a server that I own
   * When I'm on the `/channels/:serverId` page:
      * I can edit the channel name
          * So I can change the name of the channel

### Deleting Channels
* As a logged in user, I want to be able to edit a server that I own
   * When I'm on the `/channels/:serverId` page:
      * I can delete the channel
          * So I can delete the channel

## Messages
### Viewing Messages
* As a logged in user, I want to be able to view messages in a channel
   * When I'm on the `/channels/:serverId/:channelId` page:
      * I can view the messages in the channel 
          * So I can view the messages

### Creating Messages
* As a logged in user, I want to be able to create a message in a channel
   * When I'm on the `/channels/:serverId/:channelId` page:
      * I can create a message 
          * So I can create a message in the channel

### Editing Messages 
* As a logged in user, I want to be able to edit a message that I wrote
   * When I'm on the `/channels/:serverId/:channelId` page:
      * I can edit any message that I wrote
          * So I can edit my messages

### Deleting Messages
* As a logged in user, I want to be able to delete a message that I wrote
   * When I'm on the `/channels/:serverId/:channelId` page:
      * I can delete any message that I wrote
          * So I can delete the message