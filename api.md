Ref. <http://cloudstack.apache.org/api/apidocs-4.10/> ([internally it's 4.4](http://cloudstack.apache.org/api/apidocs-4.4/TOC_User.html))

## Topology (`topology.go`)

| API | CloudStack |
| --- | ---------- |
| `GetZones(url.Values)` | [listZones](http://cloudstack.apache.org/api/apidocs-4.10/apis/listZones.html) |
| `GetAllZones() maps[string]*Zone` | [listZones](http://cloudstack.apache.org/api/apidocs-4.10/apis/listZones.html) |
| `GetSecurityGroups(url.Values) []*SecurityGroup`| [listSecurityGroups](http://cloudstack.apache.org/api/apidocs-4.10/apis/listSecurityGroups.html) |
| `GetAllSecurityGroups() maps[string]*SecurityGroup`| [listSecurityGroups](http://cloudstack.apache.org/api/apidocs-4.10/apis/listSecurityGroups.html) |
| `GetAffinityGroups(url.Values)` | [listAffinityGroups](http://cloudstack.apache.org/api/apidocs-4.10/apis/listAffinityGroups.html) |

## VirtualMachine (`vm.go`)

| API       | alias     | CloudStack  |
| --------- | --------- | ----------- |
| `DeployVirtualMachine(VirtualMachineProfile, AsyncInfo)` | `CreateVirtualMachine` | [deployVirtualMachine](http://cloudstack.apache.org/api/apidocs-4.10/apis/deployVirtualMachine.html) |
| `DestroyVirtualMachine(VirtualMachineId, AsyncInfo)` | `DeleteVirtualMachine` | [destroyVirtualMachine](http://cloudstack.apache.org/api/apidocs-4.10/apis/deployVirtualMachine.html)
| `StartVirtualMachine(VirtualMachineId, AsyncInfo)` || [startVirtualMachine](http://cloudstack.apache.org/api/apidocs-4.10/apis/startVirtualMachine.html) |
| `StopVirtualMachine(VirtualMachineId, AsyncInfo)` || [stopVirtualMachine](http://cloudstack.apache.org/api/apidocs-4.10/apis/stopVirtualMachine.html) |
| `RebootVirtualMachine(VirtualMachineId, AsyncInfo)` || [rebootVirtualMachine](http://cloudstack.apache.org/api/apidocs-4.10/apis/rebootVirtualMachine.html) |
| `GetVirtualMachine(VirtualMachineId)` || [listVirtualMachines](http://cloudstack.apache.org/api/apidocs-4.10/apis/listVirtualMachines.html) |
| `ListVirtualMachines` || [listVirtualMachines](http://cloudstack.apache.org/api/apidocs-4.10/apis/listVirtualMachines.html) |

## SecurityGroups (`groups.go`)

| API | CloudStack |
| --- | ---------- |
| `AuthorizeSecurityGroupEgress(SecurityGroupRuleProfile, AsyncInfo)` | [authorizeSecurityGroupEgress](http://cloudstack.apache.org/api/apidocs-4.10/apis/authorizeSecurityGroupEgress.html) |
| `AuthorizeSecurityGroupIngress(SecurityGroupRuleProfile, AsyncInfo)` |  [authorizeSecurityGroupEgress](http://cloudstack.apache.org/api/apidocs-4.10/apis/authorizeSecurityGroupIngress.html) |
| `CreateSecurityGroup(SecurityGroupProfile, AsyncInfo)` | [createSecurityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/createSecurityGroup.html) |
| `CreateSecurityGroupWithRules(SecurityGroupProfile, ingress, egress []SecurityGroupRuleProfile, AsyncInfo)` | [createSecurityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/createSecurityGroup.html) |
| `DeleteSecurityGroup(name string)` | [deleteSecurityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/deleteSecurityGroup.html) |
| `ListSecurityGroups` | [listSecurityGroups](http://cloudstack.apache.org/api/apidocs-4.10/apis/listSecurityGroups.html) |
| `RevokeSecurityGroupEgress(SecurityGroupRuleId, AsyncInfo)` | [revokeSecurityGroupEgress](http://cloudstack.apache.org/api/apidocs-4.10/apis/revokeSecurityGroupEgress.html) |
| `RevokeSecurityGroupIngress(SecurityGroupRuleId, AsyncInfo)` | [revokeSecurityGroupEgress](http://cloudstack.apache.org/api/apidocs-4.10/apis/revokeSecurityGroupIngress.html) |

## AffinityGroup (`affinitygroup.go`)


| API | CloudStack |
| --- | ---------- |
| `CreateAffinityGroup(CreateAffinityGroupRequest, AsyncInfo)` | [createAffinityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/createAffinityGroup.html) |
| `DeleteAffinityGroup(DeleteAffinityGroupProfileRequest, AsyncInfo)`| [delteAffinityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/deleteAffinityGroup.html) |
| `ListAffinityGroups(ListAffinityGroupsRequest)`| [delteAffinityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/listAffinityGroupTypes.html) |
| `ListAffinityGroupTypes(ListAffinityGroupTypesRequets)`| [listAffinityGroupTypes](http://cloudstack.apache.org/api/apidocs-4.10/apis/listAffinityGroupTypes.html) |
| `UpdateVMAffinityGroup(virtualMachineId, []AffinityGroups)` | **TODO** |

## IP (`ip.go`)

| API | alias | CloudStack |
| --- | ----- | ---------- |
| `AssociateIpAddress(IpAddressProfile, AsyncInfo)` | `CreateIpAddress` | [associateIpAddress](http://cloudstack.apache.org/api/apidocs-4.10/apis/associateIpAddress.html) |
| `DisassociateIpAddress(IpAddressProfile, AsyncInfo)` | `DestroyIpAddress` | [destroyIpAddress](http://cloudstack.apache.org/api/apidocs-4.10/apis/disassociateIpAddress.html) |
| `AddIpToNic(NicId, IpAddress, AsyncInfo)` || [addIpToNic](http://cloudstack.apache.org/api/apidocs-4.10/apis/addIpToNic.html) |
| `RemoveIpFromNic(IpAddressId, AsyncInfo)` || [removeIpFromNic](http://cloudstack.apache.org/api/apidocs-4.10/apis/removeIpFromNic.html) |
| `ListNics(VirtualMachineId)` || [listNics](http://cloudstack.apache.org/api/apidocs-4.10/apis/listNics.html)

## Volume (`volume.go`)

| API | CloudStack |
| --- | ----------- |
| `ListVolumes(url.Values)` | [listVolumes](http://cloudstack.apache.org/api/apidocs-4.10/apis/listVolumes.html) |
| `GetRootVolumeForVirtualMachine(virtualMachineId)` |  [listVolumes](http://cloudstack.apache.org/api/apidocs-4.10/apis/listVolumes.html) |

## Async Job (`async_job.go`)

| API | alias | CloudStack |
| --- | ----- | ----------- |
| `QueryAsyncJobResult` | `PollAsyncJob` | [queryAsyncJobResult](http://cloudstack.apache.org/api/apidocs-4.10/apis/queryAsyncJobResult.html) |