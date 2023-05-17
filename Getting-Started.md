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

1. On GitHub.com, navigate to the [visualvoice/php5-mariadb-starter](https://github.com/visualvoice/php5-mariadb-starter) repository.

2. In the top-right corner of the page, click Fork.
<img width="1120" alt="Screen Shot 2023-05-16 at 5 09 40 PM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/e626ba6d-3a65-498a-85ee-214270e9449a">

3. Under "Owner," select the dropdown menu and click an owner for the forked repository.

4. By default, the repository created from a fork is named the same as its upstream repository. Optionally, you can give the repository a unique name in the "Repository name" field.

5. Optionally, in the "Description" field, type a description for the repository that will be created from this fork.

6. Optionally, it is recommended that you select Copy the DEFAULT branch only.

7. Click Create fork.

### Clone the repository 
Right now, you have a fork of the php5-mariadb-starter repository, but you do not have the files in that repository locally on your computer.

1. On GitHub.com, navigate to your fork of the php5-mariadb-starter repository.

2. Above the list of files, click  Code.



### Sync Your Fork with the Upstream Repository
