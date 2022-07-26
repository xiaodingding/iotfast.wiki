# 接入配置
![image](https://user-images.githubusercontent.com/5170656/180959894-5ed5053d-2f10-4f1c-8ffa-2b08c6bad3e3.png)

# 用户名和密码
 用户名和密码都是1，可以在设备属性里面改。
# 上传数据的Topic
> /device/{deviceId}/report

# 数据内容
> {
    "deviceId": "123",
    "messageId":123,
    "time":"20220712 01:02:03",
    "property":{
        "tempure":23.2，
    }
    "event":{
        "hight":"当前温度值",
        "addr":"",
    } 
}