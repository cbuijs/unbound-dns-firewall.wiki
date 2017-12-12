Install and configure:

- Copy dns-firewall.py to unbound directory.
- If needed, change "intercept_address".
- Change unbound.conf as follows:

  server:
    chroot: ""
    module-config: "python validator iterator"

  python:
    python-script: "/unbound/directory/dns-firewall.py"

- Create the black/whitelists as desired (filenames can be modified).
- Restart unbound.