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
- Go to dir1 and `git clone https://github.com/ulysesrico33/az-204-exam-webapp.git`
- Go to az-204-exam-webapp folder
- `az webapp up --name webappaz204-1 --location centralus --resource-group rsgpaz204 --plan appsvcplanaz204 --html`

## Delete a resource group

- `az group delete --name rsgpaz204`

# Links
- [Episode 4](https://www.youtube.com/watch?v=anef67apIEA&t=2340s)