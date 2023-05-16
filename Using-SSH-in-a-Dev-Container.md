In order to push to GitHub from inside the Dev Container, we'll need to add your SSH key to VSCode before spinning up any containers. 

1. [Check for existing SSH Keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)
2. If you don't have an SSH key, [Generate a New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) then [Add the New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to GitHub. 
3. Open any terminal add the SSH Key to your agent. 
- Mac:  `ssh-add --apple-load-keychain`
- Windows: `ssh-add -A`

Now, if you run `ssh-add -l` from any terminal, you will see your SSH Key Identity. This allows us to push to our GitHub repositories from the Dev Containers. 