# Frontend Routes
- `/home` -> HomePage
- `/login` -> LoginForm
- `/sign-up` -> SignUpForm
- `/servers/<server_id>` -> ServerPage
- `/servers/:serverId/channels/:channelId` -> Channels Within Servers
- `/` - Direct Messages

# Backend Routes 
- `/api/users/${userId}/servers` -> Load Servers
- `/api/servers/create` -> Creates Server
- `/api/servers/create-dm` -> Creates DM Server
- `/api/servers/${serverId}/edit` -> Edit Server
- `/api/servers/${serverId}/invite` -> Add user to Server
- `/api/servers/${serverId}/delete` -> Deletes Server
- `/api/channels/${channelId}` -> Load channels
- `/api/channels/create` -> Create Channel
- `/api/channels/${channelId}/edit` - Edit Channel
- `/api/channels/${channelId}/delete` - Delete Channel
- `/api/messages/create` - Create Message 
