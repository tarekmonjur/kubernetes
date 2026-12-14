### Tailscale দিয়ে Ubuntu WSL-কে Remote Access (private home server বানানো)

এই পদ্ধতিতে WSL নিজেই Tailscale network-এর একটি device হবে। Port forwarding বা public IP ছাড়াই Mac থেকে Windows এ নিরাপদ private network, Windows OpenSSH Server লাগবে না এবং router-এ কোনো SSH port forward করতে হবে না।

Tailscale ব্যবহার করলে:

- Mac এবং Windows একই private network-এ থাকবে।
- Public IP পরিবর্তন হলেও সমস্যা হবে না।
- Router-এ SSH port public internet-এ expose করতে হবে না।
- বাইরে থেকে private IP বা MagicDNS hostname দিয়ে Windows access করতে পারবে।
- SSH authentication এবং network access policy manage করতে পারবে।

#### Step 1: দুই ডিভাইসেই Tailscale install করে একই account এ login করো।

- Tailscale official website থেকে account তৈরি করো।
- তারপর Mac-এ Tailscale install করে Mac-এ Tailscale app open করে account দিয়ে login করো।
- আমরা Tailscale সরাসরি Ubuntu WSL-এর মধ্যে install করব। তাই Windows-এ Tailscale install করা থাকলে Windows-এর Tailscale বন্ধ রাখো, disconnect বা quit করো।
- Ubuntu WSL-এ systemd চালু (না থাকলে)

  ```bash
  sudo vim /etc/wsl.conf

  [boot]
  systemd=true
  ```

- Ubuntu WSL-এ Tailscale install
  ```bash
  sudo apt update
  sudo apt install curl -y
  curl -fsSL https://tailscale.com/install.sh | sh # Official Installer
  sudo systemctl enable --now tailscaled
  sudo systemctl status tailscaled # Verify
  sudo systemctl status tailscaled --no-pager
  ```

#### Step 2: Ubuntu WSL-কে Tailscale network-এ যুক্ত করো

- একটি authentication URL দেখাবে। সেটি browser-এ open করে তোমার Tailscale account দিয়ে authenticate করো।
  ```bash
  sudo tailscale up --hostname=ubuntu-wsl-home-server --advertise-tags=tag:wsl-server
  ```
- Tailscale IP দেখ, এটি WSL-এর Tailscale IP।
  ```bash
  tailscale status
  tailscale ip -4
  ```
  এখন Tailscale admin console-এর Machines page-এ ubuntu-wsl-home device দেখতে পাবে।

#### Step 5: Ubuntu WSL-এ OpenSSH install ও configure

- OpenSSH install করো

  ```bash
  sudo apt install openssh-server -y
  ```

- Mac-এর public key configure করো:

  ```bash
  mkdir -p ~/.ssh && chmod 700 ~/.ssh
  vim ~/.ssh/authorized_keys # public key set করো
  chmod 600 ~/.ssh/authorized_keys
  ```

- SSH configuration: `sudo vim /etc/ssh/sshd_config.d/00-hardening.conf`

  ```bash
  Port 2222
  PubkeyAuthentication yes
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  PermitRootLogin no
  AuthenticationMethods publickey
  MaxAuthTries 3
  ```

- Enable and Verify:
  ```
  sudo sshd -t
  sudo systemctl enable --now ssh
  sudo systemctl restart ssh
  sudo systemctl status ssh
  sudo ss -tlnp | grep 2222
  ```

#### Step 6: Mac থেকে SSH connection

- Mac-এ:
  ```bash
  tailscale status  # ubuntu-wsl-home-server দেখা যাবে
  ssh -p 2222 your_ubuntu_username@ubuntu-wsl-home-server
  ```
- Mac-এর SSH config-এ alias `vim ~/.ssh/config`
  ```
  Host wsl-server
    HostName ubuntu-wsl-home-server
    User your_ubuntu_username
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_wsl
    IdentitiesOnly yes
    ForwardAgent no
  ```
- Then

  ```
  ssh wsl-server
  ```

- Password login test: fail - expected

  ```
  ssh -p 2222 \
  -o PreferredAuthentications=password \
  -o PubkeyAuthentication=no \
  your_ubuntu_username@ubuntu-wsl-home
  ```

- Alternative - Tailscale SSH: OpenSSH ও key ছাড়াই Access
  ```
  sudo tailscale up --ssh
  ```

#### Step 7: Windows restart হলে Tailscale ও SSH automatically চালু রাখা

- WSL চালু হলে services automatically start করো
  ```bash
  sudo systemctl enable tailscaled
  sudo systemctl enable ssh
  ```
- Windows boot এ task দিয়ে WSL auto-start, ডিস্ট্রোর নাম `wsl -l -v` দিয়ে দেখে `Ubuntu`-র জায়গায় বসান।
  - পাসওয়ার্ড ছাড়া (S4U)

    ```powershell
    $action = New-ScheduledTaskAction `
      -Execute "wsl.exe" `
      -Argument "-d Ubuntu -u root -e sleep infinity --exec /usr/bin/systemctl start ssh tailscaled"

    $trigger = New-ScheduledTaskTrigger -AtStartup

    $principal = New-ScheduledTaskPrincipal `
      -UserId "$env:USERDOMAIN\$env:USERNAME" `
      -LogonType S4U `
      -RunLevel Highest

    Register-ScheduledTask `
      -TaskName "Start-Ubuntu-WSL-Server" `
      -Action $action `
      -Trigger $trigger `
      -Principal $principal
    ```

  - পাসওয়ার্ড দিয়ে

    ```powershell
    $action = New-ScheduledTaskAction `
      -Execute "wsl.exe" `
      -Argument "-d Ubuntu -u root -e sleep infinity --exec /usr/bin/systemctl start ssh tailscaled"

    $trigger = New-ScheduledTaskTrigger -AtStartup

    $credential = Get-Credential -UserName (whoami)

    Register-ScheduledTask `
      -TaskName "Start-Ubuntu-WSL-Server" `
      -Action $action `
      -Trigger $trigger `
      -User $credential.UserName `
      -Password $credential.GetNetworkCredential().Password `
      -RunLevel Highest
    ```

- Task verify:
  ```powershell
  Get-ScheduledTask -TaskName "Start-Ubuntu-WSL-Server"
  ```
- Task test:

  ```powershell
  Start-ScheduledTask -TaskName "Start-Ubuntu-WSL-Server"
  ```

#### Step 8: (Optional) Tailscale access control secure করো

Tailscale network-এ কোনো device যুক্ত হলেই তার access সবসময় সীমাবদ্ধ হয়ে যায় না। Default access policy-তে একই tailnet-এর devices-এর মধ্যে traffic allow থাকতে পারে। Tailscale Admin Console-এর Access Controls-এ policy restrict করো।
Admin console → Access controls-এ শুধু নিজের ডিভাইস থেকে `ubuntu-wsl-home-server:22` allow করুন, বাকিদের block করুন। এটা বাড়তি সিকিউরিটি লেয়ার।

উদাহরণ হিসেবে, শুধু তোমার account-এর device-গুলোকে এই WSL server-এর SSH port-এ access দিতে চাইলে:

```
{
  "tagOwners": {
		"tag:wsl-server": ["autogroup:admin"],
	},
  "grants": [
    {
      "src": ["your-account@example.com"],
      "dst": ["tag:wsl-server"],
      "ip": ["tcp:2222"]
    }
  ]
}
```

এখানে your-account@example.com-এর জায়গায় তোমার Tailscale account email বসাবে।

#### Step 9: (Optional) WSL Firewall (ufw): শুধু Tailscale interface থেকে SSH

এর মানে LAN/WiFi থেকে সরাসরি আর ঢোকা যাবে না, শুধু tailnet থেকে আসবে।

```
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

#### Step 10: Rollback / Safe State

- Tailscale connection বন্ধ করো:
  ```
  sudo tailscale down
  sudo tailscale up --hostname=ubuntu-wsl-home-server --advertise-tags= --reset
  sudo tailscale logout
  ```
- Tailscale and SSH Service বন্ধ করো:
  ```
  sudo systemctl disable --now ssh
  sudo systemctl disable --now tailscaled
  ```
- Package remove করো:
  ```
  sudo apt remove --purge tailscale -y
  sudo apt remove openssh-server -y
  ```
- SSH Key and Config remove করো:
  ```
  sudo rm ~/.ssh/authorized_keys
  sudo rm /etc/ssh/sshd_config.d/99-hardening.conf
  ```
- Task Scheduler থেকে Start-Ubuntu-WSL-Server task delete করবে।
  ```powershell
  Unregister-ScheduledTask -TaskName "Start-Ubuntu-WSL-Server" -Confirm:$false
  ```
- Admin console-এ ubuntu-wsl-home-server মেশিনটা Delete করো
