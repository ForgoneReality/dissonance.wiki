```js
{
	entities:
	{
		users:
		{
		1:
			{
				id: 1,
				username: "helios",
				fourDigitID: 0000

			},
		2: 
			{
				id: 2,
				username: "Azure",
				fourDigitID: 3401

			}
		}
		servers:
		{
			1:
			{
				id: 1,
				name: "App Academy",
				ownerID: 1
			},
			2:
			{
				id: 1,
				name: "League of Legends",
				ownerID: 1
			}
		
		},

		conversations:
		{
			1:
				{
					id: 1,
					user1ID: 1,
					user2ID: 2
				}
		},

		channels:
		{
			1:
				{
					id: 1
					name: "general"
					description: "For anything related to App Academy"
					serverID: 1
					___
					channelType
				},
			2: 
				{
					id: 2
					name: "help-requests"
					description: "If you need help, ask here!"
					serverID: 1
				},
			3: {
					id: 3
					name: "general"
					description: "Legaue of Legends general content"
					serverID: 2
				}
		},
		messages:
		{
			1:
				{
					id: 1,
					content: "First!",
					authorID: 1,
					type: "server",
					locationID: 1,
					pinned: false
				},
			2: 
				{
					id: 2,
					content: "Welcome to App Academy! Have fun!",
					authorID: 1,
					type: "server",
					locationID: 1,
					pinned: false
				},
			3: 
				{
					id: 3,
					content: "Thank you!",
					authorID: 2,
					type: "server",
					locationID: 1,
					pinned: false
				},
			4: 
			{
				{
					id: 4,
					content: "Hey Azure, welcome! If you need anything, please let me know.",
					authorID: 1,
					type: "conversation",
					locationID: 1,
					pinned: false
				},
			}

		},

		Images/Reactions/Etc
	},

	ui: 
	{
		loading: false
	},
	session: {
		currentUserID: 1
	},
	errors:{
		login: ["Invalid username or password"],
		server: ["Invalid Server Name"],
		channel: ["Invalid channel name"]
	}
}

```