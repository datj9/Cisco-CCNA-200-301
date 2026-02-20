# 4.8 TFTP & FTP

## TFTP (Trivial File Transfer Protocol)

- **Port: UDP 69**
- Simple, lightweight, no authentication
- Used for: IOS transfers, configuration backups, boot files
- No directory listing or file deletion

### IOS File Management with TFTP

```bash
! Copy running config to TFTP server
copy running-config tftp:
 Address or name of remote host? 10.0.0.200
 Destination filename? router1-config

! Restore config from TFTP
copy tftp: running-config

! Upgrade IOS via TFTP
copy tftp: flash:
 Address or name of remote host? 10.0.0.200
 Source filename? c2900-universalk9-mz.SPA.157-3.M5.bin
 Destination filename? c2900-universalk9-mz.SPA.157-3.M5.bin
```

## FTP (File Transfer Protocol)

- **Port: TCP 20 (data), TCP 21 (control)**
- Requires authentication (username/password)
- More features than TFTP (directories, delete, etc.)
- **FTP Active mode**: server initiates data connection back to client
- **FTP Passive mode (PASV)**: client initiates both connections (firewall friendly)

### FTP Configuration on Cisco

```bash
! Set FTP credentials
ip ftp username admin
ip ftp password MyFTPPassword

! Copy IOS to/from FTP
copy ftp: flash:
 Address of FTP server? 10.0.0.200
 Source filename? new-ios.bin

copy flash: ftp:
 Address of FTP server? 10.0.0.200
 Destination filename? router-backup.bin
```

## SFTP / SCP

- **SFTP**: FTP over SSH (port 22) — encrypted
- **SCP**: Secure Copy Protocol (also port 22) — encrypted file transfer

```bash
! Copy to SCP server (requires SSH configured)
copy running-config scp:
```

## Comparison

| Protocol | Port | Transport | Auth | Encryption |
|----------|------|-----------|------|------------|
| TFTP | 69 | UDP | No | No |
| FTP | 20/21 | TCP | Yes | No |
| SFTP | 22 | TCP | Yes | Yes |
| SCP | 22 | TCP | Yes | Yes |

## IOS File System

```bash
! View file system
show file systems

! View flash contents
dir flash:
dir flash:/

! Show current boot image
show boot
show version | include System image

! Set boot image
boot system flash:c2900-universalk9-mz.bin

! Delete file
delete flash:old-ios.bin
```
