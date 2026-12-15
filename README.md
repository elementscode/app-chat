![Chat: The general channel with its messages, emoji reactions, a mention and the member list on the right.](.github/chat.png)

# Chat

An open source chat for a team or community, with channels, emoji reactions, image attachments and a list of who is online. Use the chat as it is, or ask an AI agent such as Claude Code for each change your community needs.

**[Run the chat on your machine](https://elements.dev/apps/chat)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Channels.** Each topic gets its own channel in the sidebar. A message sent in a channel appears in every window that has the channel open.
- **Unread counts.** The sidebar shows the number of unread messages after each channel name. A New messages line marks where the person stopped reading.
- **Reactions.** A person reacts to a message with an emoji, and the reaction shows under the message with a count.
- **Image attachments.** A person attaches a PNG, JPEG, GIF or WebP image to a message.
- **Mentions.** Typing @ suggests members by name. A mentioned member who is offline gets an email with the message.
- **Presence and typing.** A member list shows who is online and who is offline, and a line under the message box shows who is typing. An admin creates, renames and archives channels and removes members.

## Elements

You continue building the chat with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This chat is built with these parts of Elements:

- **Live tables.** Channels, messages and unread counts update in every open window when a member sends, reacts or reads.
- **Channels.** Presence and typing indicators reach every member who has the channel open.
- **Sign-in and sessions.** Admin and member accounts, and a sign-up page for new members.
- **Jobs.** A background job sends the mention email.
- **Email.** The email that tells an offline member who mentioned them and where.
- **RPC functions.** The browser calls server functions directly, such as the function that removes a member.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
