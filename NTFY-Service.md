# NTFY Service

## What is ntfy?
ntfy is the transport MyBookmarks uses for contact pairing, link sharing, group sharing, member invites, and contact online checks. MyBookmarks uses ntfy as the delivery channel while the app itself controls the pairing and sharing workflows.

## Requirements
- By default MyBookmarks uses the server `https://ntfy.c5p.de`. This server works well for most users. You can enter your own ntfy server at any time in the settings.
- If your ntfy server requires authentication, add the matching token in the settings. MyBookmarks will attach it to every request automatically.

## Set up ntfy in MyBookmarks
1. Open the toolbar `Options` dialog.
2. Switch to the `Sharing` section.
3. Set `Notification server (ntfy) URL` if you do not want to use the default server.
4. Set `Auth Token` if your ntfy server requires bearer authentication.
5. Optionally adjust `Default TTL`, `Quick-Connect code lifetime (sec)`, and `Contact online status timeout (sec)`.
6. Save the options. New contact, share, and Quick-Connect activity will use the updated settings.

## Everyday use
### Connecting contacts
- Open `Contacts & Quick-Connect` from the toolbar.
- In `Quick-Connect`, one side generates a 6-character code in `Receive` mode and the other side enters it in `Send` mode.
- When the pairing finishes, MyBookmarks creates the encrypted pairwise contact channel automatically.
- The contacts tab also shows online status and allows test messages while a contact is online.

### Sharing groups
- Group sharing actions become available from the group context menu once ntfy is configured and at least one contact is connected.
- `Send group` shares a group selection to contacts.
- `Invite members` and `Members` manage the contact-based membership flow for shared groups.

### Sharing links
- Individual links can be sent from the link context menu via `Send link`.
- Incoming shared content can then be accepted directly inside MyBookmarks.

### Quick-Connect code lifetime
- Quick-Connect offers use the configured `Quick-Connect code lifetime (sec)` value.
- If the code expires or the pairing stalls, generate a new code and start again.

## Tips & good practices
- **Check the configuration first:** If share actions are missing, verify the ntfy server URL and that at least one contact is connected.
- **Keep the token current:** When you change the token on your ntfy server, update it in MyBookmarks as well.
- **Watch contact status:** Online status is refreshed from the contacts dialog and depends on the configured timeout.
- **Clean up old contacts:** Removing a contact also tears down its pairwise channel and adds that UUID to the blocked list.

With these basics in place, ntfy becomes the transport layer behind contact pairing and sharing workflows rather than a separate feature you need to operate manually.
