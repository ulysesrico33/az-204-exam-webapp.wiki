# Create a web app

## Create resource group
- `az group create -l centralus -n rsgpaz204`
## Create app service plan
- `az appservice plan create -g rsgpaz204 -n appsvcplanaz204`
## Create webapp
- `az webapp create -g rsgpaz204-p appsvcplanaz204-n webappaz204-1`
## Deploy a webapp
### Create a directory
- `mkdir dir1`

# Links
- [Episode 4](https://www.youtube.com/watch?v=anef67apIEA&t=2340s)