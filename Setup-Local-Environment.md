# Example Setup of the Local Environment

In this example, we'll use docker to run our
nginx webserver, and save us the trouble of installing jekyll.

We'll presume that you're running Ubuntu 16.04 as your host OS
### TODO - test each step, written from memory (guruvan)

## Prerequisites
 - Fork mazacoin.org repo to your own account
 - Follow github instructions to make & install an ssh key for your account

## Recommended
 It's recommended that you have an ssh key installed at github
for pushing your commits, especially if you have 2FA activated.

To simplify this, create a file in your home directory ```~/.ssh/config```
   ```
   Host yourname-github
        Identityfile ~/.ssh/name_of_key_made
        Port 22
        hostname github.com
        user git
   ```
## Requirements
 - git
 - cloned website repo
 - jekyll
 - webserver

## Host install
  ```
  # install git
  sudo apt-get install -y git
  # add docker to apt
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
  sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
  sudo apt-get update
  # verify visually that it's all working right
  apt-cache policy docker-ce
  # install docker
  sudo apt-get install -y docker-ce
  # add your username to docker group 
  sudo usermod -aG docker YOUR_USERNAME
  # verify docker is working by pulling an image
  docker pull jekyll/builder
  # now pull the other images we need
  # we use guruvan/nginx because it's lightweight
  # any nginx would do, pay attention to volumes 
  docker pull guruvan/nginx
  # clone mazacoin.org repo
  git clone ssh://yourname-github/yourname/mazacoin.org
  pushd mazacoin.org
  git checkout develop
  git checkout -b your-fixes-branch-name
  popd
  ```
Now you're ready to get the site built with jekyll
  ```
  pushd mazacoin.org
  docker run -it --rm -v $(pwd):/srv/jekyll jekyll/builder jekyll build
  popd
  ```
Now, get the site running with nginx
  ```
  cat > test.sh
  #!/bin/sh
  cp -av /etc/nginx /data
 
  ```
 (make sure you end on a blank line)
  **CTRL-d**
  ```
  docker run -it --rm -v $(pwd):/data --entrypoint /data/test.sh  guruvan/nginx 
  ls
  ```
you should now see 2 directories
  ```
  mazacoin.org nginx
  ```
We can edit nginx configuration. We'll use sudo 
because the files will be owned by root
  ```
  pushd nginx 
  sudo vi sites-enabled/default.conf
  ```
look for a block that looks like:
  ```
  location / {
  
  }
  ```
Replace it with 
  ```
  location / {
     root /var/www/mazacoin.org/_site;
  }
  ```
Now we can run nginx
  ```
  popd
  docker run -it --rm -p 80:80 -p 443:443 -v $(pwd):/var/www -v $(pwd)/nginx:/etc/nginx -v $(pwd)/nginx/ssl:/etc/nginx/ssl guruvan/nginx
  ```
Your site should be available now at 
  ```
  http://localhost/
  ```
 