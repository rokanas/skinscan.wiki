This is a guide for setting up the VPS from scratch to render it operational for automated system deployments via the Gitlab pipeline. It is currently for educational purposes only, as these steps have already been taken.

`NOTE:` All instances of variables prefixed with `$` need to be replaced with your personal or secret values.

1. Save private key in your `.ssh` folder. In `WSL`, this is located in your user's home directory:
```sh
cd /home/$USER/.ssh
```

2. Add remote host key to known hosts folder. This is also located in the `.ssh` folder.
```sh
ssh-keyscan -H $SERVER_IP >> ~/.ssh/known_hosts
```

3. Connect to remote host via `ssh`
```sh
ssh -i ~/.ssh/skinscan root@$SERVER_IP
```

4. Create new user
```sh
sudo useradd -m -s /bin/bash $SERVER_USER
```

5. Set password for user
```sh
sudo passwd $SERVER_USER
```

6. Give user sudo permissions
```sh
sudo usermod -aG sudo $SERVER_USER
```

7. Switch over to user
```sh
su $SERVER_USER
```

8. Install docker and docker-compose if not already installed
```sh
sudo apt install docker.io
sudo apt install docker-compose
```

9. Add public key to user so pipeline can connect directly
```sh
cd ~

# Create .ssh folder and authorized_keys file
sudo mkdir .ssh
sudo touch authorized_keys

sudo nano authorized_keys

# Now paste the public key into the authorized_keys file and save it
```
Now in the future you will be able to remotely connect directly to this user via `ssh`
```sh
ssh -i ~/.ssh/skinscan $SERVER_USER@$SERVER_IP
```

10. Create project folder required by Gitlab pipeline deployment job
```sh
cd ~
sudo mkdir services
sudo mkdir skinscan
sudo chmod -R 777 /services/skinscan/
sudo chown -R $SERVER_USER:$SERVER_USER /services/skinscan/
```

11. Open the server's firewall for port 80

`NOTE:` Ensure port 22 is also open for ssh connections before running the final command!!!
```sh
sudo ufw allow from any to $SERVER_IP port 80 proto tcp
sudo ufw enable
```