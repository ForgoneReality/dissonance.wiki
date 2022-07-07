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
				fourdigitid: 0000

			},
		2: 
			{
				id: 2,
				username: "Azure",
				fourdigitid: 3401

			}
		}
		servers:
		{
			1:
			{
				id: 1,
				name: "App Academy",
				owner_id: 1
			},
			2:
			{
				id: 1,
				name: "League of Legends",
				owner_id: 1
			}
		
		},

		conversations:
		{
			1:
				{
					id: 1,
					user1_id: 1,
					user2_id: 2
				}
		},

		channels:
		{
			1:
				{
					id: 1
					name: "general"
					description: "For anything related to App Academy"
					server_id: 1
					___
					channel_type
				},
			2: 
				{
					id: 2
					name: "help-requests"
					description: "If you need help, ask here!"
					server_id: 1
				},
			3: {
					id: 3
					name: "general"
					description: "Legaue of Legends general content"
					server_id: 2
				}
		},
		messages:
		{
			1:
				{
					id: 1,
					content: "First!",
					author_id: 1,
					type: "server",
					location_id: 1,
					pinned: false
				},
			2: 
				{
					id: 2,
					content: "Welcome to App Academy! Have fun!",
					author_id: 1,
					type: "server",
					location_id: 1,
					pinned: false
				},
			3: 
				{
					id: 3,
					content: "Thank you!",
					author_id: 2,
					type: "server",
					location_id: 1,
					pinned: false
				},
			4: 
			{
				{
					id: 4,
					content: "Hey Azure, welcome! If you need anything, please let me know.",
					author_id: 1,
					type: "conversation",
					location_id: 1,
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