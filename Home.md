# Commands used for hosting this webapp in azure

Source : [Episode 4](https://www.youtube.com/watch?v=anef67apIEA&t=2340s)

- `git clone https://github.com/ulysesrico33/az-204-exam-webapp.git`
   - To clone the repo to the azure account
- Demo : git clone https://github.com/Azure-Samples/html-docs-hello-world.git
- The az webpp command must go in : html-docs-hello-world git folder
   - `az webapp up --location centralus --name webappaz2041 --resource-group rg_az204 --plan ASP-rgaz204-be86 --html`
   - `az webapp up --location centralus --name webappaz2041 --html`
- Check the website : https://webappaz2041.azurewebsites.net/
