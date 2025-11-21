# Start this WordPress container

## Prerequisites
- Docker installed (Docker Engine)
- (Optional) docker-compose installed

## Docker Installation
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg lsb-release
# Add Docker’s Official GPG Key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
# Add the Official Docker Repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine + Compose Plugin
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify
sudo docker version
docker compose version        # ← no sudo needed after next step

# Add Your User to the Docker Group (So You Don’t Need sudo Every Time)

sudo usermod -aG docker $USER

```
## Quick start
first run this
```bash
docker compose up -d
```
Then run:
```bash
docker compose up
```
Now open http://localhost:8080 to complete WordPress setup.

## Stop server
```bash
docker compose down
```


## Notes / Troubleshooting
- Use different ports if 8080 is in use.
- Check DB connectivity if WordPress shows database errors.
- Persist volumes outside container path to avoid data loss.

