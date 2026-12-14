### Windows OpenSSH ছাড়াই সরাসরি WSL OpenSSH

`Client → Windows IP:2222 → WSL sshd`
এখানে Windows OpenSSH Server থাকবে না। Mac সরাসরি Ubuntu WSL-এর SSH Server-এ connect করবে।

#### Step 1: WSL এ systemd চালু

- Ubuntu WSL Terminal:
  ```bash
  systemctl is-system-running
  ```
- systemd চালু না থাকলে, Open wsl.conf
  ```bash
  sudo vim /etc/wsl.conf
  ```
- Write
  ```vim
  [boot]
  systemd=true
  ```
- Windows PowerShell
  ```powershell
  wsl --shutdown
  ```

#### Step 2: WSL OpenSSH install

- Ubuntu:
  ```bash
  sudo apt update
  sudo apt install openssh-server -y
  ```
- Status and Enable:
  ```bash
  sudo systemctl enable ssh
  sudo systemctl start ssh
  ```

#### Step 3: SSH key configure (WSL)

- Ubuntu:

  ```bash
  mkdir -p ~/.ssh && chmod 700 ~/.ssh

  echo "<PUB_KEY>" >> ~/.ssh/authorized_keys
  # or
  vim ~/.ssh/authorized_keys
  ```

- Mac-এর id_ed25519.pub-এর content paste করো।
  ```bash
  chmod 600 ~/.ssh/authorized_keys
  ```
- Verify: public key-এর line থাকবে
  ```bash
  cat ~/.ssh/authorized_keys
  ```

#### Step 4: WSL SSH Server configure

- SSHD Config
  ```bash
  sudo vim /etc/ssh/sshd_config.d/00-hardening.conf
  ```
- Settings Configure (WSL)
  ```vim
  Port 2222
  PubkeyAuthentication yes
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  PermitRootLogin no
  PermitEmptyPasswords no
  AuthenticationMethods publickey
  MaxAuthTries 6
  ```
- Config Check and Restart
  ```bash
  sudo sshd -t
  sudo systemctl restart ssh
  ```
- Port Listening: `0.0.0.0:2222` অথবা `*:2222` দেখা গেলে IPv4 connections-এর জন্য listen করছে
  ```bash
  sudo ss -tlnp | grep 2222
  ```
- Ubuntu 24.04-এ ssh.socket Port সেটিং ইগনোর করে, তাই:

  ```bash
  sudo systemctl disable --now ssh.socket
  sudo systemctl enable --now ssh
  ```

- Ubuntu থেকে Verify:
  ```bash
  sudo systemctl status ssh
  sudo ss -tlnp | grep 2222
  ```

#### Step 5: WSL Mirrored Networking enable (Windows)

WSL2 ডিফল্টভাবে NAT মোডে থাকে, তাই রিস্টার্টে IP বদলায়। সমাধান mirrored networking mode এ WSL Windows-এর network interface mirror করে । তখন WSL Windows-এর IP-ই ব্যবহার করে।

- Windows PowerShell: Open wsconfig

  ```powershell
  notepad "$env:USERPROFILE\.wslconfig"
  # or
  code C:\Users\<WIN_USER>\.wslconfig
  ```

- Config:

  ```powershell
  [wsl2]
  networkingMode=mirrored
  ```

- Save করে Restart:
  ```powershell
  wsl --shutdown
  ```
- Verify: Ubuntu
  ```bash
  ip addr
  ```

### Step 6: Windows Hyper-V Firewall-এ WSL SSH port allow করো

Mirrored mode-এ WSL-এর জন্য Hyper-V Firewall Default ভাবে inbound block করে, তাই rule লাগবে।

- Windows PowerShell Run as Administrator: WSL-এর VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}'

  ```powershell
  Get-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}'
  ```

- Rule set করো

  ```powershell
  New-NetFirewallHyperVRule `
    -Name "WSL-SSH-2222" `
    -DisplayName "WSL SSH 2222" `
    -Enabled True `
    -Direction Inbound `
    -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' `
    -Protocol TCP `
    -LocalPorts 2222 `
    -Action Allow


  New-NetFirewallRule `
    -Name "WSL-SSH-2222-Host" `
    -DisplayName "WSL SSH 2222 (host)" `
    -Enabled True `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 2222 `
    -Action Allow `
    -Profile Any `
    -RemoteAddress LocalSubnet
  ```

- See rule:
  ```powershell
  Get-NetFirewallHyperVRule -Name 'WSL-SSH-2222'
  Get-NetFirewallRule -Name 'WSL-SSH-2222-Host'
  ```

#### Step 7: Mac SSH Host Alias Setup and Verify

- Client থেকে Verify:

  ```bash
  ssh -p 2222 -i ~/.ssh/id_ed25519_wsl <WSL_USER>@<WIN_IP>
  ssh -p 2222 -o PubkeyAuthentication=no <WSL_USER>@<WIN_IP>   # Permission denied (publickey)
  ```

- Open SSH config:

  ```bash
  vim ~/.ssh/config
  ```

- Add ssh host alias

  ```vim
  Host win-wsl
    HostName <WIN_IP>
    User <WIN_USER>
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_wsl
    IdentitiesOnly yes
    RequestTTY yes
    RemoteCommand wsl
  ```

- Verify:

  ```bash
  ssh win-wsl
  ```

- Password authentication বন্ধ আছে কি না যাচাই করতে:

  ```
  ssh -o PreferredAuthentications=password \
      -o PubkeyAuthentication=no \
      win-wsl
  ```

#### Step 8: Windows restart হলে WSL automatically start করানো

WSL নিজে থেকে স্টার্ট হয় না, তাই Windows বুটে একটা task দিয়ে WSL চালু রাখতে হবে:

- Windows PowerShell:

  ```powershell
  $action = New-ScheduledTaskAction `
  -Execute "wsl.exe" `
  -Argument "-d Ubuntu -u root -e sleep infinity --exec /usr/bin/systemctl start ssh"

  $trigger = New-ScheduledTaskTrigger -AtStartup

  $principal = New-ScheduledTaskPrincipal `
    -UserId "$env:USERDOMAIN\$env:USERNAME" `
    -LogonType S4U `
    -RunLevel Highest

  Register-ScheduledTask `
    -TaskName "Start-Ubuntu-WSL-SSH" `
    -Action $action `
    -Trigger $trigger `
    -Principal $principal
  ```

- Task verify:
  ```powershell
  Get-ScheduledTask -TaskName "Start-Ubuntu-WSL-SSH"
  ```
- Task test:

  ```powershell
  Start-ScheduledTask -TaskName "Start-Ubuntu-WSL-SSH"
  ```

  ```powershell
  wsl -d Ubuntu --exec systemctl status ssh
  ```

#### Step 9: Rollback / Safe State

Windows Administrator PowerShell:

- Firewall rule remove:
  ```powershell
  Remove-NetFirewallHyperVRule -Name "WSL-SSH-2222"
  Remove-NetFirewallRule -Name "WSL-SSH-2222-Host"
  ```
- Task Scheduler task remove:
  ````powershell
  Unregister-ScheduledTask -TaskName "Start-Ubuntu-WSL-SSH" -Confirm:$false
  ```powershell
  ````
- `C:\Users\<WIN_USER>\.wslconfig` remove `networkingMode`

Ubuntu-তে SSH service বন্ধ:

- SSH disable:

  ```bash
  sudo systemctl disable --now ssh
  ```

- SSH package remove:

  ```bash
  sudo apt remove --purge openssh-server -y
  ```

- Public key remove:

  ```bash
  rm ~/.ssh/authorized_keys
  ```

- Restart:
  ```
  wsl --shutdown
  ```
