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
    "uuid": "e93f35e2a3814766bdd60c7e997c0608"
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
    "uuid": "b4f72e2b21864f08bcad44d5a49c04b1",
    "name": "Test-VM",
    "description": "web server VM",
    "zoneUuid": "b883b477c7cd40dea14d4c64b525087e",
    "clusterUuid": "7bf2e56f381f46a1b7d7103d576d014c",
    "imageUuid": "62963a2a6a6b474cb329e2f2c34a3d88",
    "hostUuid": "852d2aeb9e9a4a899292fd690d6967e0",
    "lastHostUuid": "513f91482b20485fa9c465f01cfab761",
    "instanceOfferingUuid": "2a8c4b45602e49c087504bc2eab30056",
    "rootVolumeUuid": "a5e4cafa9e7442b4b53f34d778e0b83f",
    "platform": "Linux",
    "defaultL3NetworkUuid": "63fcc70caf1e4304a191ef353f931edd",
    "type": "UserVm",
    "hypervisorType": "KVM",
    "memorySize": 8.589934592E9,
    "cpuNum": 1.0,
    "allocatorStrategy": "LastHostPreferredAllocatorStrategy",
    "createDate": "Dec 27, 2016 1:36:20 PM",
    "lastOpDate": "Dec 27, 2016 1:36:20 PM",
    "state": "Running",
    "vmNics": [
      {
        "uuid": "4c5d0df7d24b4ed0a916c7234a300a20",
        "vmInstanceUuid": "b4f72e2b21864f08bcad44d5a49c04b1",
        "usedIpUuid": "8c42b3c07e674d1983b40de9de3117b3",
        "l3NetworkUuid": "63fcc70caf1e4304a191ef353f931edd",
        "ip": "192.168.1.10",
        "mac": "00:0c:29:bd:99:fc",
        "netmask": "255.255.255.0",
        "gateway": "192.168.1.1",
        "deviceId": 0.0,
        "createDate": "Dec 27, 2016 1:36:20 PM",
        "lastOpDate": "Dec 27, 2016 1:36:20 PM"
      }
    ],
    "allVolumes": [
      {
        "uuid": "a5e4cafa9e7442b4b53f34d778e0b83f",
        "name": "Root-Volume-For-VM-b4f72e2b21864f08bcad44d5a49c04b1",
        "primaryStorageUuid": "6a50909327944c3f8f3b4abc67b6791d",
        "vmInstanceUuid": "b4f72e2b21864f08bcad44d5a49c04b1",
        "diskOfferingUuid": "88553f01b39d480e80c782d59f42629b",
        "rootImageUuid": "62963a2a6a6b474cb329e2f2c34a3d88",
        "installPath": "/zstack_ps//rootVolumes/acct-36c27e8ff05c4780bf6d2fa65700f22e/vol-a5e4cafa9e7442b4b53f34d778e0b83f/a5e4cafa9e7442b4b53f34d778e0b83f.qcow2",
        "type": "Root",
        "format": "qcow2",
        "size": 1.073741824E11,
        "actualSize": 2.147483648E10,
        "deviceId": 0.0,
        "state": "Enabled",
        "status": "Ready",
        "createDate": "Dec 27, 2016 1:36:20 PM",
        "lastOpDate": "Dec 27, 2016 1:36:20 PM"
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
