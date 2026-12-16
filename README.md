# Task 4: Setup and Use a Firewall on Windows

## Objective

Configure and test Windows Defender Firewall rules to control inbound
network traffic. This practical demonstrates how a firewall rule can
block incoming TCP connections to a selected local port and how dropped
traffic can be verified through firewall logs.

## Environment

-   **Operating system:** Windows 11
-   **Firewall:** Microsoft Defender Firewall (Windows Defender Firewall
    with Advanced Security)
-   **Command interface:** Command Prompt (CMD), including Administrator
    CMD for firewall configuration
-   **Test client:** Android phone connected to the same Wi-Fi network
-   **Test server:** Python's built-in HTTP server
-   **Protocol tested:** TCP
-   **Test port:** 8080

> Replace or add environment details if your setup differs.

## 1. Check the firewall status

Open Command Prompt and run:

``` cmd
netsh advfirewall show allprofiles
```

This displays the firewall state and policy for the Domain, Private, and
Public profiles.

During this practical, Windows Defender Firewall remained enabled.

## 2. List existing firewall rules

To display the configured firewall rules, run:

``` cmd
netsh advfirewall firewall show rule name=all
```

To inspect a specific rule, use:

``` cmd
netsh advfirewall firewall show rule name="RULE_NAME"
```

## 3. Create an inbound block rule

An initial Telnet-port rule was created for TCP port 23:

``` cmd
netsh advfirewall firewall add rule name="Task4_Block_Telnet" dir=in action=block protocol=TCP localport=23 profile=any
```

The browser test on port 23 was not used as proof because Chrome
reported `ERR_UNSAFE_PORT`. A separate test on port 8080 was used for
the verified demonstration.

The verified test rule was created with:

``` cmd
netsh advfirewall firewall add rule name="Task4_Block_HTTP_Test" dir=in action=block protocol=TCP localport=8080 profile=any
```

The rule was configured with: - **Name:** `Task4_Block_HTTP_Test` -
**Direction:** Inbound - **Action:** Block - **Protocol:** TCP - **Local
port:** 8080 - **Profiles:** Domain, Private, and Public

To inspect the rule:

``` cmd
netsh advfirewall firewall show rule name="Task4_Block_HTTP_Test"
```

## 4. Test the rule

### 4.1 Start a test HTTP server

On the Windows laptop, open a normal (non-Administrator) CMD window and
run:

``` cmd
py -m http.server 8080 --bind 0.0.0.0
```

The server reports that it is serving on `0.0.0.0` port `8080`.

### 4.2 Test before applying the block rule

With the server running and before the port-8080 block rule was applied,
the Android phone was connected to the same Wi-Fi network and opened:

``` text
http://192.168.29.117:8080
```

The directory listing loaded successfully. This confirmed that the phone
could reach the laptop's test server over the local network.

### 4.3 Test after applying the block rule

After the inbound TCP block rule for local port 8080 was added, the same
address was refreshed on the phone.

The browser returned `ERR_CONNECTION_ABORTED`, and the directory listing
was no longer accessible.

## 5. Verify blocked traffic in the firewall log

Dropped-connection logging was temporarily enabled for the Private and
Public profiles:

``` cmd
netsh advfirewall set privateprofile logging droppedconnections enable
netsh advfirewall set publicprofile logging droppedconnections enable
```

The firewall log was checked with:

``` cmd
findstr /C:"DROP TCP" C:\Windows\System32\LogFiles\Firewall\pfirewall.log
```

The log contained entries in this format:

``` text
2026-12-16 23:01:55 DROP TCP 192.168.29.75 192.168.29.117 49674 8080 ...
```

Interpretation: - `DROP TCP` indicates that the firewall dropped a TCP
packet. - `192.168.29.75` was the phone's source IP address during the
test. - `192.168.29.117` was the laptop's destination IP address. -
`8080` was the destination port being blocked.

The source and destination addresses and destination port match the
phone-to-laptop test. This log entry, together with the successful
pre-rule test and failed post-rule test, verifies the inbound block.

## 6. Remove temporary test rules and restore logging

After collecting the test evidence, the temporary rules were removed:

``` cmd
netsh advfirewall firewall delete rule name="Task4_Block_HTTP_Test"
netsh advfirewall firewall delete rule name="Task4_Block_Telnet"
```

Temporary dropped-connection logging was disabled again:

``` cmd
netsh advfirewall set privateprofile logging droppedconnections disable
netsh advfirewall set publicprofile logging droppedconnections disable
```

The Python HTTP server was stopped with `Ctrl + C`. Windows Defender
Firewall was **not** disabled.

## 7. Results

  -----------------------------------------------------------------------
  Test                                Expected/observed result
  ----------------------------------- -----------------------------------
  Access the Python HTTP server       Directory listing opened on the
  before adding the block rule        phone

  Add inbound TCP block rule for      Rule shown as enabled with Action
  local port 8080                     `Block`

  Access the same server after adding Browser returned
  the rule                            `ERR_CONNECTION_ABORTED`

  Inspect Windows Firewall log        `DROP TCP` entries showed traffic
                                      from the phone to the laptop on
                                      destination port 8080

  Clean up                            Temporary rules removed, temporary
                                      logging disabled, server stopped
  -----------------------------------------------------------------------

**Conclusion:** The practical demonstrated how Windows Defender Firewall
filters inbound traffic using a rule based on direction, protocol, local
port, profile, and action. The test showed that TCP traffic arriving at
the laptop on port 8080 was dropped when the inbound block rule was
enabled.

## 8. Screenshots

Create a folder named `screenshots` in this repository and add the
screenshots from your practical. Suggested filenames:

1.  `01-firewall-status.png` --- Firewall profiles showing the firewall
    enabled.
2.  `02-existing-rules.png` --- Existing firewall rules or the command
    used to list them.
3.  `03-http-server-running.png` --- Python HTTP server running on port
    8080.
4.  `04-before-block-phone.png` --- Phone showing the directory listing
    before the block rule.
5.  `05-block-rule-details.png` --- `Task4_Block_HTTP_Test` rule details
    showing Enabled and Action Block.
6.  `06-after-block-phone.png` --- Phone showing
    `ERR_CONNECTION_ABORTED` after the rule was added.
7.  `07-firewall-drop-log.png` --- Firewall log showing `DROP TCP`
    traffic to destination port 8080.
8.  `08-cleanup.png` --- Optional CMD output showing the temporary rules
    were deleted.

Once the screenshots are added, you can reference them in this section,
for example:

``` markdown
![Firewall block rule](screenshots/05-block-rule-details.png)
```

## 9. Key firewall concepts

-   **Inbound rule:** Controls traffic attempting to enter the computer.
-   **Outbound rule:** Controls traffic leaving the computer.
-   **Protocol:** Specifies the network protocol, such as TCP or UDP.
-   **Local port:** The destination port on the Windows computer for
    inbound traffic.
-   **Remote IP:** Identifies the remote host or address range to which
    a rule applies.
-   **Action:** Determines whether matching traffic is allowed or
    blocked.
-   **Profiles:** Apply rules to Domain, Private, and/or Public network
    profiles.

------------------------------------------------------------------------

**Project:** Cyber Security Internship --- Task 4\
**Practical:** Setup and Use a Firewall on Windows\
**Author:** Jagath


## 8. Screenshots

The `screenshots` folder currently contains the two screenshots supplied so far:

### 8.1 Telnet inbound block rule creation and verification

![Telnet block rule created and verified](screenshots/01-telnet-block-rule-created-and-verified.png)

This screenshot shows the command used to create `Task4_Block_Telnet` and the displayed rule properties: Enabled, Inbound, TCP, local port 23, and Action Block.

### 8.2 Telnet inbound block rule details

![Telnet block rule details](screenshots/02-telnet-block-rule-details.png)

This screenshot provides another view of the enabled inbound TCP block rule for local port 23. It also shows the command used to open the Windows Firewall log file.

### 8.3 Existing firewall rules

The following screenshots show portions of the output from listing existing Windows Firewall rules:

![Existing firewall rules, part 1](screenshots/03-existing-firewall-rules-part-1.webp)

![Existing firewall rules, part 2](screenshots/04-existing-firewall-rules-part-2.webp)

### 8.4 HTTP server connectivity before blocking

![Sanitized phone directory listing](screenshots/05-phone-http-directory-listing-sanitized.jpg)

The phone successfully displayed the Python HTTP server's directory listing before the inbound block rule was added. The original screenshot exposed local folder and file names, so the copy included in this repository has those names blurred for privacy.

### Additional evidence not included yet

The following screenshots would make the report more complete, but are not required to understand the test already documented:

1. Firewall profiles showing the firewall enabled.
2. Python HTTP server running on port 8080.
3. `Task4_Block_HTTP_Test` rule details showing Enabled and Action Block.
4. Phone showing `ERR_CONNECTION_ABORTED` after the port-8080 rule was added.
5. Firewall log showing `DROP TCP` entries from the phone to the laptop on destination port 8080.

The exact `DROP TCP` log output was captured during the practical and is described in Section 5. If you still have a screenshot of that output, it can be added here.