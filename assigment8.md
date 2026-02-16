![](assigment8.png)



Server Firewall (UFW) Configuration Report
This report documents the security configuration of the server using the Uncomplicated Firewall (UFW) to protect against unauthorized access and network attacks.

## 1. Global Policies and Startup
The firewall is configured to block all incoming traffic by default while allowing outgoing traffic. It is set to automatically load upon system startup.

Default Incoming: Deny

Default Outgoing: Allow

Status: Active and enabled on system startup

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable

## 2. Allowed Services and Rules
Specific rules have been created to allow traffic for essential services required for server operation.
Service	Port / Protocol	Action	Reason
OpenSSH	22/tcp	ALLOW IN	Essential for remote server administration.
HTTP	80/tcp	ALLOW IN	Allows standard web server traffic.
HTTPS	443/tcp	ALLOW IN	Allows secure web server traffic via SSL/TLS

## 3. Logging and Monitoring
To maintain high visibility of network activity and security events, high-level logging has been enabled.

Logging Level: High (on (high))

Command used: sudo ufw logging high

Note: High-level logging records all packets that do not match the default policy, as well as packets matching logged rules, which is crucial for auditing blocked connections.

## 4. Attack Prevention and Rate Limiting
The firewall includes rules designed to mitigate common network attacks, specifically targeting Brute Force and Denial of Service (DoS) attempts.

SYN Flood and Brute Force Mitigation
The limit rule was applied to the SSH service.

Rule: limit ssh (22/tcp)

Function: This rule helps prevent SYN Flood and Brute Force attacks. UFW will deny connections from an IP address that has attempted to initiate 6 or more connections within the last 30 seconds.

Prevention of Other Common Attacks
In addition to SYN flooding, the following protection is inherent in this configuration:

Port Scanning Prevention: By setting the default policy to deny, the server becomes "stealthier," as it will not respond to probes on unauthorized ports.

Stateful Inspection: UFW automatically tracks the state of connections, ensuring that only valid, established responses are allowed back into the server.

## 5. Firewall Status Summary
The final configuration as verified by sudo ufw status verbose:

Plaintext
Status: active
Logging: on (high)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443                        ALLOW IN    Anywhere
22/tcp                     LIMIT IN    Anywhere


[
This documentation was prepared and formatted with the assistance of Gemini, an AI collaborator.]