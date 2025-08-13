
# Proxmox Infrastructure Configs

## To use this terraform setup, you need your proxmox server to have a user and API key:

```
# 1) Create a service user in the PVE realm
pveum user add tf@pve

# 2) Create a minimal role for Terraform
pveum role add TerraformProv -privs "Datastore.AllocateSpace Datastore.Audit Pool.Allocate Sys.Audit Sys.Console Sys.Modify VM.Allocate VM.Audit VM.Backup VM.Config.CDROM VM.Config.CPU VM.Config.Cloudinit VM.Config.Disk VM.Config.HWType VM.Config.Memory VM.Config.Network VM.Config.Options VM.Monitor VM.PowerMgmt SDN.Use"

# 3) Grant that role at root (/) – or restrict to a Pool you’ll use
pveum aclmod / -user tf@pve -role TerraformProv

# 4) Create the API token (with privilege separation)
pveum user token add tf@pve tf-automation --privsep 1
# This prints "value: <TOKEN_SECRET>". Save that secret securely.

```

