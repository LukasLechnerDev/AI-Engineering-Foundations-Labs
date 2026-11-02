# Setting up an SSH key pair

We need a way to log in to our EC2 instance from our own computer. **SSH**, short for **Secure
Shell**, provides an encrypted terminal connection. A key pair lets us prove that we are allowed
to connect.

## Public and private keys

A key pair contains two related keys:

- The **public key** is installed on the instance when it launches
- The **private key** stays on your computer and is used by your SSH client to authenticate

Treat the private key like a password. Keep it outside the course repository, do not share it,
and do not upload it to the instance. We use a dedicated key pair for this course instance.

## Create the key pair

In the EC2 launch form:

1. Under **Key pair (login)**, choose **Create new key pair**
2. Enter `job-agent-ec2` as the name
3. Choose **ED25519** as the key pair type
4. Choose **.pem** as the private key file format for OpenSSH
5. Choose **Create key pair** and save the downloaded `job-agent-ec2.pem` file
6. Make sure the new key pair is selected in the launch form

ED25519 works with our Linux instance even if your own computer runs Windows. The file you
download is the **private key**, not the whole key pair. AWS only offers this download once.

## Store the private key on your computer

Run these commands **locally**, not on EC2. The `.ssh` folder in your home directory is the usual
place for SSH keys. Adjust the filename or Downloads path if your browser saved it elsewhere.

### macOS or Linux

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
mv ~/Downloads/job-agent-ec2.pem ~/.ssh/job-agent-ec2.pem
chmod 400 ~/.ssh/job-agent-ec2.pem
```

`mkdir -p` creates the directory if needed, and `mv` moves the file. `~` means your home directory.
`chmod 700` restricts the directory to its owner; `chmod 400` makes the key readable only by its
owner. SSH may refuse to use a private key that other users can read.

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path "$HOME/.ssh"
Move-Item -Path "$HOME/Downloads/job-agent-ec2.pem" -Destination "$HOME/.ssh/job-agent-ec2.pem"
```

`$HOME` means your Windows user directory. These commands create the `.ssh` folder if needed and
move the downloaded key into it. Use PowerShell for the Windows commands in these guides.

Windows uses different file permissions from Linux. Restrict access through File Explorer:

1. Right-click `job-agent-ec2.pem` and open **Properties → Security → Advanced**
2. Choose **Disable inheritance**, converting inherited permissions into explicit permissions
3. Keep your own Windows account with Read permission and remove access for other accounts
4. Apply the changes

Inheritance means receiving permissions from the parent folder. Disabling it lets you restrict
access to this particular file. `chmod` is not used in Windows PowerShell.

The key is now ready. Finish the launch settings and connect using the
[SSH connection guide](04-connecting-through-ssh.md).

## More information

- [EC2 key pairs](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html)
- [Creating a key pair](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html)
- [Private key permissions on macOS, Linux, and Windows](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html#connection-prereqs-private-key)
