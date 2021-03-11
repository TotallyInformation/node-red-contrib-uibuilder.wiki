This article assumes the use of Debian Buster (10). It should probably also work on Rasbian Buster. It also assumes that you already have Node-RED installed and working (and therefore Node.js) and a working uibuilder node.

## Step 1: Install NGINX

```bash
# Update the catalogue of installable apps
sudo apt update
# Get all installed aps up-to-date
sudo apt upgrade
```

Next follow the instructions at https://nginx.org/en/linux_packages.html#Debian to make sure that you get a decent version of NGINX. Note that I don't personally advise installing the version that is included in the standard Debian libraries as these are usually quite a long way behind current.

Choose the `mainline` version for the latest features (might occasionally be slightly less stable) or the `stable` version for production use.

As at the time of writing this:

```
# Install the prerequisites:
sudo apt install curl gnupg2 ca-certificates lsb-release

# To set up the apt repository for stable nginx packages, run the following command:
echo "deb http://nginx.org/packages/debian `lsb_release -cs` nginx" | sudo tee /etc/apt/sources.list.d/nginx.list

# If you would like to use mainline nginx packages, run the following command instead:
#echo "deb http://nginx.org/packages/mainline/debian `lsb_release -cs` nginx" | sudo tee /etc/apt/sources.list.d/nginx.list

# Set up repository pinning to prefer our packages over distribution-provided ones:
echo -e "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" | sudo tee /etc/apt/preferences.d/99nginx

# Next, import an official nginx signing key so apt could verify the packages authenticity. Fetch the key:
curl -o /tmp/nginx_signing.key https://nginx.org/keys/nginx_signing.key

# Verify that the downloaded file contains the proper key:
gpg --dry-run --quiet --import --import-options import-show /tmp/nginx_signing.key

#The output should contain the full fingerprint 573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62 as follows:
#
#  pub   rsa2048 2011-08-19 [SC] [expires: 2024-06-14]
#        573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62
#  uid                      nginx signing key <signing-key@nginx.com>

#Finally, move the key to apt trusted key storage (note the "asc" file extension change):
sudo mv /tmp/nginx_signing.key /etc/apt/trusted.gpg.d/nginx_signing.asc

#To install nginx, run the following commands:
sudo apt update
sudo apt install nginx
```

You should now be able to see that NGINX is running:

```bash
# Show the log
sudo journalctl -u nginx

# Restart/Start/Stop
sudo systemctl restart nginx
```