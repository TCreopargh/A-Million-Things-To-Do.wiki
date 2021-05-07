前端给后端POST到/data/workgroup
```JSON
{
    "uuid": "String表示用户的UUID",
    "authToken": "用户Token"
}
需要先校验authToken的有效性再进行操作。
```
需要返回的是一个JSON数组，包含所有该用户参与的工作组：
```JSON
[
    {
        "groupId": "String",
        "groupName": "String"
    },
    ...
]
```