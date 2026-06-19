# Observed results

**Author:** HAMAILI Ahmed-Imad

The screenshots included in `docs/screenshots/` show the following checks:

- Router0 has connected routes for the internal `/26` networks and a default route toward Router1.
- Router1 has the remote server network connected and a default route toward Router0.
- Switch1 contains VLAN 10 and VLAN 30 access ports.
- Switch1 uses `Fa0/7` as an 802.1Q trunk.
- Router0 has NAT translations for the internal HTTP server.
- Router0 has ACLs for NAT selection and traffic filtering.

The lab can be verified again by running the commands listed in `commands/verification-commands.txt`.
