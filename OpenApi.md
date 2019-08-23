# openAPI接入说明

### H5实例

    https://api.skyotc.io/#/pay              添加收款方式
    https://api.skyotc.io/#/payChoose        支付
    https://api.skyotc.io/#/payChooseSell    提现
    https://api.skyotc.io/#/payDetail        订单详情
    https://api.skyotc.io/#/setAppeal        申诉
    https://api.skyotc.io/#/appealDetail     申诉详情

### 签名流程
    第一步：构造规范化请求字符串
    
       请按照如下规则构造【规范化请求字符串】：
       api_Key=[api_key]&current_time=[current_time]&expire_time=[expire_time]&random=[random]
       
       其中：
       api_key：用户可在“API秘钥管理”中申请，或联系运营人员获取。
       expire_time：签名的有效期。
       current_time：您发出签名请求的时间 (UTC 时区) (UTC 时区) (UTC 时区) 。如：2017-05-11T16:22:06。在查询请求中包含此值有助于防止第三方截取您的请求。签名时，current_time需要小于expire_time。
       random：用户自行产生的一个10位无符号随机数。
       注意：expire_time和current_time需要以"uuuu-MM-dd'T'HH:mm:ss"格式添加并且进行 URI 编码。
       
       并对参数进行排序生成需要签名的字符串（java代码示例如下）：
        //签名所需参数
               StringBuilder sb = new StringBuilder(1024);
               //Map集合params中添加参数api_key、expire_time、current_time、random。
               //对params参数集合进行排序。
               SortedMap<String, String> map = new TreeMap<>(params);
               for (Map.Entry<String, String> entry : map.entrySet()) {
                   String key = entry.getKey();
                   String value = entry.getValue();
                   sb.append(key).append('=').append(urlEncode(value)).append('&');
               }
               //移除最后一个'&':
               sb.deleteCharAt(sb.length() - 1);
               //需要签名的字符串
               String payload = sb.toString();
               
        规范化请求字符串示例如下:
        api_key=e82945b9-cd44-wes55-9215-a4b023c868fb&current_time=2019-08-22T06%3A47%3A23&expire_time=2019-08-22T07%3A04%3A03&random=abcdwefasdfae
        
    第二步：生成签名
    
       将上一步得到的【规范化请求字符串】和 API 私钥【appSecretKey】作为两个参数，调用HmacSHA256哈希函数来获得哈希值。
       将此哈希值用base-64编码，得到的值作为此次接口调用的数字签名。
       hmacSha256 = Mac.getInstance("HmacSHA256");
       SecretKeySpec secKey =new SecretKeySpec(appSecretKey.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
       hmacSha256.init(secKey);
       byte[] hash = hmacSha256.doFinal(payload.getBytes(StandardCharsets.UTF_8));
       String signature = Base64.getEncoder().encodeToString(hash);
       
### api登录接口获取access_token

#### HTTP请求方式及地址

     GET http://api.skyotc.io/api/openApi/getSign
     
#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| signature | String | 必选 | 根据API_KEY和API_SECRET生成的签名，签名算法参见签名流程 |
| api_key | String | 必选 | 用户可在“API秘钥管理”中申请，或联系运营人员获取 |
| expire_time | String | 必选 | 签名的有效期，是一个符合 UNIX Epoch 时间戳规范的数值，单位为秒  |
| current_time | String | 必选 | 生成签名时的时间戳，单位为秒。非单次签名时，current_time需要小于expire_time。 |
| random | String | 必选 | 用户自行产生的一个10位无符号随机数  |

#### 具体获取Token完整请求示例如下：

    http://api.skyotc.io/api/openApi/getSign?random=abcdwefasdfae&api_key=e82945b9-cd44-4155-9215-a4b023c868fb&signature=mhdzPukPqQjr4h5GakgjVFXqc3gMZIqaFj6ydUySpyg%3D&expire_time=2019-08-22T06%3A56%3A13&current_time=2019-08-22T06%3A39%3A33
     
#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| success | String | 标识本次调用是否返回 |
| code | String | 本次调用返回code，一般为错误代码 |
| message | String | 本次调用返回的消息，一般为错误消息 |
| requestId | String | 请求Id |
| errorData | String | 调用失败返回的数据 |
| data | String | 返回的access_token |

    成功获取access_token的返回示例:
     {
     "success":true,
     "code":200,
     "message":"successful",
     "requestId":null,
     "errorData":null,
     "data":"eyJhbGciOiJIUzI1NiIsInwexfcaaaweIkpXVCJ9.eyJ1aWQiOiI5NjUxMTczNCIsImV4cCI6MTU5ODA3NzAyNywidXVpZCI6ImEyYWQ5YTFkYjk4MTQxODQ5ZDRlNjNjOGUwZGNjMzA3IiwiaWF0IjoxNTY2NDU0NjI3fQ.k5VE72UeaOESEMqMcRFlA_Ud02C958CvyqTB5VL6gKo"
     }
    请求错误码和错误信息:
    | code | message |
    | 60000 | APIKEY不存在 | 
    | 60001 | API签名错误 (考虑参数是否按顺序排列，参数名是否正确)| 
    | 60002 | 签名参数错误 (参数为NULL) | 
	
### MD5加密获取获取designate_user_au_md5

#### 获取designate_user_au_md5步骤
      
         SimpleDateFormat sdf = new SimpleDateFormat("yyy-MM-dd HH:mm:ss");
        String s = RadomUtils.randomUtils(true, 8, 8);
        String format = sdf.format(new Date());
        //要操作的用户Id
        String raw1 = "要操作的用户Id&"+format+"&"+s;
        //与要操作用户的授权关联Id
        String raw2 =  "授权关联Id&"+format+"&"+s;
        MessageDigest md = MessageDigest.getInstance("MD5");
        // 将字符串raw2转换为字节数组，再将转换字节数组转为16进制字符串。
        String result =PasswordEncoder.byteArrayToHexString(md.digest(raw2.getBytes("utf-8")));
        //再将字符串result与字符串raw1拼接得到字节数组并用base64进行加密生成designateUserAuMd5 。
        String designateUserAuMd5 = new String(Base64.encodeBase64((result +"," + raw1).getBytes()));

### 创建商户定向收款单（指定付款用户）  

#### HTTP请求方式及地址  

     POST http://api.skyotc.io/api/api/transfer/creatMerchantReceiptForDesignateUser

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 |生成方法见上文MD5加密获取designate_user_au_md5。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| receipt_amount | BigDecimal | 必选 | 收款数量 |
| otc_pay_coin | Integer | 必选 | OTC交易的付款货币（法币）。1:CNY/2:USD。目前仅支持CNY |
| is_success_redirect | Integer | 必选 | 请求完成后，是否重定向访问路径。0不需要重定向/1重定向至指定URL |
| is_auto_initiate_otc | Integer | 必选 | 可用余额不足时，是否自动发起OTC买入。1是/2否 |
| receipt_coin_id | Integer | 必选 | 必选收款币种编号 |
| payment_mode | Integer | 选填 | 收款方式 is_auto_initiate_otc=1时必填|
| consumer_real_name | String | 选填 | 买家真实姓名  is_auto_initiate_otc=1时必填  |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| success | String | 标识本次调用是否返回 |
| code | String | 本次调用返回code，一般为错误代码 |
| message | String | 本次调用返回的消息，一般为错误消息 |
| requestId | String | 请求Id |
| errorData | String | 调用失败返回的数据 |
| data | String | 收款单Id |

### 创建商户定向返款单

#### HTTP请求方式及地址  

     POST http://api.skyotc.io/api/api/transfer/creatMerchantReceiptForDesignateUser

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 生成方法见上文MD5加密获取designate_user_au_md5。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| otc_pay_coin | Integer | 必选 | OTC交易的付款货币（法币）。1:CNY/2:USD。目前仅支持CNY |
| bear_difference | Integer | 必选 | 商户是否承担用户卖出时，市场产生的差价(买一与实际卖出之间)。1承担/2不承担 |
| is_success_redirect | Integer | 必选 | 请求完成后，是否重定向访问路径。0不需要重定向/1重定向至指定URL |
| is_auto_initiate_otc | Integer | 必选 | 可用余额不足时，是否自动发起OTC买入。1是/2否 |
| return_coin_id | Integer | 必选 | 必选收款币种编号 |
| return_amount | BigDecimal | 必选 | 必选收款数量 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| success | String | 标识本次调用是否返回 |
| code | String | 本次调用返回code，一般为错误代码 |
| message | String | 本次调用返回的消息，一般为错误消息 |
| requestId | String | 请求Id |
| errorData | String | 调用失败返回的数据 |
| data | String | 返款单Id |

### 获取收款返款单

#### HTTP请求方式及地址  

     POST http://api.skyotc.io/api/api/merchantOrder/getMerchantOrder

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 生成方法见上文MD5加密获取designate_user_au_md5。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 |商家订单Id |

#### Response：

    请求成功返回示例:
    {
        "success": true,
        "code": 200,
        "message": "successful",
        "requestId": null,
        "errorData": null,
        "data": {
            "id": 238,
            "createTime": 1566459793000,
            "updateTime": 1566459794000,
            "deleteTime": 0,
            "merchantId": "96511733",
            "userId": "67297933",
            "amount": 200,
            "currency": 3,
            "orderType": 0,
            "isAutoInitiateOtc": 1,
            "otcPayCoin": 0,
            "bearDifference": null,
            "isSuccessRedirect": 0,
            "orderDetailId": "645979397527791",
            "merchantOrderId": "645979392845673",
            "turnover": 200,
            "status": 0,
            "isTransferLegalTender": 0
        }
    }
#### 返回参数data里面的字段说明如下
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| merchant_id | String | 商家id |
| user_id | String | 被关联的用户id |
| amount | BigDecimal | 交易数量 |
| currency | Integer | 交易币种 |
| order_type | Integer | 单据类型 0 收款 1返款 |
| is_auto_initiate_otc | Integer | 可用余额不足时，是否自动发起OTC买入。1是/0否 |
| otc_pay_coin  | Integer | OTC交易的付款货币（法币）。0:CNY/1:USD。目前仅支持CNY |
| bear_difference | Integer | 商户是否承担用户卖出时，市场产生的差价(买一与实际卖出之间)。1承担/2不承担 |
| is_success_redirect | Integer | 请求完成后，是否重定向访问路径。0不需要重定向/1重定向至指定URL |
| order_detail_id | String | 关联订单Id |
| merchant_order_id | String | 收返款单Id |
| turnover | BigDecimal | 交易额 |