## CloudStack API (v.4.4.1)

http://cloudstack.apache.org/api/apidocs-4.4/TOC_User.html

### Partially and fully implemented

- **Virtual Machine**
- Snapshot (only `create`, `list`, `revert` and `delete`)
- Volume (only `list` and `resize`)
- Template (only `list`)
- **Security Group**
- **SSH**
- Limit (only `list`)
- **Network**
- **Affinity Group**
- **VM Group**
- Event (only `list`s)
- **Address**
- Account (only `list`)
- User (only `registerUserKeys`)
- **Resource tags**
- **Nic**
- **Async job**
- **Zone**
- **Service Offering**
- **Network Offering**
- **API Discovery**

(**bold** means fully implemented.)

### Missing

- ~~Load Balancer~~
- ~~VPN~~
- ~~Firewall~~
- ~~VPC~~
- ~~ISO~~
- ~~Project~~
- ~~Network ACL~~
- ~~Usage~~
- ~~NAT~~
- ~~PCI~~
- ~~Guest OS~~
- ~~Resource metadata~~
- ~~Region~~
- ~~Logout~~
- ~~Login~~
- ~~Hypervisor~~
- ~~Disk Offering~~
- ~~Configuration~~
- ~~Cloud Identifier~~

## Used by

- [docker-machine](https://github.com/docker/machine)
- [lego](https://github.com/xenolf/lego)
- [terraform-provider-exoscale](https://github.com/exoscale/terraform-provider-exoscale)
- [exoip](https://github.com/exoscale/exoip)
- [etc. on godoc.org](https://godoc.org/github.com/exoscale/egoscale?importers)

## Friendly projects

Egoscale is a generic CloudStack API reflecting the Exoscale setup. For more generic libraries, consider the following projects.

- [go-cloudstack](https://github.com/xanzy/go-cloudstack)
- [golang-cloudstack-library](https://github.com/atsaki/golang-cloudstack-library)