在本例中，第三方app`我的应用`（官网`myapp.site`）想要请求用户数据（五种数据均请求），则可以在认证之前使用[参数发送API](https://github.com/HansBug/tongpao-auth/wiki/%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92API#%E5%8F%82%E6%95%B0%E5%8F%91%E9%80%81api---authssend_params)发送一个参数包
```json
{
	"redirect": "https://myapp.site/tongpao_login",
	"status": "233",
	"need_phone_number": true,
	"need_email": true,
	"need_personal": true,
	"need_school_info": true,
	"need_identification": true
}
```

发送后得到了如下的返回
```json
{
    "success": true,
    "token": "G9ldMJVKjcadylPq-l_3ZCaoD7Jiler_Mq2f6tr6teKxaLIXEIPLRssa1N4X77PVlGc"
}
```

则接下来应该打开地址`https://tongpao.qinix.com/auths/login?token=G9ldMJVKjcadylPq-l_3ZCaoD7Jiler_Mq2f6tr6teKxaLIXEIPLRssa1N4X77PVlGc`，进入同袍第三方应用授权界面

电脑端界面：

![同袍认证电脑端界面](http://tongpao.oss-cn-beijing.aliyuncs.com/pics/1fe3b7f6f3b84e669a81f18e443a756.png)

移动端界面（点击我知道了页面滚动至下方登录）：

![同袍认证移动端界面](http://tongpao.oss-cn-beijing.aliyuncs.com/pics/54f2f0ee9fd4881d0aa5374619160e2.png)

用户可以输入同袍账户密码或者使用同袍app扫描二维码进行登录（移动端不支持二维码登录）。

用户登录成功后，页面将自动进行重定向。假设用户数据的code为`94vec06-9mknZI2LL7-UrpFs0VpwTAXGTUGlv6RUwc-vlwDSfAn4fTNWivvv00SiLjDsqRT4Z4EG6Z1G1qZm9CvZM8C5xA`，则在本demo中重定向地址为`https://myapp.site/tongpao_login?code=94vec06-9mknZI2LL7-UrpFs0VpwTAXGTUGlv6RUwc-vlwDSfAn4fTNWivvv00SiLjDsqRT4Z4EG6Z1G1qZm9CvZM8C5xA&status=233`

最后，第三方app用code通过[数据取回API](https://github.com/HansBug/tongpao-auth/wiki/%E6%95%B0%E6%8D%AE%E4%BA%A4%E4%BA%92API#%E6%95%B0%E6%8D%AE%E5%8F%96%E5%9B%9Eapi---authsget_data)取回了该用户的数据（~~一般情况下同袍用户名等价于学号~~），形如
```json
{
    "success": true,
    "data": {
        "tongpao_username": "exciting",
        "phone_number": [
            "xxxxxxxxxxx"
        ],
        "email": "frog@1secondplus.cn",
        "real_name": "你懂的",
        "birthday": "1926-08-17",
        "gender": "男",
        "grade": 1947,
        "student_id": "1302xxxx",
        "college": "上海交通大学电机系",
        "major": "赛艇制造专业",
        "class_name": "1302xx",
        "identification": "210101192608176666"
    }
}
```

接下来，第三方app就可以使用得到的用户数据进行一系列接入操作（例如**同袍账号一键登录**，可以快速的依托于同袍的用户群和用户信息构建自己的用户群）
