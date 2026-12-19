# Chapter 01: Cisco IOS CLI Modes

A clear, beginner-friendly cheat sheet covering Cisco IOS CLI modes with exact commands and prompts.

---

## 1. User EXEC Mode (`Router>`)

- **Prompt:** `Router>`
- **How to enter:** Automatic on initial connection (console, SSH, or Telnet).
- **What you can do:** Basic view and troubleshooting commands such as `ping`, `traceroute`, and `show version`. You cannot view the full configuration or make any changes to the device.

---

## 2. Privileged EXEC Mode (`Router#`)

- **Prompt:** `Router#`
- **How to enter:**
  ```text
  Router> enable
  Router#
  ```
- **What you can do:** Full administrative view and management commands — view full configs (`show running-config`, `show startup-config`), save configs (`copy running-config startup-config`), run debugs, and reboot (`reload`).

---

## 3. Global Configuration Mode (`Router(config)#`)

- **Prompt:** `Router(config)#`
- **How to enter:**
  ```text
  Router# configure terminal
  ```
  *(Shortcut: `conf t`)*
  ```text
  Router# conf t
  Enter configuration commands, one per line.  End with CNTL/Z.
  Router(config)#
  ```
- **What you can do:** Apply device-wide settings that affect the entire router or switch, such as changing the hostname (`hostname R1`), creating user accounts, configuring banners, and entering sub-configuration modes.

---

## 4. Sub-configuration Modes

Entered from Global Configuration Mode to configure a specific component:

- **Interface Configuration Mode (`Router(config-if)#`):**
  ```text
  Router(config)# interface g0/0
  Router(config-if)#
  ```
  Used to configure settings on a single interface (IP address, subnet mask, description, `no shutdown`, etc.).

- **Line Configuration Mode (`Router(config-line)#`):**
  ```text
  Router(config)# line console 0
  Router(config-line)#
  ```
  Used to configure access lines such as console or VTY (passwords, login behavior, idle timeout, etc.).

---

## 5. Moving Backwards

| Command / Key | What It Does | Example |
| :--- | :--- | :--- |
| `exit` | Goes back **one** mode level | `Router(config-if)#` → `Router(config)#` |
| `end` or `Ctrl+Z` | Jumps straight back to **Privileged EXEC mode** from any configuration mode | `Router(config-if)#` → `Router#` |
| `disable` | Returns from **Privileged EXEC mode** to **User EXEC mode** | `Router#` → `Router>` |

---

## 6. Quick Practice Mini-Drill

Start at `Router>`, change the hostname to `R1`, return to Privileged EXEC mode, and save the configuration:

```text
Router> enable
Router# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)# hostname R1
R1(config)# end
R1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#
```
