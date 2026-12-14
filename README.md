# Channels

Firebase-backed YouTube channel directory starter.

## Setup
1. Enable Email/Password in Firebase Authentication.
2. Create a Realtime Database and paste its URL into firebase-config.js.
3. Publish database.rules.json in Realtime Database → Rules.
4. Create your account, then set users/YOUR_UID/role to moderator in Firebase Console. Never allow users to assign their own role.
5. Publish the repository root with GitHub Pages.

Custom schedule records use Unix seconds and explicit start/end timestamps. Full broadcast automation, precise YouTube clip seeking, ad sequencing, and intermission-screen playback require further development and testing. YouTube embeds are subject to autoplay and embedding restrictions.