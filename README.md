# Ansible

# SOP: Setting Up Ansible for the First Time

## What is Ansible? (The "What, Why, and How")

* **What it is:** Ansible is a "Configuration Management" tool. Think of it as a remote control for hundreds of computers at once.
* **Why use it:** Instead of logging into 10 different servers to install an update manually, you type one command on your main computer, and Ansible does it for everyone instantly. This is faster and prevents human mistakes.
* **How it works:** Ansible is **"Agentless."** This means you don't need to install any special Ansible software on the "Worker" computers. It simply "pushes" instructions from your **Control Node** to the **Workers** using a secure connection called SSH.

---

**Goal:** This guide helps you set up Ansible to control one or more "Worker" computers from your main "Control" computer.

**What You Need:**
* A computer to act as the **Control Node** (where you type the commands).
* One or more computers to act as **Worker Nodes** (the ones you want to manage).
* **Ubuntu** installed on all computers.
* **Python** installed (usually comes with Ubuntu).

---

## The Steps

### 1. Install Ansible on the Control Node
> **Note:** You only need to install Ansible on the "Control" computer.

1.  Open your terminal.
2.  Type **sudo apt update** and press **Enter**.
3.  Type **sudo apt install ansible -y** and press **Enter**. 
    * *(If this fails, type **sudo apt install python3-pip -y** then **pip install ansible**)*.
4.  To verify it worked, type **ansible --version**.

### 2. Create Security Keys (SSH Keys)
> **Tip:** This creates a "digital handshake" so your computers can talk without typing a password every time.

1.  On the Control Node, type **ssh-keygen** and press **Enter**.
2.  Press **Enter** three times (do not type anything for the passphrase).
3.  This creates a **Public Key** (the lock) and a **Private Key** (the key).

### 3. Share the Key with the Worker Node
1.  Type **cat ~/.ssh/id_rsa.pub** and press **Enter**.
2.  **Highlight and copy** the long string of text that starts with `ssh-rsa`.
3.  Log into your **Worker Node**.
4.  Type **vim ~/.ssh/authorized_keys** and press **Enter**.
5.  Press the **i** key to start typing.
6.  **Paste** your key on a new line.
7.  Press **Esc**, then type **:wq** and press **Enter** to save and exit.

### 4. Test the Connection
1.  Go back to your **Control Node**.
2.  Type **ssh ubuntu@<Your-Worker-IP>** (Replace with your actual Worker IP).
3.  If it logs in without a password, type **exit** to return.

### 5. Create Your Inventory (The Host File)
1.  On the Control Node, type **vim hosts.ini** and press **Enter**.
2.  Press the **i** key to start typing.
3.  Copy and paste this exactly (replace the IP with your worker's IP):
```ini
[servers]
worker1 ansible_host=100.54.65.109

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa

Press Esc, then type :wq and press Enter to save the file and exit the editor.

6. The Final Test (The "Ping")
Type: ansible -i hosts.ini servers -m ping

Press Enter.

If you see "ping": "pong" in green text, you have successfully set up Ansible!```
