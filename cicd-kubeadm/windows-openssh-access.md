### Windows OpenSSH Server দিয়ে Windows-এ login, তারপর WSL access

#### Step 1: Windows OpenSSH Server install

- Windows PowerShell Run as Administrator করে: OpenSSH Server ইনস্টল করা আছে কি না চেক করতে

  ```powershell
  Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Server*'
  ```

- যদি NotPresent দেখায়:

  ```powershell
  Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
  ```

- SSH Server চালু করো এবং Windows রিস্টার্ট হলেও যেন অটোমেটিক চালু হয় তা সেট করো

  ```powershell
  Start-Service sshd
  Set-Service -Name sshd -StartupType Automatic
  ```

- Verify, Running দেখাবে:

  ```powershell
  Get-Service sshd

  Get-NetTCPConnection -LocalPort 22 -State Listen

  netstat -ano | findstr :22

  Get-NetFirewallRule -Name *ssh* | Select-Object Name, Enabled, Direction, Action
  ```

#### Step 2: Windows-এ Public Key configure করো

If your Windows account is Administrator (Administrator PowerShell):

```powershell
code $env:ProgramData\ssh\administrators_authorized_keys
```

Then Windows OpenSSH-এর administrator account-এর জন্য ACL

```powershell
icacls "$env:ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"
```

If you Windows account is standard Non-Admin (PowerShell):

```powershell
mkdir C:\Users\<WIN_USER>\.ssh -Force

notepad "$env:USERPROFILE\.ssh\authorized_keys"
or
code $env:Users\<WIN_USER>\.ssh\authorized_keys
or
Add-Content -Path C:\Users\<WIN_USER>\.ssh\authorized_keys -Value "<PUB_KEY>"
```

#### Step 3: Password authentication বন্ধ করো

- Administrator PowerShell:

  ```powershell
  notepad C:\ProgramData\ssh\sshd_config
  ```

- Add Settings:

  ```vim
  PubkeyAuthentication yes
  PasswordAuthentication no
  PermitEmptyPasswords no
  AuthenticationMethods publickey
  MaxAuthTries 6
  ```

- ফাইলের শেষে থাকা নিচের ২ লাইন non-admin ইউজারের ক্ষেত্রে comment out (#) করুন, না হলে key কাজ করবে না। Admin ইউজার হলে এগুলো uncomment অবস্থায় রাখুন:

  ```
  #Match Group administrators
  #       AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
  ```

- Check Configure:

  ```powershell
  sshd -t # কোনো error না দিলে OK
  Restart-Service sshd
  ```

#### Step 4: Windows Firewall configure and WSL চালানোর permission যাচাই

- Check existing rules:

  ```powershell
  Get-NetFirewallRule -Name *ssh*
  Get-NetFirewallRule -Name *OpenSSH-SSH-Server-In-TCP*
  Get-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" | Get-NetFirewallPortFilter
  Get-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" | Get-NetFirewallAddressFilter
  Get-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" | Format-Table Name, Enabled, Profile, Action, LocalAddress, RemoteAddress
  ```

- Rule for access within local Wi-Fi network

  ```powershell
  New-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" -DisplayName "OpenSSH Server (Local WiFi Only)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -RemoteAddress LocalSubnet -Profile Private
  ```

- Rule for access from any Wi-Fi network

  ```powershell
  New-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" -DisplayName "OpenSSH Server (Anywhere Access)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 -Profile Any
  ```

- Append rule

  ```powershell
  Set-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" -RemoteAddress Any
  ```

- Windows-এর ওই account দিয়ে, Ubuntu terminal open হলে ঠিক আছে।

  ```bash
  wsl -l -v
  wsl -d Ubuntu
  ```

- Mac থেকে SSH command

  ```bash
  ssh -t <WIN_USER>@<WIN_IP> wsl
  ssh -i ~/.ssh/id_ed25519_wsl -t <WIN_USER>@<WIN_IP> wsl
  ssh -o PubkeyAuthentication=no <WIN_USER>@<WIN_IP> # "Permission denied (publickey)" আসা উচিত
  ```

- Windows-এর default SSH shell PowerShell, SSH login-এর পর Windows PowerShell পাবে, সেখান থেকে WSL command চালাতে

  ```powershell
  # check current ssh shell
  Get-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -ErrorAction SilentlyContinue

  # Add default shell
  New-ItemProperty `
    -Path "HKLM:\SOFTWARE\OpenSSH" `
    -Name DefaultShell `
    -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" `
    -PropertyType String `
    -Force

  # Revert custom shell
  Remove-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -ErrorAction SilentlyContinue

  ```

#### Step 5: SSH Host Alias Setup, DDNS configure or Windows-এ static IP সেট

- MAC terminal

  ```bash
  vim ~/.ssh/config
  ```

- Add ssh host alias and just use `ssh win-wsl`

  ```bash
  Host win-wsl
    HostName <WIN_IP>
    User <WIN_USER>
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_wsl
    IdentitiesOnly yes
    RequestTTY yes
    RemoteCommand wsl
  ```

- Password authentication বন্ধ আছে কি না যাচাই করতে:

  ```bash
  ssh -o PreferredAuthentications=password \
      -o PubkeyAuthentication=no \
      win-wsl
  ```

#### Step 6: Revert / Cleanup (Admim PowerShell)

- SSH service বন্ধ করো:

  ```powershell
  Stop-Service sshd
  Set-Service sshd -StartupType Disabled
  ```

- Firewall disable করতে:

  ```powershell
  Remove-NetFirewallRule -Name "OpenSSH-SSH-Server-In-TCP" -ErrorAction SilentlyContinue
  ```

- OpenSSH Server uninstall করতে চাইলে:

  ```powershell
  Remove-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
  ```

- Public key remove করতে:

  ```powershell
  Remove-Item "$env:USERPROFILE\.ssh\authorized_keys"
  Remove-Item "C:\ProgramData\ssh\administrators_authorized_keys" -ErrorAction SilentlyContinue
  ```
