Normally, Docker requires root privileges to run. If you don't want to preface the docker command with `sudo`, create a Unix group called `docker` and add users to it.
After user is in the docker group, that user is able to invoke the `docker` command without `sudo`.

Here are the steps:
1. Create the docker group:

`sudo groupadd docker`

2. Add your user to the docker group:

`sudo usermod -a -G docker username`

Replace `username` with your username.

3. Use the su command to change the user, which also refreshes the group membership.

`su -l username`

Replace 'username' with your actual username

4. The file /var/run/docker.sock might be owned by root and the group ownership might also be root. You may need to change the group ownership to docker.

Use this command to change the group:

`sudo chown root:docker /var/run/docker.sock`

Use this command to ensure the change has been made:

`ls -l /var/run/docker.sock`

The output should show the user and group ownerships.

5. Check if you can run docker without `sudo`:

`docker run hello-world`