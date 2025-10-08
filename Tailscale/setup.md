Tailscale is a closed VPN service that allows us to access the services of our server outside the local network without port forwarding or stuff like that on the router. 

## Install and configure Tailscale

curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

Go to tailscale webconsole and change settings if necessary.

tailscale ip -4 
This shows the public ip address of the machine. Use this ip to access the server from outside.

Tailscale app has to be installed and the same account has to be logged in on each device that wants to access this server services. You can also invite someone through a link through the tailscale admin panel.