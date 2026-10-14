
## Ports

┌───────────┬──────────────────────────────────────────────┐
│   Port    │                     Use                      │
├───────────┼──────────────────────────────────────────────┤
│ 8080      │ HTTP admin, first setup, recovery            │
├───────────┼──────────────────────────────────────────────┤
│ 443       │ HTTPS (JMAP, CalDAV, CardDAV, WebDAV, admin) │
├───────────┼──────────────────────────────────────────────┤
│ 25        │ SMTP inbound                                 │
├───────────┼──────────────────────────────────────────────┤
│ 465       │ SMTPS                                        │
├───────────┼──────────────────────────────────────────────┤
│ 587       │ Submission                                   │
├───────────┼──────────────────────────────────────────────┤
│ 143 / 993 │ IMAP / IMAPS                                 │
├───────────┼──────────────────────────────────────────────┤
│ 110 / 995 │ POP3 / POP3S                                 │
├───────────┼──────────────────────────────────────────────┤
│ 4190      │ ManageSieve                                  │
└───────────┴──────────────────────────────────────────────┘

> First boot binds 25, 465, 993, 995, 4190, 443, 8080. Add 143 / 110 / 587 if you need them.

>:25 and :443 need root or cap_net_bind_service. For a local try, use 8080 only.

## CLI

stalwart -c <PATH>     start with this config
stalwart -V            version
## stalwart -h            help
stalwart -e <PATH>     export store
stalwart -i <PATH>     import store
stalwart -o            store console

-e / -i / -o still need -c.

Config path can also come from CONFIG_PATH.

## Useful env

┌─────────────────────────────┬────────────────────────────────────────────┐
│          Variable           │                  Purpose                   │
├─────────────────────────────┼────────────────────────────────────────────┤
│ STALWART_RECOVERY_ADMIN     │ user:password for bootstrap/recovery       │
├─────────────────────────────┼────────────────────────────────────────────┤
│ STALWART_RECOVERY_MODE      │ true / 1 to force recovery                 │
├─────────────────────────────┼────────────────────────────────────────────┤
│ STALWART_RECOVERY_MODE_PORT │ recovery HTTP port (default 8080)          │
├─────────────────────────────┼────────────────────────────────────────────┤
│ STALWART_HOSTNAME           │ hostname in HTTP responses                 │
├─────────────────────────────┼────────────────────────────────────────────┤
│ STALWART_PUBLIC_URL         │ public base URL for OAuth / JMAP discovery │
└─────────────────────────────┴────────────────────────────────────────────┘