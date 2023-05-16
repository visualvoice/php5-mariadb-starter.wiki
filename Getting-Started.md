## Prerequisites
- [VSCode](https://code.visualstudio.com/download)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [GitHub Account](https://github.com/join)

## Prerequisites for Using GiHub Repository in Dev Container 

In order to push to GitHub from inside the Dev Container, we'll need to add your SSH key to VSCode before spinning up any containers. 

1. [Check for existing SSH Keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)
2. If you don't have an SSH key, [Generate a New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) then [Add the New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to GitHub. 
3. Open any terminal add the SSH Key to your agent. 
- Mac:  `ssh-add --apple-load-keychain`
- Windows: `ssh-add -A`

Now, if you run `ssh-add -l` from any terminal, you will see your SSH Key Identity. This allows us to push to our GitHub repositories from the Dev Containers. 

## Getting the Code on your Machine

A fork is a new repository that shares code and visibility settings with the original “upstream” repository. Forks are often used to iterate on ideas or changes before they are proposed back to the upstream repository, such as in open source projects or when a user does not have write access to the upstream repository. For more information, see "[Working with forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)."

### Fork the Repository

### Clone the repository 

### Sync Your Fork with the Upstream Repository
