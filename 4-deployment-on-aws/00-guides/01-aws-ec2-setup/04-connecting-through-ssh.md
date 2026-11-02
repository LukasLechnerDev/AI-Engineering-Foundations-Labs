# Connecting to the instance through SSH

We have chosen an AMI and instance type and saved our private key. After finishing the launch,
we can use SSH to open a terminal on our new Linux computer in AWS.

## Finish launching the instance

In the EC2 launch form, review the remaining settings:

1. Under **Network settings**, use the default VPC and a default public subnet
2. Enable **Auto-assign public IP** so your computer can reach the instance over the internet
3. Create a security group named `ai-job-workflow-ec2-sg` with the description
   `Security group for the Job Agent EC2 instance`
4. Allow inbound **SSH**, TCP port **22**, with the source set to **My IP**
5. Leave HTTP and HTTPS inbound access disabled; our job agent is not a web server
6. Under **Configure storage**, keep the Amazon Linux AMI's default root volume size and use
   **gp3**, a general purpose SSD volume. Enable encryption for the volume
7. Keep the other advanced settings at their defaults, review the summary, and launch **one** instance
8. Open **EC2 → Instances** and wait for the instance to be running and its status checks to pass

A **VPC** is a virtual network; a **subnet** is a smaller address range within it. A **security
group** acts as a firewall. Our instance needs inbound SSH for administration and outbound internet
access to install software and call APIs. A newly created security group allows outbound traffic
by default, which we keep for this setup.

The root **EBS volume** is the instance's persistent virtual disk. Stopping the instance preserves
it; terminating the instance normally deletes the root volume. Storage and public IPv4 addresses
have their own charges, separate from compute.

If your public IP changes or you switch networks, update the SSH rule's source to your current
IP. You do not need to open SSH to everyone to fix this.

## Get the connection details

1. Select your instance in **EC2 → Instances**
2. Choose **Connect → SSH client**
3. Find its **Public IPv4 DNS** name and the example SSH command

We use **OpenSSH** from Terminal on macOS/Linux or PowerShell on Windows. Run `ssh -V` locally to
check that the client is installed. On Windows, install the **OpenSSH Client** optional feature
if the command is unavailable.

## Connect from your computer

Run this in your **local terminal**, replacing `YOUR_PUBLIC_DNS` with the instance's public DNS
name. The same command works in macOS/Linux terminals and Windows PowerShell:

```bash
ssh -i ~/.ssh/job-agent-ec2.pem ec2-user@YOUR_PUBLIC_DNS
```

- `ssh` starts the SSH client
- `-i` selects the private key file to use
- `ec2-user` is the default Linux username for Amazon Linux; Ubuntu uses `ubuntu`
- `@` separates the username from the server address

This Linux username is separate from your AWS IAM user. If your key is stored elsewhere, replace
its path; put paths containing spaces in double quotes.

## Confirm the server's identity

On the first connection, SSH asks whether you trust the server's **host key**. This identifies the
server, whereas your private key proves your identity to the server.

In the EC2 console, select the instance and choose **Actions → Monitor and troubleshoot → Get
system log**. Find `BEGIN SSH HOST KEY FINGERPRINTS` and compare the fingerprint for the key type
shown by SSH. If it matches, enter `yes` in your terminal.

SSH saves the server's identity in `~/.ssh/known_hosts` so it can recognize it on future connections.
If the fingerprints differ, check the instance and address before continuing.

## Explore the remote machine

After connecting, you should see the Amazon Linux welcome message and a prompt similar to:

```text
[ec2-user@ip-172-31-36-57 ~]$
```

The prompt shows the remote username, hostname, and current directory. Commands now run **on the
EC2 instance**, even though you type them in a terminal window on your own computer.

Try these commands individually:

| Command | What it shows |
| --- | --- |
| `whoami` | Current Linux user |
| `hostname` | Machine's hostname |
| `pwd` | Current working directory |
| `ls` | Files in the current directory |
| `cat /etc/os-release` | Linux distribution and version |
| `nproc` | Number of available CPU processing units |
| `free -h` | Memory usage in readable units |
| `df -h` | Filesystem sizes and available disk space |

Run `exit` to close the SSH connection and return to your local shell. Closing the connection
does not stop the EC2 instance or its compute charges.

## Optional: add an SSH shortcut

On your **own computer**, open or create `~/.ssh/config` (`$HOME/.ssh/config` on Windows).
Add the following block, preserving any existing entries. On Windows, make sure the filename is
`config`, without a `.txt` extension.

```sshconfig
Host job-agent
    HostName YOUR_PUBLIC_DNS
    User ec2-user
    IdentityFile ~/.ssh/job-agent-ec2.pem
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

Replace `YOUR_PUBLIC_DNS` as before. `Host` defines the shortcut, and the next three lines store
the connection details. `IdentitiesOnly` limits authentication to the configured identity.
The last two lines send a check after 60 seconds without server data and disconnect after three
unanswered checks. These checks can help keep idle connections alive.

You can now connect with:

```bash
ssh job-agent
```

Stopping and starting an instance normally changes its automatically assigned public IPv4 address
and public DNS name. Check the current address and update `HostName` when that happens.

## If the connection fails

- **Connection timed out:** check that the instance is running, has a public address, and allows
  SSH from your current IP. Your local network must also allow outbound SSH
- **Permission denied (publickey):** check the username and that the private key matches the key
  pair selected when the instance was launched
- **Unprotected private key file:** restrict the key's permissions as described in the
  [key pair guide](03-setting-up-an-ssh-key-pair.md)

We can now install the tools and run the job agent on our EC2 instance.

## More information

- [Launching an EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [Connecting with an SSH client](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
- [Verifying the instance fingerprint](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html#connection-prereqs-fingerprint)
- [Troubleshooting SSH connections](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html)
- [OpenSSH client configuration](https://man.openbsd.org/ssh_config)
