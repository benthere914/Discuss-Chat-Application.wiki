# Redux State

## user state
### {
    username: username,
    profile pic: profile pic,
    userId: userId
}
## servers state
filtered list based on the logged in user
### {
    serverid: {
       name: name,
       img: img,
       ownerId: ownerId, 
       selected: boolean
    }
}
## channels state
### {
    channelId: {
       name: name, 
       selected: boolean
    }
}
## messages state
### {
    messageId: {
       message: message,
       user: {
          userId: userId,
          username: username,
          profilePic: profilePic
       }, 
       createdAt: createdAt, 
       selected: boolean
    }
}

## members state
### {
    userId: {
       username: username,
       profilePic: profilePic
    }
}

## search state
### {
    serverId: {
       servername: servername, 
       img: img,
    }
}