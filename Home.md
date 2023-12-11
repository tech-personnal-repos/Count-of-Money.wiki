# Count of Money

Welcome to the [Count of Money](https://github.com/tech-personnal-repos/Count-of-Money) documentation.
You will find below different things about this project such as setup, the API routes and other useful information !

## Project setup

### Prerequisites
We simplified the setup by using Docker so please, make sure to [install it](https://docs.docker.com/engine/install/debian/) before:

(debian)
```bash
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## Fetch project and launch it
```bash
git clone git@github.com:tech-personnal-repos/Count-of-Money.git CountOfMoney
cd CountOfMoney
docker compose up --build -d
```
Last line launches the project in background

(TODO: keep going with the configuration)


