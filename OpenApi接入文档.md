
# openAPI接入说明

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

     GET https://skyotc.io/openApi/getSign
     
#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| signature | String | 必选 | 根据API_KEY和API_SECRET生成的签名，签名算法参见签名流程 |
| api_key | String | 必选 | 用户可在“API秘钥管理”中申请，或联系运营人员获取 |
| expire_time | String | 必选 | 签名的有效期，是一个符合 UNIX Epoch 时间戳规范的数值，单位为秒  |
| current_time | String | 必选 | 生成签名时的时间戳，单位为秒。非单次签名时，current_time需要小于expire_time。 |
| random | String | 必选 | 用户自行产生的一个10位无符号随机数  |

#### 具体获取Token完整请求示例如下：

    https://skyotc.io/openApi/getSign?random=abcdwefasdfae&api_key=e82945b9-cd44-4155-9215-a4b023c868fb&signature=mhdzPukPqQjr4h5GakgjVFXqc3gMZIqaFj6ydUySpyg%3D&expire_time=2019-08-22T06%3A56%3A13&current_time=2019-08-22T06%3A39%3A33
     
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
        String raw1 = "用户ID&"+format+"&"+s;
        String raw2 =  "449b993285134e8db08ee7705aa3a905&"+format+"&"+s;
        PasswordEncoder encoder = new PasswordEncoder();
        String sign_tmp = encoder.encode(raw2);//加密密码
        String sign = Base64Utils.encode((sign_tmp +"," + raw1).getBytes());

### 创建商户定向收款单（指定付款用户）  

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/transfer/creatMerchantReceiptForDesignateUser

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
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

     POST https://skyotc.io/api/transfer/creatMerchantReturnForDesignateUser

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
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

     POST https://skyotc.io/api/merchantOrder/getMerchantOrder

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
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

### 更新子订单订单状态

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/order/updateOrderDetailOrderStatus

#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 | 商家订单id |
| payment_mode | String | 必选 | 订单支付方式 |
| order_detail_status | Integer | 必选 | 订单状态 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| data | String | 1为成功 |

### 设置订单（卖）的收款方式

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/order/setOrderDetailSellPayment
     
#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 | 商家订单id |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| data | String | success为成功 |

### 设置订单（买）的收款方式

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/order/setOrderDetailPurchasePayment
    
#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 | 商家订单id |
| payment_buy | Integer | 必选 | 买家支付方式 |
| consumer_real_name | String | 必选 | 付款人真实姓名 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| data | String | success为成功 |

### 取消子订单

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/order/cancelOrderDetail
    
#### Request：

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| data | String | success为成功 |


### 插入投诉单
  
#### HTTP请求方式及地址  

     POST https://skyotc.io/api/handbill/insertHandbillByOrderDetailId
     
#### Request:
| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 | 收返款单编号 |
| proposal_code | String | 必选 | 订单编号 |
| proposal_detail | String | 必选 | 申诉描述 |
| proposal_reason | Integer | 必选 | 申诉原因 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | String | true为请求成功 |

### 撤销投诉单（申诉方）

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/handbill/cancelHandbillByUser

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 | 收返款单编号 |
| proposal_code | String | 必选 | 订单编号 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | String | 1为请求成功 |

### 获取投诉单信息（申诉方）

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/handbill/getCurrentHandbillByDetailId

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| merchant_order_id | String | 必选 | 收返款单编号 | 
| proposal_code | String | 必选 | 订单Id |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| proposal_code | String   |  订单Id  |
| proposer | String       | 工单发起人 |
| oppo_side | String       | 工单关联人 |
| proposal_type | String   | 申诉人类型 |
| oper_type | Integer      | 操作类型 0.强制放币（已仲裁） 1.撤销工单 （已撤销）2.取消订单 （已仲裁）3.待处理 |
| oper_detail | String      | 操作描述 |
| proposal_reason | Integer | 申诉类型 |
| proposal_detail | String  | 申诉描述 |
| proposal_code | String     | 订单Id |
| status | Integer          | 订单状态 |
| source_platform | String   | 来源平台 |

### 插入消息记录 

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/notice/insertNoticeMsg

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| notice_type | String | 必选 | 消息类型:1.聊天室(chat_room)2.系统通知(sys_notice)3.客服消息(custs_notice) /
| biz_bill_code | String | 必选 | 业务单据唯一标识 |
| provider | String | 必选 | 消息提供方:1.系统通知（SYSTEM）2.买家 3.卖家 |
| consumer | String | 必选 | 消息消费方 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | String | 1为插入消息成功 null为失败 |

### 聊天室上传图片

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/notice/sendchatRoomImgMsg

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| notice_type | String | 必选 | 消息类型:1.聊天室(chat_room)2.系统通知(sys_notice)3.客服消息(custs_notice) /
| biz_bill_code | String | 必选 | 业务单据唯一标识 |
| provider | String | 必选 | 消息提供方:1.系统通知（SYSTEM）2.买家 3.卖家 |
| consumer | String | 必选 | 消息消费方 |
| message | String | 必选 | 消息体 |      todo:multipartFile得来

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | String | successful为插入消息成功 null为失败 |


### 提醒卖家

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/notice/noticeProviderSell

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| merchant_order_id | String | 必选 | 收返款单编号 | 

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | String | true为请求成功 |

### 第三方授权关联-查询注册并关联

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/authorize/register

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| user_name | String | 必选 | 授权关联的用户名 |
| tel_number | String | 选填 | 授权关联的用户的手机号 |
| area_code | String | 选填 | 手机区号，如果填写手机号，这必须要填写手机区号如+86 |
| api_key | String | 必选 | 申请的ApiKey |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | Map | appId-第三方应用Id authorizeId-授权关联Id |

### 第三方授权关联-查询关联

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/authorize/getAuthorize

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |
| user_name | String | 必选 | 授权关联的用户名 |
| tel_number | String | 选填 | 授权关联用户的手机号 |
| password | String | 必选 | 授权关联用户的密码 |
| area_code | String | 选填 | 手机区号，如果填写手机号，这必须要填写手机区号如+86 |
| api_key | String | 必选 | 申请的ApiKey |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | Map | appId-第三方应用Id authorizeId-授权关联Id |

### 查询收款方式列表

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/payment/getPaymentMethodList

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| user_id | String | 用户id |
| payment_type | Integer | 收款方式 |
| account_number | String | 收款账号 |
| name | String | 收款账号名称 |
| payment_addr | String | 二维码或开户地址 |
| remarks | String | 二维码解码或开户银行 |
| status | Integer | 状态 |
| is_active | Integer | 是否激活 |

### 添加/更新收款方式

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/payment/addOrUpdatePayment

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| account_number | String | 必选 | 收款账户 |
| is_active | Integer | 选填 | 是否激活 |
| name | String | 必选 | 收款账户名称 |
| payment_addr | String | 选填 | 二维码或开户地址（二维码调用addBase64Image获取filePath） |
| remarks | String | 选填 | 二维码解码或开户银行（二维码调用addBase64Image获取fileDecode） |
| payment_type | Integer | 必选 | 收款类型：1-支付宝 2-微信 3-银行卡 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | String | true表示成功|

### 获取二维码和二维码解码

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/payment/addBase64Image

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| file | String | 必选 | 文件 |
| fileGenre | String | 必选 | 文件类型 |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| date | Map | filePath：对应请求中二维码字段，fileDecode：对应请求中二维码解码字段|


### 获取订单详情

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/orderGet/getOrderDetailAllInfo

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| order_detail_id | String | 必选 | 查询订单Id |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| data | Map | 结果集map |

### 根据商家订单Id获取订单详情

#### HTTP请求方式及地址  

     POST https://skyotc.io/api/orderGet/getOrderDetailAllInfoByMerchantOrderId

#### Request:

| 参数 | 类型 | 是否必选 | 描述 |
| --- | --- | --- | --- |
| access_token | String | 必选 | 会话Token。通过api登录接口获取 |
| designate_user_au_md5 | String | 选填 | 根据授权关联账号的openUID和authorizationID生成的加密MD5，签名算法参见 [MD5加密签名]。选填，如果填写则操作所属该账号的信息，反之则操作access_token所属账号的信息。 | 
| merchant_order_id | String | 必选 | 商家订单id |

#### Response：

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| data | Map | 结果集map |

