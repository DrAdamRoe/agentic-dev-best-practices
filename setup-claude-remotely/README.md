# Run Claude Code on a Cloud VM (Google Cloud + GitHub + VS Code)

This guide shows how to run [Claude Code](https://code.claude.com/docs/en/setup) on a small virtual machine (VM) in Google Cloud. Claude works on the VM and pushes its changes to one private GitHub repository. You review the changes from your own computer in VS Code.

**Why do this?**

- Claude keeps working after you close your laptop, because the session lives on the VM. This works because of **tmux**, a tool that keeps a terminal session alive on the VM even after you disconnect (set up in step 2).
- **You can run Claude in [auto mode](https://code.claude.com/docs/en/permission-modes)**, where it handles its own permission prompts instead of stopping to ask you before every step, so it can work through long tasks unattended.
- Claude can only reach the one repository you give it access to.
- You review the changes before you run anything on your own machine.

---

## What you need

- **A Google Cloud account.** You use it to create the VM.
- **Student credits on Google Cloud.** See the class notes for the link.
- **A GitHub account.** It hosts the private repository that Claude writes to.
- **VS Code on your own computer.** You use it to look at the code on the VM.
- **A Claude Code subscription.** Claude Pro is enough.

---

## Overview

1. [Create the VM on Google Cloud](#1-create-the-vm-on-google-cloud)
2. [Prepare the VM and install Claude Code](#2-prepare-the-vm-and-install-claude-code)
3. [Give the VM access to your GitHub repository](#3-give-the-vm-access-to-your-github-repository)
4. [Browse the VM's code from VS Code on your computer](#4-browse-the-vms-code-from-vs-code-on-your-computer)

After the setup, see [How to use this after step 4](#how-to-use-this-after-step-4) for the everyday routine.

---

## 1. Create the VM on Google Cloud

1. In the [Google Cloud Console](https://console.cloud.google.com), create a **new project**.
2. Create a new VM with these settings:
   - **Machine type:** E2 with 4 GB of memory
   - **Operating system:** Debian
3. Connect to the VM with **SSH from the browser**. This is the easiest option for the first setup.

---

## 2. Prepare the VM and install Claude Code

Run these commands in the VM's terminal.

**Update the system and install the tools you need.** `git` is for the repository. `tmux` keeps your session alive when you disconnect.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git tmux
```

**Install Claude Code:**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Add Claude to your PATH**, as Claude's installer instructions suggest:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

**Create a working folder and go into it.** The name is up to you. This guide uses `code`, but `code2`, `projects` or anything else works too. Just use the same name wherever the guide says `~/code`.

```bash
mkdir code && cd code
```

**Start a tmux session.** It keeps running after you close the SSH window. Pick any name you like.

```bash
tmux new -s agent-working-hard
```

**Start Claude and sign in:**

```bash
claude
```

Follow the sign-in steps on screen. When it works, you will see the Claude Code welcome screen:

![Claude Code welcome screen on the VM](claude-first-start.png)

Press **Ctrl+D** to quit Claude and return to the normal terminal (bash).

> **tmux basics**
> - Leave the session running in the background: press `Ctrl+B`, then `D`.
> - Come back to it later: `tmux attach -t agent-working-hard`.

---

## 3. Give the VM access to your GitHub repository

**Goal:** the VM (and so Claude) can read and write to **one private repository** and nothing else.

Running `git clone <repo-url>` over HTTPS will not work for a private repository. If it works, the repository is public and you can read it but not commit to it. The fix is a **deploy key**: an SSH key that belongs to a single repository.

### 3.1 Create an SSH key on the VM

Follow GitHub's guide to [generate a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux).

### 3.2 Show the public key

After generating a key, add the public key as a "deploy key" on GitHub. Full instructions [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux).

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the whole output. It starts with `ssh-ed25519`.

> ⚠️ **Never share the private key.** That is the file *without* `.pub`. Only the `.pub` file goes to GitHub.

### 3.3 Add the key to your repository on GitHub

1. Open your repository on GitHub in the browser.
2. Go to **Settings → Deploy keys → Add deploy key**.
3. Give it a clear title, for example `claude-vm-test`.
4. Paste the public key into the key box.
5. **Tick "Allow write access".** Without it Claude can read but not push.
6. Click **Add key**.

### 3.4 Clone the repository over SSH

> 💻 **Run this on the remote VM**, in your SSH or tmux terminal, not on your own computer. Like all of step 3, it happens on the VM.

Use the **SSH** address (it starts with `git@github.com:`), not the HTTPS one:

```bash
cd ~/code
git clone git@github.com:<your-username>/<your-repo>.git
```

If you don't have a repository yet, create a new empty one on GitHub. **Make it private**, because projects often end up containing API keys and other secrets.

You can now run `claude` inside the cloned folder and give it instructions.

---

## 4. Browse the VM's code from VS Code on your computer

With VS Code's Remote SSH feature you can open the VM's files in a VS Code window on your own computer. Use it to review what Claude has changed.

### 4.1 Install the tools

1. Download and install [VS Code](https://code.visualstudio.com/).
2. Install the **Remote Development** extension pack.

### 4.2 Create an SSH key on your own computer

This is a second key, separate from the one on the VM. It lets your computer log in to the VM. Run this step **on your own computer**, not on the VM.

The command below is for **macOS and Linux**. **On Windows**, the steps are different. Follow the Windows instructions in Google's guide to [create SSH keys](https://docs.cloud.google.com/compute/docs/connect/create-ssh-keys), which covers all three systems. On macOS and Linux the command looks like this:

```bash
ssh-keygen -t rsa -f ~/.ssh/<key-filename> -C <your-username-on-the-vm>
```

For example, `<key-filename>` could be `claude_vm_test`.

### 4.3 Add your public key to the VM

Add the contents of your **local public key** (`~/.ssh/<key-filename>.pub`) to Google Cloud. You can add it to the VM itself or to the project's **[Metadata → SSH Keys](https://console.cloud.google.com/compute/metadata/sshKeys)**. Project-level metadata is handy because other VMs in the same project (for example a bigger one later) will accept the key too.

### 4.4 Test the connection from your terminal

```bash
ssh -i ~/.ssh/<key-filename> <your-username>@<VM-external-IP>
```

You can find the VM's external IP in the Google Cloud Console, in the VM list.

### 4.5 Connect VS Code to the VM

1. In VS Code, open the **Remote Explorer** (the monitor icon in the left sidebar).
2. Next to **SSH**, click **+** and choose **Enter SSH Connection Command**.
3. Paste the same command you just tested. VS Code saves it to your SSH config file (`~/.ssh/config`).

![Entering the SSH connection command in VS Code](vscode-ssh-command.png)

4. Connect to the new host. VS Code opens a new window that is connected to the VM.
5. Click **Open Folder** and choose the folder with your repository (for example `/home/<your-username>/code`).

![Choosing the folder to open on the VM](vscode-open-folder.png)

---
## Authenticate to GitHub for Pull Requests
This step is necessary in order to allow Claude to make a pull request on your behalf. 
1. Go to [GitHub's personal access token page](https://github.com/settings/personal-access-tokens/new)
2. Give the token a name of your choosing and an appropriate expiration date (e.g. 30 or 90 days).
3. Under "Repository Access", select "only select repositories, and choose the one you are working on.
4. Under "Permissions", click "+Add Permissions" and select Pull requests. Change it to "Read and Write".
5. After click OK a few times, you will be able to copy the token.
6. Now, on the command line on your virtual machine (not within Claude - that could leak your secret!), do the following: `echo '<paste-key-here>' | gh auth login --with-token`. This directs the contents of the `echo` statement (your secret) into the following command, logging you in. 

---

## How to use this after step 4

Once everything is set up, this is the routine each time you want Claude to work on something.

**On the VM**

1. Connect to the VM. The easiest way is from the browser:
   1. Open the [Google Cloud Console](https://console.cloud.google.com) and select your project.
   2. Go to **Compute Engine → VM instances**.
   3. Make sure the VM is running. If it is stopped, start it first.
   4. Click **SSH** next to the VM. A terminal opens in a new browser window.

   You can also connect from your own terminal with the `ssh` command from step 4.4. or the gcloud cli [instructions](https://docs.cloud.google.com/compute/docs/connect/standard-ssh#gcloud_1), which I find more reliable than the browser-based connection.
2. Reconnect to the session: `tmux attach -t agent-working-hard`.
3. Go to your repository folder and run `claude` to give it a task.

**In VS Code (connected to the VM)**

4. You don't need to repeat step 4.5. Select your VM from the recent connections with **File → Open Recent**, and choose your VM and folder.
5. Open the **Source Control** view (the git icon, third from the top in the sidebar).
6. Review the changes Claude made.

**On your own computer**

7. Open a separate terminal or VS Code window with the local copy of the repository.
8. Run `git pull` to fetch Claude's changes.
9. Run the code locally to test it.

---

## Tips

- **Use a private repository.** Code often contains keys and secrets.
- **Use a deploy key per repository.** The key can only reach the repository where you added it.
- **Keep your private keys private.** Never paste or share a file that has no `.pub` ending.
- **Resize the VM later if you need to.** The E2 4 GB machine is a good start, and you can move to a larger one in the same project.

## Links

- [Claude Code setup docs](https://code.claude.com/docs/en/setup)
- [Run Claude Code on a cloud VM (guide)](https://aq.dev/guides/run-claude-code-on-a-cloud-vm/)
- [GitHub: generating an SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=linux)
- [Google Cloud: create SSH keys](https://docs.cloud.google.com/compute/docs/connect/create-ssh-keys)
