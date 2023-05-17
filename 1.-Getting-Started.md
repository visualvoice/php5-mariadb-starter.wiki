## Prerequisites
1. [GitHub Account](https://github.com/join)
2. [Docker Desktop](https://www.docker.com/products/docker-desktop/)

    Ensure Docker Desktop is open and running after you install it.

3. [VSCode](https://code.visualstudio.com/download)
4. [Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers) VSCode Extension
    
    You can browse and install extensions from within VS Code. Bring up the Extensions view by clicking on the Extensions icon in the Activity Bar on the side of VS Code. Search for Dev Containers and install the extension by selecting the Install button. This is all you need to do for this step at this time.
<img width="1344" alt="Screen Shot 2023-05-17 at 8 34 57 AM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/e6fe0fba-b34c-40c6-b77d-a00f20487d02">

<br />

## Prerequisites for Using GitHub Repository in Dev Container 

In order to push to GitHub from inside the Dev Container, we'll need to add your SSH key to VSCode before spinning up any containers. 

1. [Check for existing SSH Keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)
2. If you don't have an SSH key, [Generate a New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) then [Add the New SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to GitHub. 
3. Open any terminal add the SSH Key to your agent. 
- Mac:  `ssh-add --apple-load-keychain`
- Windows: `ssh-add -A`

Now, if you run `ssh-add -l` from any terminal, you will see your SSH Key Identity. This allows us to push to our GitHub repositories from the Dev Containers. 

<br />

## Getting the Code on your Machine

A fork is a new repository that shares code and visibility settings with the original “upstream” repository. Forks are often used to iterate on ideas or changes before they are proposed back to the upstream repository, such as in open source projects or when a user does not have write access to the upstream repository. For more information, see "[Working with forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)."

<br />

### Fork the Repository

1. On GitHub.com, navigate to the [visualvoice/php5-mariadb-starter](https://github.com/visualvoice/php5-mariadb-starter) repository.

2. In the top-right corner of the page, click Fork.

<img width="1120" alt="Screen Shot 2023-05-16 at 5 09 40 PM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/e626ba6d-3a65-498a-85ee-214270e9449a">
<br /><br />

3. Under "Owner," select the dropdown menu and click an owner for the forked repository.

4. By default, the repository created from a fork is named the same as its upstream repository. Optionally, you can give the repository a unique name in the "Repository name" field. For the purposes of this walkthrough, we will give our fork the name of my-php5-mariadb-starter.

5. Optionally, in the "Description" field, type a description for the repository that will be created from this fork.

6. Optionally, it is recommended that you select Copy the DEFAULT branch only.

7. Click Create fork.

<br />

### Clone the repository 
Right now, you have a fork of the php5-mariadb-starter repository, but you do not have the files in that repository locally on your computer.

1. On GitHub.com, navigate to your fork of the php5-mariadb-starter repository.

2. Above the list of files, click  Code.
<img width="1120" alt="Screen Shot 2023-05-16 at 10 12 51 PM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/4e6bf04e-a616-4bfa-a9bf-4fb66322f291">
<br /><br />

3. Copy the URL for the repository. To clone the repository using an SSH key, click SSH, then click the copy button. For more ways to clone, please see GitHub's [documentation](https://docs.github.com/en/get-started/quickstart/fork-a-repo#cloning-your-forked-repository).
<img width="1123" alt="Screen Shot 2023-05-16 at 10 22 09 PM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/5560f32d-c9a1-40f5-806c-d8d1707a60c6">
<br /><br />

4. Open a terminal on your computer. I use the Terminal App on Mac.
<img width="679" alt="Screen Shot 2023-05-16 at 10 23 35 PM" src="https://github.com/visualvoice/php5-mariadb-starter/assets/72936296/008e2098-3d98-4d4f-9b23-e90d9ff3b37c">
<br /><br />

5. Change the current working directory to the location where you want the cloned directory. If you are placing this repository in a folder that is not `visual-voice`, please take note that you will have to modify one line of code before successfully opening the Dev Container. This will be elaborated later in the walkthrough. 
```
$ cd visual-voice
```

<br />

6. Type `git clone`, and then paste the URL you copied earlier. It will look like this, with your GitHub username instead of `YOUR-USERNAME`:
```
$ git clone git@github.com:YOUR-USERNAME/my-php5-mariadb-starter.git
```

<br />

7. Press Enter. Your local clone will be created.
```
$ git clone git@github.com:YOUR-USERNAME/my-php5-mariadb-starter.git
> Cloning into 'my-php5-mariadb-starter'...
> remote: Enumerating objects: 243, done.
> remote: Counting objects: 100% (243/243), done.
> remote: Compressing objects: 100% (94/94), done.
> remote: Total 243 (delta 136), reused 243 (delta 136), pack-reused 0
> Receiving objects: 100% (243/243), 4.93 MiB | 2.74 MiB/s, done.
> Resolving deltas: 100% (136/136), done.
```

<br />

## Review
Now, you should have a remote repository forked from php5-mariadb-starter and a local clone of that remote repository. 

<br />

### Next Steps
Now, learn about [Running the Dev Container](https://github.com/visualvoice/php5-mariadb-starter/wiki/Running-the-Dev-Container).