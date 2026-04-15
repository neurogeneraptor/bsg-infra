# Mail — iRedMail (Corporate Email)

| | |
|---|---|
| VM | 119 |
| IP | 10.10.10.119 |
| Node | Mriya |
| OS | Debian 12 |
| Stack | iRedMail 1.7 (Postfix + Dovecot + SOGo + ClamAV + SpamAssassin) |
| Domain | bsg-plus.ru |
| Webmail | https://mail.bsg-plus.ru/SOGo |
| Admin | https://mail.bsg-plus.ru/iredadmin |

---

## External DNS Records

| Record | Type | Value |
|---|---|---|
| mail.bsg-plus.ru | A | 203.0.113.10 |
| bsg-plus.ru | MX (10) | mail.bsg-plus.ru |
| bsg-plus.ru | TXT (SPF) | `v=spf1 ip4:203.0.113.10 ~all` |
| \_dmarc.bsg-plus.ru | TXT | `v=DMARC1; p=quarantine; rua=mailto:dmarc@bsg-plus.ru` |
| default.\_domainkey.bsg-plus.ru | TXT | DKIM public key |

---

## Port Forwards on Router

| Protocol | WAN Port | Internal | Notes |
|---|---|---|---|
| SMTP | 25 | 10.10.10.119:25 | Inbound mail |
| SMTPS / submission | 587 | 10.10.10.119:587 | Outbound client mail |
| IMAPS | 993 | 10.10.10.119:993 | IMAP TLS |

---

## Mailboxes

| Address | Role | Purpose |
|---|---|---|
| director@bsg-plus.ru | Director 1 | Executive mailbox |
| director2@bsg-plus.ru | Director 2 | Executive mailbox |
| secretary@bsg-plus.ru | Secretary / Reception | Reception mailbox |
| info@bsg-plus.ru | — | Public alias → secretary |
| alerts@bsg-plus.ru | — | Zabbix alert alias → it-admin |
| dmarc@bsg-plus.ru | — | DMARC reports |
| engineering@bsg-plus.ru | — | Group alias → engineering dept |
| it-admin@bsg-plus.ru | IT admin | Infrastructure admin mailbox |

Additional mailboxes provisioned on request.

---

## Relay for Zabbix

Zabbix sends alerts via SMTP relay on 10.10.10.119:587 as `alerts@bsg-plus.ru`. Authentication credentials stored in Zabbix → Administration → Media types → Email.

---

## Backup

Monthly snapshot via PBS-2 (VM 120). Additionally, iRedMail built-in backup of `/var/vmail/` runs via cron to an external volume.

---

## Planned Enhancements

- Enable 2FA (TOTP) for webmail access for director accounts
- Migrate spam filtering from SpamAssassin to rspamd
- Verify DKIM signing is active and test via mail-tester.com
