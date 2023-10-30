## Hosting
VMs are hosted at Instituto Superior Técnico via [OpenStack](https://www.openstack.org) and are assigned an administrator, who is the contact person for issues related to that VM and is reponsible for maintaining it.

> [!IMPORTANT]
> VMs and their respective administrators are tracked [in this spreadsheet](https://docs.google.com/spreadsheets/d/1ErjMDeKWWMSIgS3ED2FcDgQgoFuH92oA53-7Y-RhtaE/edit?usp=sharing)

## If you are an administrator of a VM
* You **MUST** keep system software and packages up-to-date.

## BioData.pt services and their location

| Service | Software | Docker | Files location | Server |
| --------|----------|--------|----------------|--------|
| BioData.pt new portal | Drupal 10 | No | `/var/www/varbase` | `tecnico-4.vm.biodata.pt` |
| eLab | eLabFTW | Yes | `/var/elabftw`, `/etc/elabftw.yml` | `tecnico-4.vm.biodata.pt` |
| Bitwarden | Vaultwarden | Yes | `/srv/docker/vaultwarden` | `tecnico-4.vm.biodata.pt` |
| MariaDB | MariaDB | No | `/var/lib/mysql` | `tecnico-4.vm.biodata.pt` |