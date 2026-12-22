# To Do

A single-user task manager, as an app in this store (`hochschule-jz-todo`). umbrelOS pulls its image from
`ghcr.io/hochschule-jz/todo`; the source is in [hochschule-jz/todo](https://github.com/hochschule-jz/todo).
How to install and release it is in the [store's README](../README.md).

## Reminders on your devices (https)

Over `http://umbrel.local:8742` the app works, but reminders cannot notify you: browsers allow
notifications only on an https address. With one, the app can also be installed on the phone and
starts without a connection. The Umbrel is reached through Tailscale, so nothing is opened to the internet.

There are two ways, the same as for [Einkaufsliste](../hochschule-jz-einkaufsliste/README.md). Both need
Tailscale on the Umbrel and on every device. Use the way you already use there; To Do is then only one more
entry and Einkaufsliste is not touched.

**Is it already set up?** With way A, To Do has an entry in Nginx Proxy Manager under Hosts › Proxy Hosts
that forwards to port `8742`. With way B, this command, in a terminal on the Umbrel, lists an address that
forwards to port `8742`:

```bash
sudo docker exec tailscale_web_1 tailscale serve status
```

If so, go straight to [Turn on reminders](#turn-on-reminders).

### A: your own domain (works on every phone)

Below, `todo.example.eu` stands for your name and `100.x.y.z` for the Umbrel's Tailscale address (shown in
the Tailscale app). If Einkaufsliste already runs this way, Nginx Proxy Manager and the API key are there:
skip steps 3 and 4.

1. **DNS record.** At the domain's DNS provider add an `A` record for the name with the value `100.x.y.z`.
2. **Check before anything else.** On each phone, with Tailscale on, open `http://todo.example.eu:8742`.
   To Do must load. If a phone says the server cannot be found, its DNS refuses private addresses and this
   way does not work for it. (Some endings, like `.dev` or `.app`, only allow https; there a certificate
   warning at `https://…:8742` shows the same thing.)
3. **API key.** Create a key at the DNS provider that may edit DNS records for this domain only. It lets
   the proxy prove to Let's Encrypt that the domain is yours; the Umbrel itself is not reachable for that.
4. **Proxy.** Install „Nginx Proxy Manager“ from the Umbrel App Store. On Umbrel it serves https on port
   `40443`. Ignore its note about port forwarding on the router; that is for public access.
5. **Certificate.** In Nginx Proxy Manager: Certificates › Add › „Let's Encrypt via DNS“. Enter the name,
   choose your DNS provider, put the key into the credentials box in place of the placeholders, and set
   120 propagation seconds. It renews by itself. A wildcard certificate that covers the name works too.
6. **Proxy host.** Hosts › Proxy Hosts › Add: the name, scheme `http`, forward to `100.x.y.z` port `8742`,
   „Block Common Exploits“ on. On the SSL tab choose the certificate and turn on „Force SSL“ and
   „HTTP/2 Support“. The `proxy_buffering off;` line that Einkaufsliste needs is not needed here: To Do
   itself tells the proxy not to hold back changes from other devices.

The address is `https://todo.example.eu:40443`.

### B: Tailscale Serve (no domain needed)

Simpler, but the address is a Tailscale name, which does not resolve on phones with a DNS profile.

1. In the Tailscale admin console, on the DNS page, turn on MagicDNS and „HTTPS Certificates“, if they are
   not on yet. This puts the Umbrel's machine name and the tailnet name into a public certificate log.
2. On the Umbrel, in a terminal. To Do gets port `8444`, because Einkaufsliste uses `8443`:

   ```bash
   sudo docker exec tailscale_web_1 tailscale serve --bg --https=8444 http://localhost:8742
   ```

   ```bash
   sudo docker exec tailscale_web_1 tailscale serve status
   ```

   The second command shows the address, like `https://umbrel.tail1234.ts.net:8444`. If the container
   has another name, `sudo docker ps --format '{{.Names}}' | grep -i tailscale` shows it.

To undo: `sudo docker exec tailscale_web_1 tailscale serve --https=8444 off`. If the address stops
answering after an update of Umbrel's Tailscale app, run the `serve` command again.

## Turn on reminders

Every device is turned on separately.

1. **Open the https address.** If the device has an older To Do icon, open that one once while connected, so
   waiting changes are sent, then delete it.
2. **iPhone and iPad only** (iOS 16.4 or later): in Safari choose Share › „Add to Home Screen“ and open To Do
   from the new icon. iOS allows notifications only there, not in a browser tab.
3. In To Do open Einstellungen › Allgemein (Settings › General). „Erinnerungsbenachrichtigungen aktivieren“
   (Turn on reminder notifications) must be on; this switch counts for all devices.
4. Below it tap „Auf diesem Gerät aktivieren“ (Turn on for this device) and allow notifications. It then
   says „Dieses Gerät erhält Erinnerungen.“ (This device gets reminders.)

Turn on „VPN On Demand“ in the phone's Tailscale app, so To Do opens away from home too.

## Check that a reminder arrives

1. **Test notification.** In the same place tap „Testbenachrichtigung senden“ (Send test notification).
   „Benachrichtigungen funktionieren 🎉“ (Notifications are working) appears within a few seconds, on every
   device that is turned on.
2. **Real reminder.** Create a task, choose „Datum und Uhrzeit auswählen“ (Pick a date & time) under its
   reminder and take the next half hour. Leave the task open, close To Do and lock the phone. The
   notification shows the task's title and „Erinnerung · “ with the list's name, at most about half a minute
   after the time. Tapping it opens the task.

### If nothing arrives

| What you see | What to do |
| --- | --- |
| „Dieser Browser kann keine Benachrichtigungen anzeigen.“ (This browser can't show notifications.) | The address is not https, or on the iPhone To Do is open in a tab instead of from its icon. Right after the first start, close To Do and open it again. |
| „Benachrichtigungen sind in diesem Browser blockiert.“ (Notifications are blocked in this browser.) | Allow them for To Do in the device's or the browser's notification settings, then open To Do again. |
| „Dieses Gerät erhält Erinnerungen.“, but the test does not appear | Check Focus or Do Not Disturb and the device's notification settings for To Do (and for the browser on a computer). Then ask the server, see below. |
| The test arrives, but a reminder does not | Check the switch in step 3 of „Turn on reminders“ and that the task was not completed before the time. |

This sends the test again and shows what the server did. Run it in a terminal on the Umbrel:

```bash
curl -X POST http://localhost:8742/api/push/test
```

- `"total":0`: no device is turned on. Repeat „Turn on reminders“.
- `"sent"` is 1 or more: Apple, Google or Mozilla took the notification; look at the device's settings.
- `"failed"` is 1 or more: the Umbrel could not deliver. It needs internet access to reach those services.
  The reason is in the log:

  ```bash
  sudo docker logs hochschule-jz-todo_server_1 2>&1 | grep push
  ```

- `"pruned"` is 1 or more: a device's old registration was removed. Turn that device on again if you still use it.

## Good to know

- To Do has no sign-in, and Umbrel's own login is not put in front of it (`PROXY_AUTH_ADD: "false"`).
  Everyone who can reach the address, in your tailnet or your home network, can read and change your tasks.
- Do not use Tailscale Funnel or a port forward on the router: both put the app on the open internet.
- Notifications travel through the push service of Apple, Google or Mozilla, encrypted. They arrive with
  Tailscale off too; opening the task's current state needs Tailscale.
- A reminder is sent once. If it could not be delivered at its time, it is not sent again.
- `port: 8742` must not be used by another app on the Umbrel. If you change it in `umbrel-app.yml`, change it
  in the proxy host or the `serve` command too.
