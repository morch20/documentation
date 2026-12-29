# SSH basics

A practical guide for setting up SSH between a Mac and a Debian home
server, including password login, ordinary SSH keys, and Touch ID-backed
Secure Enclave keys.

> **Scope:** Examples use a Debian server named `homeserver`, username
> `jomel`, and example IP address `192.168.1.178`. Replace these with
> your actual values. Commands marked **Mac** run on macOS; commands
> marked **Debian** run on the server.

### Official SSH Website

[openssh.org](https://www.openssh.org/)


### Table of Contents
 - [SSH Service on the Debian server](#ssh-service-on-the-debian-server)
    - [Check SSH Service](#check-ssh-service)
    - [Start SSH Service](#start-ssh-service)
    - [Install SSH Service](#install-ssh-service)
    - [Get server's IP Address](#get-servers-ip-address)
 - [SSH into server](#ssh-into-server)
    - [Password authentication](#password-authentication)
    - [Ed25519 public/private key and a passphrase](#ed25519-publicprivate-key-and-a-passphrase)
    - [Connect using Mac Touch ID (Secure Enclave)](#connect-using-mac-touch-id-secure-enclave)
 - [Configuration files](#configuration-files)
 - [Removing the SSH setup and returning to password login](#removing-the-ssh-setup-and-returning-to-password-login)
    - [Remove public keys from server](#remove-public-keys-from-server)
    - [Remove the Mac SSH host configuration](#remove-the-mac-ssh-host-configuration)


### Important security notes

-   We recommend you configure a DHCP reservation so your server (Debian) always has the same IP Address
-   A public key belongs on the server; a private key stays on the
    client.
-   A key passphrase protects a private-key file at rest. It is not the
    Debian login password.
-   Disabling SSH password authentication and only allowing public/private key 
    authentication is the recommended security standard.
-   Disabling SSH password authentication does not disable the Debian
    account password for local login or `sudo`.
-   Do not expose SSH directly to the public internet by forwarding port
    22 unless you have a deliberate, well-understood security plan. For
    remote access to a home server, a private overlay VPN such as
    Tailscale is often easier to secure.
-   Keep at least one tested recovery path before changing SSH
    authentication or configuration.



<br />
<br />


# SSH service on the Debian server
We need to make sure the server we are trying to connect has the SSH Service installed and started, and we need to get the server's IP Address to SSH into.

<br />

## Check SSH Service

On the Debian server, check the service:

``` bash
sudo systemctl status ssh
```

Look for `Active: active (running)`.

<br />

## Start SSH Service

If SSH is installed but stopped, start it:

``` bash
sudo systemctl start ssh
```

Enable it to start automatically at boot:

``` bash
sudo systemctl enable ssh
```

You can start and enable it together:

``` bash
sudo systemctl enable --now ssh
```

<br />

## Install SSH Service
If Debian reports that `ssh.service` could not be found, install the
server package, start it, and enable it:

``` bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

<br />

## Get server's IP address
Check the server's IP address:

``` bash
hostname -I
```

Use the address reachable from your Mac, normally the server's LAN IPv4
address.


<br />
<br />


# SSH into server
SSH supports several authentication methods. There are two approaches:

- The simplest is **password-based authentication**, where the user provides the username and password of the server's account. 

- The most common approach is **key-pair authentication**, which uses a public and private key pair: the public key is stored on the server, while the private key remains on the user's local machine. The private key can optionally be protected with a passphrase, providing an additional layer of security.

- On macOS, it is also possible to use a **key pair backed by Apple's Secure Enclave**, allowing the user to authenticate using Touch ID instead of entering a passphrase. This provides a convenient and secure way to authenticate without exposing the private key material.

The recommended approach is to use key-pair-based authentication rather than password-based authentication. My preferred setup uses two key pairs to provide both convenience and redundancy:

1. A Secure Enclave-backed key pair using Touch ID — this is secure and convenient, as authentication can be completed with a fingerprint instead of entering a passphrase. However, the key is tied to the Mac's Secure Enclave, meaning it may be lost if the Mac is damaged, replaced, or becomes inaccessible.

2. A traditional key pair protected by a passphrase — the passphrase can be stored securely in Apple's Passwords app, making it easy to retrieve when needed. This provides a backup authentication method if Touch ID is unavailable or the Mac containing the Secure Enclave key is damaged or inaccessible.

<br />

> We recommend you configure a DHCP reservation so your server (Debian) always has the same IP Address

<br />

**Good to know**
You can run your server headless (without an GUI just the terminal) if you only plan to use it through SSH.

You can achieve that by doing the following:

1. Boot into multi-user mode without starting graphical desktop environment
    ```bash
    sudo systemctl set-default multi-user.target
    ```
2. Verify changes:
    ```bash
    systemctl get-default
    ```
3. Reboot:
    ```bash
    sudo reboot
    ```
You should be able to ssh into the server normally. Connecting a monitor, mouse, and keyboard still works on the server; all you will see is a terminal instead of a GUI.

You can always restore the graphical desktop environment by running:
```bash
sudo systemctl set-default graphical.target
```

<br />

## Password Authentication

From the Mac Terminal:

``` bash
ssh jomel@192.168.1.178
```

The first time, SSH may ask whether you trust the server's host key.
Verify the fingerprint through a trusted channel if possible, then type
`yes`. This will add it to the Mac's `~/.ssh/known_hosts`. 

> SSH-ing for the first time into server will add the fingerprint into `~/.ssh/known_hosts` regardless of the authentication method.

Enter the **Debian account password** when prompted. The password is not
displayed as you type.

To disconnect:

``` bash
exit
```

This is password-based SSH authentication. It is separate from the
password used by `sudo` after you log in.


<br />

## Ed25519 public/private key and a passphrase

SSH keys come in a pair:

-   **Private key:** stays on the Mac. Protect it; never send it to the
    server or share it.
-   **Public key:** copied to the Debian account's
    `~/.ssh/authorized_keys` file.

### 1. Generate a key on the Mac

Check whether you already have a key before generating another. The keys should be in the `~/.ssh` directory where the pair have the same name but that one that ends on `.pub` is the public key:

``` bash
ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub
```

If you do not have a key you intend to use, create one:

``` bash
ssh-keygen -t ed25519 -C "mac-to-homeserver"
```

When prompted for a file, press Enter to use the default
`~/.ssh/id_ed25519` path (only if you are happy to use that path and it
does not overwrite a key you need). 

Enter a strong passphrase when
prompted. (Not entering a passphrase and hitting `Enter` will "disable" the passphrase)

> I recommend to name the file based on type of key and description. For example:
> - id_ed25519_homeserver
> - id_ed25519_github
> - id_ed25519_work
> You can add `-f` option to achieve that when generating the key. Ex: `ssh-keygen -t ed25519 -C "mac-to-homeserver" -f ~/.ssh/id_ed25519_homeserver`

The passphrase encrypts the private-key file on the Mac. It is not the
Debian account password. Be free to store it in the password app.

### 2. Install the public key on Debian

From the Mac:

``` bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub jomel@192.168.1.178
```

Enter the Debian account password when requested. This adds the public
key to the Debian user's `~/.ssh/authorized_keys`.

If `ssh-copy-id` is unavailable, you can append the public key manually.
On the Mac, display it:

``` bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete single line. Log in to Debian with the account
password, then run:

``` bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste the public-key line on its own line, save, and then run:

``` bash
chmod 600 ~/.ssh/authorized_keys
```

### 3 Test key authentication

From the Mac:

``` bash
ssh -o PreferredAuthentications=publickey \
    -o PasswordAuthentication=no \
    jomel@192.168.1.178
```

If this connects without asking for the Debian account password,
public-key authentication works. If the key is not loaded into an agent,
SSH may ask for the **key's passphrase**. Enter it; it will not be
displayed.

To test a particular key explicitly:

``` bash
ssh -i ~/.ssh/id_ed25519 \
    -o IdentitiesOnly=yes \
    jomel@192.168.1.178
```

### 4 (Optional) Load the passphrase-protected key into ssh-agent
Although loading an SSH key into ssh-agent is optional, it is recommended for convenience and easier key management. The agent securely holds your unlocked private key in memory, allowing SSH to use it for authentication without requiring you to enter your key's passphrase every time you connect to a server. This is particularly useful when managing multiple servers or establishing frequent SSH connections. Your private key remains protected on disk, while the agent handles authentication on your behalf for as long as the key remains loaded.

To load the key into the current agent session:

``` bash
ssh-add ~/.ssh/id_ed25519
```

Enter the key passphrase when prompted. Check loaded identities:

``` bash
ssh-add -l
```

<br />

## Connect using Mac Touch ID (Secure Enclave)

This method uses a P-256 key protected by the Mac's Secure Enclave. The
private key is non-exportable; OpenSSH uses a local key-handle file to
refer to the hardware-backed identity. The server only receives and
stores the public key.

**Requirements and cautions**

-   Use a Mac with Touch ID and a supported macOS version.
-   Keep another working way into the server until the Touch ID method
    has been tested.
-   Do not delete the local key-handle file; it is needed to use the
    identity.
-   Keep a separate backup SSH key if you need recovery after losing
    access to this Mac.
-   Touch ID is used when a new SSH authentication requires a signature.
    It does not re-prompt for every command inside an already-open SSH
    session.

### 1. Create a biometric Secure Enclave identity (Mac)

Run:

``` bash
sc_auth create-ctk-identity -l "homeserver-ssh" -k p-256-ne -t bio
```

Authenticate when macOS prompts. Confirm that the identity exists:

``` bash
sc_auth list-ctk-identities -t ssh
```

Find the `homeserver-ssh` row. Its key type should be `p-256-ne`, and
protection should show `bio`.

### 2. Load the identity into ssh-agent (Mac)

Run:

``` bash
ssh-add -K -S /usr/lib/ssh-keychain.dylib
```

If prompted for an authenticator PIN, follow the prompt; for this Touch
ID-backed identity, the workflow may ask for biometric authentication
instead.

List public keys available from the agent:

``` bash
ssh-add -L
```

Find the line beginning with:

``` text
sk-ecdsa-sha2-nistp256@openssh.com
```

### 3. Create a local OpenSSH key handle (Mac)

The Secure Enclave private key cannot be exported as an ordinary
private-key file. Create a local OpenSSH reference/handle for it:

``` bash
cd ~/.ssh
ssh-keygen -w /usr/lib/ssh-keychain.dylib -K -N ""
```

This workflow should create a local handle and its public-key companion,
commonly named:

``` text
~/.ssh/id_ecdsa_sk_rk
~/.ssh/id_ecdsa_sk_rk.pub
```

If the command reports that it cannot discover a resident key or creates
different filenames, stop and inspect its output rather than assuming
these filenames exist. Do not overwrite or delete existing key files.

Be free to rename the files to something like this:
```bash
# Run this inside of ~/.ssh/
mv id_ecdsa_sk_rk id_ecdsa_sk_rk_homeserver_touchid
mv id_ecdsa_sk_rk.pub id_ecdsa_sk_rk_homeserver_touchid.pub
```

### 4. Install the public key on Debian

Check that the file contains a valid public key:

``` bash
ssh-keygen -lf ~/.ssh/id_ecdsa_sk_rk_homeserver_touchid.pub
```

Run on the Mac:

``` bash
ssh-copy-id -f -i ~/.ssh/id_ecdsa_sk_rk_homeserver_touchid.pub jomel@192.168.1.178
```

The `-f` option is useful here because the Secure Enclave private key is
not a normal private-key file matching the `.pub` file. Authenticate
using your existing working SSH method when asked.

The public key is added to the Debian account's
`~/.ssh/authorized_keys`.



### 6. Test Mac SSH client

Run:

``` bash
ssh \
  -o HostName=192.168.1.178 \
  -o User=jomel \
  -i ~/.ssh/id_ecdsa_sk_rk_homeserver_touchid \
  -o SecurityKeyProvider=/usr/lib/ssh-keychain.dylib \
  -o IdentitiesOnly=yes \
  -o PubkeyAcceptedAlgorithms=sk-ecdsa-sha2-nistp256@openssh.com \
  homeserver
```

Notes:

-   Replace the username and IP address.
-   Replace the file name of the private key


The Mac should request Touch ID when the Secure Enclave key is used. If
it connects without a Touch ID prompt, do not assume the correct
identity was used. Check the verbose output.


<br />
<br />



# Configuration files

### Configuration file for client (Mac)
Create or edit the `~/.ssh/config` file to something like this:

```sshconfig

# ================================================================
# GLOBAL DEFAULTS
# Applied to every SSH connection unless overridden by a Host block.
# ================================================================

Host *

    # ─── Authentication ──────────────────────────────────────────

    # Enable public-key authentication.
    PubkeyAuthentication yes

    # Only attempt public-key authentication.
    # Prevents SSH from trying password or keyboard-interactive methods.
    PreferredAuthentications publickey

    # Never authenticate using the account password.
    PasswordAuthentication no

    # Disable keyboard-interactive authentication.
    # Prevents alternative password-based prompts through PAM.
    KbdInteractiveAuthentication no


    # ─── Server identity verification ───────────────────────────

    # Ask before trusting an unknown server host key.
    # Refuse connections if a previously trusted key changes.
    StrictHostKeyChecking ask

    # Hash hostnames and IP addresses stored in known_hosts.
    # Makes it harder to identify your saved hosts by reading the file.
    HashKnownHosts yes

    # Automatically accept additional host keys sent by a server
    # that has already been authenticated.
    UpdateHostKeys yes


    # ─── SSH key selection ───────────────────────────────────────

    # Only use the identity files explicitly configured for a host.
    # Prevents SSH from offering every key loaded into the agent.
    IdentitiesOnly yes


    # ─── Forwarding ──────────────────────────────────────────────

    # Do not forward your local SSH agent to the remote server.
    # Prevents the remote machine from using your forwarded agent.
    ForwardAgent no

    # Disable X11 graphical application forwarding.
    ForwardX11 no


    # ─── Connection reliability ──────────────────────────────────

    # Send a keepalive message every 60 seconds.
    # Helps detect broken or inactive network connections.
    ServerAliveInterval 60

    # Disconnect after 3 unanswered keepalive messages.
    # With the interval above, this is approximately 3 minutes.
    ServerAliveCountMax 3

    # Give the connection 15 seconds to establish.
    ConnectTimeout 15


    # ─── Logging ─────────────────────────────────────────────────

    # Provide detailed connection logs.
    # Useful for troubleshooting authentication and host key issues.
    LogLevel VERBOSE



# ================================================================
# SECURE ENCLAVE KEY (TOUCH ID)
# Uses your Mac's Secure Enclave-backed SSH identity.
# ================================================================

Host homeserver-touchid

    # Server IP address or hostname.
    HostName 192.168.1.178

    # Debian account username.
    User jomel

    # Local SSH key handle associated with the Secure Enclave identity.
    # This is not an ordinary exportable private key.
    IdentityFile ~/.ssh/id_ecdsa_sk_rk_homeserver_touchid 

    # macOS provider that allows OpenSSH to communicate with
    # the Secure Enclave and request biometric authentication.
    SecurityKeyProvider /usr/lib/ssh-keychain.dylib



# ================================================================
# REGULAR ED25519 KEY (NO TOUCH ID)
# Uses a traditional SSH private key stored on your Mac.
# ================================================================

Host homeserver-passphrase

    # Same server as the Secure Enclave configuration.
    HostName 192.168.1.178

    # Same Debian account username.
    User jomel

    # Path to your regular Ed25519 private key.
    # If protected by a passphrase, SSH may request it when needed.
    IdentityFile ~/.ssh/id_ed25519_homeserver

```

Then, check permissions of the client's SSH configuration:
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```


### Configuration file for server (Debian)

> **Important!** <br />
> in case something goes wrong, make sure to have an SSH connection already open since on your client (Mac) since this configuration file disables `PasswordAuthentication`.

Create or edit the file `/etc/ssh/sshd_config.d/99-hardening.conf` to something like this:

```sshconfig

# ================================================================
# AUTHENTICATION
# ================================================================

# Prevent direct SSH login as root.
# Use your regular account and sudo instead.
PermitRootLogin no

# Disable password-based SSH authentication.
PasswordAuthentication no

# Disable keyboard-interactive authentication.
KbdInteractiveAuthentication no

# Require public-key authentication.
AuthenticationMethods publickey

# Only allow the specified Debian account to connect through SSH.
AllowUsers jomel


# ================================================================
# SESSION LIMITS
# ================================================================

# Give clients 30 seconds to authenticate after connecting.
LoginGraceTime 30

# Allow a maximum of 3 authentication attempts per connection.
MaxAuthTries 3

# Limit concurrent unauthenticated connections.
# 10 connections immediately accepted, then 30% randomly dropped,
# increasing up to a maximum of 100 unauthenticated connections.
MaxStartups 10:30:100


# ================================================================
# REDUCE ATTACK SURFACE
# ================================================================

# Disable X11 graphical application forwarding.
X11Forwarding no

# Prevent clients from forwarding their local SSH agent.
AllowAgentForwarding no

# Disable TCP port forwarding and SSH tunneling.
AllowTcpForwarding no

# Disable network tunneling through SSH.
PermitTunnel no

```

After saving the file, run:
```bash
sudo sshd -t
```
This checks for configuration errors without restarting SSH.


Then inspect the effective settings:
```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|authenticationmethods|allowusers|allowtcpforwarding|allowagentforwarding|x11forwarding|permittunnel)'
```

if everything looks correct:
```bash
sudo systemctl reload ssh
```

Finally, run:
```bash
sudo chmod 700 /etc/ssh/sshd_config.d
sudo chmod 600 /etc/ssh/sshd_config.d/99-hardening.conf
```


<br />
<br />




# Removing the SSH setup and returning to password login

This section removes the keys and client configuration created in this
guide while leaving the Debian SSH server installed and running. **Do
not do this until you have confirmed that password login works.** Keep
an existing server session open while testing.

### First confirm password login still works

From a separate Mac Terminal window:

``` bash
ssh -o PubkeyAuthentication=no \
    -o PreferredAuthentications=password \
    jomel@192.168.1.178
```

If password login is not permitted by the server configuration, first
restore password authentication as described below. Do not proceed until
you can log in with the Debian account password.

<br />

## Remove public keys from server

Log in to Debian and inspect the authorized keys:

``` bash
nano ~/.ssh/authorized_keys
```

Remove only the lines corresponding to the keys you want to revoke:

-   The `ssh-ed25519` key created for this Mac.
-   The `sk-ecdsa-sha2-nistp256@openssh.com` Secure Enclave key.

Do not remove other keys unless you know they are no longer needed. Save
and exit.

If these were the only keys in the file and you want to remove all
public-key access for this Debian account, you can instead run:

``` bash
rm ~/.ssh/authorized_keys
```

This revokes those public keys for that account. It does not uninstall
SSH or delete other users' authorized keys.

### Restore password authentication on Debian

> ==Important step! Do not skip this step.==

Check whether you created the hardening drop-in:

``` bash
ls -l /etc/ssh/sshd_config.d/99-hardening.conf
```

If it exists and was created for this setup, remove it:

``` bash
sudo rm /etc/ssh/sshd_config.d/99-hardening.conf
```

Then inspect the effective SSH settings:

``` bash
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|permitrootlogin|kbdinteractiveauthentication)'
```

If another SSH configuration file explicitly disables password
authentication, edit that file and restore the desired setting. Debian's
default configuration may use `PasswordAuthentication yes`, but the
effective setting depends on all included configuration files.

Validate the configuration:

``` bash
sudo sshd -t
```

No output means the syntax check passed. Reload SSH:

``` bash
sudo systemctl reload ssh
```

Test password login from a **new Mac Terminal window** before closing
your existing session:

``` bash
ssh -o PubkeyAuthentication=no \
    -o PreferredAuthentications=password \
    jomel@192.168.1.178
```

If the test fails, keep your existing session open and inspect the
effective configuration before making further changes.

<br />

## Remove the Mac SSH host configuration

### Update SSH Configuration file

On the Mac:

``` bash
nano ~/.ssh/config
```

Remove only the `Host homeserver` block added for this server. Remove
`SecurityKeyProvider /usr/lib/ssh-keychain.dylib` from `Host *` only if
no other SSH host uses it. Preserve unrelated host entries and settings.

### Remove the Mac public-key and key-handle files

After confirming you no longer need them, remove only the files created
for this setup:

``` bash
rm -f ~/.ssh/id_ecdsa_sk_rk_homeserver_touchid
rm -f ~/.ssh/id_ecdsa_sk_rk_homeserver_touchid.pub
```

If you also want to remove the ordinary Ed25519 key created for this
server, first make sure no other service uses it. Then remove:

``` bash
rm -f ~/.ssh/id_ed25519_homeserver
rm -f ~/.ssh/id_ed25519_homeserver.pub
```

**Warning:** Removing `id_ed25519` permanently deletes that local
private key. Do not run those commands if the key is used for Git
hosting, other servers, or anything else.


### Remove identities from Agent


**This step can be skipped since restarting the client (Mac) will automatically remove identities from the current agent**

Remove identities from the current agent if they are loaded:

``` bash
ssh-add -d ~/.ssh/id_ed25519
```


If the identity remains loaded, restarting the agent or logging out of
macOS will clear the agent's in-memory identities. Do not remove other
agent keys you still use.

### Remove the Secure Enclave identity

Only do this if you want to delete the `homeserver-ssh` identity from
this Mac entirely, and only after removing it from the server and
confirming you have another way to access the server.

Check the available `sc_auth` command syntax on your macOS version
before deleting an identity:

``` bash
sc_auth
```

First, list your identities:

``` bash
sc_auth list-ctk-identities
```

Find the `homeserver-ssh` identity and copy its public key hash.

Then delete that specific identity:
```bash
sc_auth delete-ctk-identity -h 'YOUR_PUBLIC_KEY_HASH'
```

<br />

Do not use `delete-all-ctk-identities`, since that could delete unrelated identities.


Finally, verify the entry was deleted:
```bash
sc_auth list-ctk-identities -t ssh
```


### Remove the server's saved host-key entry from the Mac (optional)

This is not an authentication key and is normally best left in place. If
you specifically want to remove the saved trust record for this server:

``` bash
ssh-keygen -R 192.168.1.178
```

If you connect using a hostname as well, remove that hostname's entry
separately:

``` bash
ssh-keygen -R homeserver
```

This removes the Mac's remembered server host key. The next connection
will ask you to verify and trust the server again.


**Good to know**

`ssh-keygen -R 192.168.1.178` removes all host-key entries (every key type) for that IP from `~/.ssh/known_hosts`. It works even if the entries are hashed.

Beyond the removal, it:

- Creates a backup of the original file as `~/.ssh/known_hosts.old` (a single slot - running the command again overwrites it).
- Reports the line number(s) it removed, e.g. `# Host 192.168.1.178 found: line 5`.
- May tighten file permissions on `known_hosts` to `0600`.

What it does not do: it does not touch your user private keys, `authorized_keys`,` ssh-agent`, or any remote server. It only edits the local trust list

