# Profiles and Subscriptions

Profiles save a server and a mode under a name so you can start a known-good setup with one click. Subscriptions keep a provider's server list up to date.

## Quick-start profiles

The **Profiles** box on the main window has four buttons by default. The number is set by **Settings > General > Profile Count**.

### Saving a profile

1. Select the server and mode you want.
2. Type a name in the **Profile** field, for example `Work` or `Gaming`.
3. **Ctrl+Click** an empty profile button.

The button takes the name and stores the server and mode it was created from.

### Using, changing and deleting

| Action | Result |
|---|---|
| **Click** | Selects the saved server and mode, then stops the current session and starts the profile. |
| **Ctrl+Click** | Overwrites that slot with the current server and mode. |
| **Shift+Click** | Deletes the slot. |

A profile starts immediately; you do not need to press Start afterwards. If the saved server or mode no longer exists, Netrix reports *"Server not found"* or *"Mode not found"*.

### How matching works

A profile stores the server's **remark** and the mode's **remark**, not the whole object. That keeps profiles small and lets them survive edits, but it has consequences:

- Renaming a server or a mode can break any profile that referenced it.
- Two servers with the same remark are ambiguous; the first match wins.
- Deleting and re-adding a server with the same remark keeps the profile working.

Keep remarks stable if you rely on profiles or on [auto profile](Gaming#auto-profile) rules.

### Layout

The buttons form a grid. `ProfileTableColumnCount` in `data\settings.json` controls how many columns are used; the default is 5. The window grows or shrinks with the number of rows.

## Subscriptions

A subscription is a URL that returns a server list. Most providers return a base64-encoded list of share links; plain lists work too.

### Adding a subscription

1. Open **Subscription > Manage Subscriptions**.
2. Enter the URL and a **remark**. The remark becomes the server **group** for the servers it adds.
3. Optionally enter a **User-Agent**. Leave it empty unless the provider requires one; Netrix then sends its default.
4. Press **Add**.
5. Choose **Subscription > Update Servers**.

### Updating

- **Subscription > Update Servers** fetches every enabled subscription.
- **Settings > Others > Update Servers when opened** refreshes them at launch.
- An update **replaces the servers in that subscription's group**. Servers you added by hand in a different group are untouched.
- Disable a subscription with its checkbox to skip it during updates.
- Deleting a subscription can also delete the servers it created, depending on the choice in the dialog.

The group is the link between a subscription and its servers. If you rename the subscription remark, existing servers stay in the old group and the next update treats them as unrelated. Rename through the dialog so the servers are renamed with it.

### What a subscription can contain

Any scheme Netrix supports:

```text
ss://
ssr://
vmess://
vless://
trojan://
ssh://
wireguard://
```

SOCKS5 entries need a form-compatible representation and are usually added by hand.

## Importing links without a subscription

Copy links to the clipboard and choose **Server > Import Servers From Clipboard**. This is a one-time import; it does not refresh later. Use a subscription if the provider rotates servers.

## Backups

Servers, subscriptions and profiles all live in `data\settings.json`. Copy that file (and `settings.json.bak`) to keep them. See [Files and Backup](Files-and-Backup).

## Related pages

- [Servers](Servers)
- [Gaming](Gaming)
- [Settings Reference](Settings-Reference)
