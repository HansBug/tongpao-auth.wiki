在[综述](https://github.com/HansBug/tongpao-auth/wiki/%E7%BB%BC%E8%BF%B0)中已经提到，出于安全考虑，数据的交互是有凭证要求的。

**需要在headers中设置`Tongpao-Auth-appid`值为你的appid，同时将`Tongpao-Auth-secret`设置为你的SecretKey。**

在发送请求之前请务必保证appid和SecretKey按照上述方法配置正确，且appid凭证状态正常。**配置异常时，将会返回`403`状态。**

## 参数发送API - /auths/send_params

将多个参数发送至服务器端进行暂存，并获取对应的访问凭证。

请求方法：`POST`

### 参数输入
* 将请求的body设置为需要输入的参数，要求必须是`JSON`格式

### 返回格式
* **success** ： `Boolean`格式，表示参数发送是否成功
* **token** ： `String`格式，仅success为`true`的时候存在，表示稍后的授权页面访问凭证，有效期10分钟。
* **error** ： `String`格式，仅success为`false`的时候存在，表示错误信息

### 注意事项
* 当body内的数据不是合法的`JSON`格式时，将会返回403错误
* 请注意，body内的数据格式为**字符类型**（但是必须是合法的json字符串）。

## 数据取回API - /auths/get_data

将暂存在服务器端的数据进行取回。

请求方法：`POST`

### 参数输入
* **code** ： `String`格式，用来取回数据结果的凭证

### 返回格式
* **success** ： `Boolean`格式，表示是否成功取出数据
* **data** ： `JSON`格式，仅success为`true`时存在，表示取出的数据
* **error** ： `String`格式，仅success为`false`时存在，表示错误信息

### 注意事项
* 该请求不需要像上一条一样严格为字符串请求，**直接发送参数即可**。（python requests中直接将参数放入data即可）
* **数据被成功取出后，服务器端将自动销毁数据和凭证**
* 当数据不存在时，将会返回`404`错误
