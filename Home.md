Home

## Switch Env

Two environments are available: `default` and `dev`.
 
Switching: POST /api/environment sets the active environment for all endpoints including the proxied /sdk, and ?env=<name> (or the X-Environment header) overrides it for one request. GET /api/environments lists them with live status and VM counts. Validated live with both running: 187 tests pass, and a pyVmomi client through the proxied /sdk sees the right VMs per environment.

## vCenter URL
* https://vcsim-lab.onrender.com/about
* /sdk for SOAP

## API (Rest)
* https://vcsim-lab.onrender.com/api/inventory,
* https://vcsim-lab.onrender.com/api/vms, 
* https://vcsim-lab.onrender.com/api/hosts, 
* https://vcsim-lab.onrender.com/api/datastores, 
* https://vcsim-lab.onrender.com/api/networks, 
* https://vcsim-lab.onrender.com/api/vapps, 
* https://vcsim-lab.onrender.com/api/storage, 
* https://vcsim-lab.onrender.com/api/health, 
* https://vcsim-lab.onrender.com/docs 