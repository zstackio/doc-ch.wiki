## 在这里填写API标题

在这里填写API描述

## API请求

**URLs**

```
PUT /vm-instances/{uuid}/actions
```


**Headers**
```
OAuth: the-session-uuid
```


**Body**

```
{
  "startVmInstance": {
    "uuid": "3c12f7f330c34e71a771a55bd6a780ad"
  },
  "systemTags": [],
  "userTags": []
}
```

> 上述示例中`systemTags`、`userTags`字段可以省略。列出是为了表示body中可以包含这两个字段。



**参数列表**



|名字|类型|描述|默认可选值|起始版本|
|---|---|---|---|---|
|uuid (可选)|String|||0.6|
|clusterUuid|String|||0.6|
|hostUuid|String|||0.6|
|systemTags|List|||0.6|
|userTags|List|||0.6|


## API返回



### 返回示例

```
{
  "inventory": {
    "uuid": "fd2dd5503f3a4649812ab6bff1f52e00",
    "name": "Test-VM",
    "description": "web server VM",
    "zoneUuid": "2c5b2187ac63497fa8a0da8dcda19579",
    "clusterUuid": "a815c6e595bb4d4bb320c5033b972e22",
    "imageUuid": "f02a618835e048efae597b1946b40f9e",
    "hostUuid": "f2c0b992784f46019050df5e296b099d",
    "lastHostUuid": "747729bbe4f549e78e9afaae0d621f99",
    "instanceOfferingUuid": "dac85d87707a4a3ebb99a70674390a8d",
    "rootVolumeUuid": "07e380d211c747ae8f71721cef331b18",
    "platform": "Linux",
    "defaultL3NetworkUuid": "6bb8361de1374151b475d489817d853e",
    "type": "UserVm",
    "hypervisorType": "KVM",
    "memorySize": 8.589934592E9,
    "cpuNum": 1.0,
    "allocatorStrategy": "LastHostPreferredAllocatorStrategy",
    "createDate": "Dec 27, 2016 2:08:29 PM",
    "lastOpDate": "Dec 27, 2016 2:08:29 PM",
    "state": "Running",
    "vmNics": [
      {
        "uuid": "289300a3f1f148be9a337b5aabfa53e8",
        "vmInstanceUuid": "fd2dd5503f3a4649812ab6bff1f52e00",
        "usedIpUuid": "2f1ac31a929448e790cd36fe96bf55f9",
        "l3NetworkUuid": "6bb8361de1374151b475d489817d853e",
        "ip": "192.168.1.10",
        "mac": "00:0c:29:bd:99:fc",
        "netmask": "255.255.255.0",
        "gateway": "192.168.1.1",
        "deviceId": 0.0,
        "createDate": "Dec 27, 2016 2:08:29 PM",
        "lastOpDate": "Dec 27, 2016 2:08:29 PM"
      }
    ],
    "allVolumes": [
      {
        "uuid": "07e380d211c747ae8f71721cef331b18",
        "name": "Root-Volume-For-VM-fd2dd5503f3a4649812ab6bff1f52e00",
        "primaryStorageUuid": "6b2827684a2c4c6b86fcd480800805ce",
        "vmInstanceUuid": "fd2dd5503f3a4649812ab6bff1f52e00",
        "diskOfferingUuid": "894520bfac3a499b85a237c2b675f2c5",
        "rootImageUuid": "f02a618835e048efae597b1946b40f9e",
        "installPath": "/zstack_ps//rootVolumes/acct-36c27e8ff05c4780bf6d2fa65700f22e/vol-07e380d211c747ae8f71721cef331b18/07e380d211c747ae8f71721cef331b18.qcow2",
        "type": "Root",
        "format": "qcow2",
        "size": 1.073741824E11,
        "actualSize": 2.147483648E10,
        "deviceId": 0.0,
        "state": "Enabled",
        "status": "Ready",
        "createDate": "Dec 27, 2016 2:08:29 PM",
        "lastOpDate": "Dec 27, 2016 2:08:29 PM"
      }
    ]
  },
  "success": true
}
```

|名字|类型|描述|起始版本|
|---|---|---|---|
|error|ErrorCode|详情参考[error](#org.zstack.header.vm.APIStartVmInstanceEvent.error)|
|inventory|VmInstanceInventory|详情参考[inventory](#org.zstack.header.vm.APIStartVmInstanceEvent.inventory)|

<a name="org.zstack.header.vm.APIStartVmInstanceEvent.error"> **#error**<a/>

|名字|类型|描述|起始版本|
|---|---|---|---|
|code|String||
|description|String|资源的详细描述|
|details|String||
|elaboration|String||
|opaque|LinkedHashMap||
|cause|ErrorCode|详情参考[cause](#org.zstack.header.errorcode.ErrorCode.cause)|


<a name="org.zstack.header.vm.APIStartVmInstanceEvent.inventory"> **#inventory**<a/>

|名字|类型|描述|起始版本|
|---|---|---|---|
|uuid|String|资源的UUID，唯一标示该资源|
|name|String|资源名称|
|description|String|资源的详细描述|
|zoneUuid|String|区域UUID|
|clusterUuid|String|集群UUID|
|imageUuid|String|镜像UUID|
|hostUuid|String|物理机UUID|
|lastHostUuid|String||
|instanceOfferingUuid|String|计算规格UUID|
|rootVolumeUuid|String||
|platform|String||
|defaultL3NetworkUuid|String||
|type|String||
|hypervisorType|String||
|memorySize|Long||
|cpuNum|Integer||
|cpuSpeed|Long||
|allocatorStrategy|String||
|createDate|Timestamp|创建时间|
|lastOpDate|Timestamp|最后一次修改时间|
|state|String||
|vmNics|List|详情参考[vmNics](#org.zstack.header.vm.VmInstanceInventory.vmNics)|
|allVolumes|List|详情参考[allVolumes](#org.zstack.header.vm.VmInstanceInventory.allVolumes)|

<a name="org.zstack.header.vm.VmInstanceInventory.vmNics"> **#vmNics**<a/>

|名字|类型|描述|起始版本|
|---|---|---|---|
|uuid|String|资源的UUID，唯一标示该资源|
|vmInstanceUuid|String|云主机UUID|
|l3NetworkUuid|String|三层网络UUID|
|ip|String||
|mac|String||
|netmask|String||
|gateway|String||
|metaData|String||
|deviceId|Integer||
|createDate|Timestamp|创建时间|
|lastOpDate|Timestamp|最后一次修改时间|


<a name="org.zstack.header.vm.VmInstanceInventory.allVolumes"> **#allVolumes**<a/>

|名字|类型|描述|起始版本|
|---|---|---|---|
|uuid|String|资源的UUID，唯一标示该资源|
|name|String|资源名称|
|description|String|资源的详细描述|
|primaryStorageUuid|String|主存储UUID|
|vmInstanceUuid|String|云主机UUID|
|diskOfferingUuid|String|云盘规格UUID|
|rootImageUuid|String||
|installPath|String||
|type|String||
|format|String||
|size|Long||
|actualSize|Long||
|deviceId|Integer||
|state|String||
|status|String||
|createDate|Timestamp|创建时间|
|lastOpDate|Timestamp|最后一次修改时间|