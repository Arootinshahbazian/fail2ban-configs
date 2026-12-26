# fail2ban-configs

Small, commented **fail2ban** configs for a typical Linux web server: SSH, Nginx and WordPress logins, with sensible defaults and growing bans for repeat offenders.

```
jail.d/00-defaults.local       ignoreip, findtime/maxretry/bantime, incremental bans, nftables
jail.d/sshd.local              SSH brute force (systemd journal backend)
jail.d/nginx-wordpress.local   nginx-http-auth, nginx-botsearch, wordpress-login
filter.d/wordpress-login.conf  failed wp-login.php POSTs and XML-RPC abuse
```

## Install

```bash
sudo apt install fail2ban            # or: sudo dnf install fail2ban
sudo cp jail.d/*.local  /etc/fail2ban/jail.d/
sudo cp filter.d/*.conf /etc/fail2ban/filter.d/
sudo nano /etc/fail2ban/jail.d/00-defaults.local    # add YOUR IPs to ignoreip first
```

**Before restarting, test the filter against your real log.** If it matches nothing, the log format or path is different:

```bash
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/wordpress-login.conf
```

Then check the config and start:

```bash
sudo fail2ban-client -t              # config test
sudo systemctl restart fail2ban
sudo fail2ban-client status
sudo fail2ban-client status wordpress-login
```

## Unban (including yourself)

```bash
sudo fail2ban-client set sshd unbanip 203.0.113.10
sudo fail2ban-client unban --all     # everything, all jails
```

Keep a second SSH session or console access open the first time you enable the `sshd` jail.

## Notes

- **Behind Cloudflare or a load balancer**, the log shows the proxy's IP, not the visitor's. Configure `real_ip_header` / `set_real_ip_from` in Nginx first, or fail2ban will ban the proxy.
- **Plesk and cPanel** have their own fail2ban / cPHulk integration; use the panel's tools instead of these files.
- fail2ban slows brute force down; it does not replace key-only SSH, strong passwords or 2FA.

## Related articles

- [Fail2ban Basics: Block Repeated SSH Login Attempts Without Locking Yourself Out](https://arootinshahbazi.com/en/fail2ban-basics-block-ssh-attempts-safely/)
- [Key-Only SSH Login: Harden sshd_config Without Locking Yourself Out](https://arootinshahbazi.com/en/key-only-ssh-login-harden-sshd-config/)
- [nftables Basics: A Small, Reviewable Firewall on Linux](https://arootinshahbazi.com/en/nftables-basics/)
- [Reviewing iptables Rules: Listing, Counters and Safe Rule Removal](https://arootinshahbazi.com/en/iptables-list-rules-counters-en/)
- [Plesk Fail2Ban and Firewall](https://arootinshahbazi.com/en/plesk-fail2ban-firewall-brute-force-trusted-ips/)

See also [linux-server-hardening](https://github.com/Arootinshahbazian/linux-server-hardening), whose audit script checks that fail2ban is running.

## License

MIT. Server under brute-force attack? [arootinshahbazi.com/en/services](https://arootinshahbazi.com/en/services/)
