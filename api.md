Ref. <http://cloudstack.apache.org/api/apidocs-4.10/>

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

| API | alias | CloudStack |
| --- | ----- | ---------- |
| `AuthorizeSecurityGroupEgress(SecurityGroupRule, AsyncInfo)` | `CreateEgressRule` | [authorizeSecurityGroupEgress](http://cloudstack.apache.org/api/apidocs-4.10/apis/authorizeSecurityGroupEgress.html) |
| `AuthorizeSecurityGroupIngress(SecurityGroupRule, AsyncInfo)` | `CreateIngressRule` | [authorizeSecurityGroupEgress](http://cloudstack.apache.org/api/apidocs-4.10/apis/authorizeSecurityGroupIngress.html) | `CreateSecurityGroupWithRules(name string, ingress, egress []SecurityGroupRule, AsyncInfo)` || [createSecurityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/createSecurityGroup.html) |
| `DeleteSecurityGroup(name string)` || [deleteSecurityGroup](http://cloudstack.apache.org/api/apidocs-4.10/apis/deleteSecurityGroup.html) |
