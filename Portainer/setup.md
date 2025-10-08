Portainer is a web UI based manager for docker containers. Makes it easier to manage, install and configure containers on your server. If you feel like you can do it all cli, then this part can be ignored.

## Installing Portainer container

docker volume create portainer_data

docker run -d \
  -p 9000:9000 \
  --name=portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce

Now to access it, go to http://<machineip>:9000/ to access it from local network.
You can also use http://<tailscale_ip>:9000/ to access it from anywhere via the tailscale vpn service.