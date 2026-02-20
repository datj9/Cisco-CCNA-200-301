# 4.7 SSH & Telnet

## Telnet

- Unencrypted, plaintext — **never use in production**
- Port: **TCP 23**
- Legacy management access

## SSH (Secure Shell)

- Encrypted management access
- Port: **TCP 22**
- SSH v2 preferred over v1

## SSH Configuration (required steps)

```bash
! 1. Set hostname (required for certificate)
hostname SW1

! 2. Set domain name (required for key generation)
ip domain-name company.local

! 3. Generate RSA keys (minimum 1024, recommend 2048)
crypto key generate rsa modulus 2048

! 4. Create local user account
username admin privilege 15 secret StrongPassword123!

! 5. Configure VTY lines for SSH
line vty 0 15
 transport input ssh      ! only allow SSH (no telnet)
 login local              ! use local database
 exec-timeout 10 0        ! disconnect after 10 min idle

! Optional: Set SSH version 2 only
ip ssh version 2

! Optional: Set SSH timeout and retries
ip ssh time-out 60
ip ssh authentication-retries 3
```

## Telnet Configuration (if required)

```bash
line vty 0 15
 transport input telnet   ! or: transport input all (ssh + telnet)
 password cisco
 login
 exec-timeout 5 0
```

## Privilege Levels

| Level | Description |
|-------|-------------|
| 0 | Minimal (disable, enable, exit, help, logout) |
| 1 | User EXEC (show commands, ping) |
| 2–14 | Custom levels |
| 15 | Privileged EXEC (all commands) |

```bash
! Assign privilege 15 to user
username admin privilege 15 secret Password123

! Set enable password
enable secret StrongEnablePassword

! Set enable for specific level
enable password level 5 Level5Password
```

## Verification

```bash
show ip ssh
show ssh
show users
show line vty 0
```

### show ip ssh Output
```
SSH Enabled - version 2.0
Authentication timeout: 60 secs; Authentication retries: 3
```

## Console Access

```bash
line console 0
 password cisco
 login
 exec-timeout 10 0
 logging synchronous   ! prevents log messages from interrupting typing
```

## Password Encryption

```bash
! Encrypt all plaintext passwords in config
service password-encryption    ! uses Type 7 (weak, easily reversed)

! Always use 'secret' instead of 'password' for strong hashing (MD5/SHA)
enable secret StrongPassword   ! Type 5 MD5 or Type 8/9 SHA
```
