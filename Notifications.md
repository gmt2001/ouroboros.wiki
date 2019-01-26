Ouroboros uses [apprise](https://github.com/caronc/apprise) to support a large variety of notification platforms.

Example email/webhook usage with ouroboros:

```shell
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros -N 'mailtos://myUsername:myPassword@gmail.com?to=receivingAddress@gmail.com'\ 
  'jsons://webhook.site/something'
```

Currently [supported by apprise](https://github.com/caronc/apprise#supported-notifications):

- Email
- Webhooks
  - JSON
  - XML
- Boxcar
- Discord
- Emby
- Faast
- Growl
- IFTTT
- Join
- Kodi
- Prowl
- Pushalot
- PushBullet
- Pushjet
- Pushover
- Rocket.chat
- Slack
- Stride
- Telegram
- Twitter
- XBMC
- Windows Notifications