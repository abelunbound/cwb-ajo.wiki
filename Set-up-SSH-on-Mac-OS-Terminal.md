1. Generate an SSH key:

2. Add the key to the ssh-agent:

3. Add the key to GitHub:

Copy the public key: cat ~/.ssh/id_ed25519.pub
Go to GitHub → Settings → SSH and GPG keys → New SSH key
Paste your key and save

4. Change your remote URL to use SSH:

5. Push your code:

