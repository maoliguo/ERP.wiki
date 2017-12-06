# receiptOfIn
***

标签：入库凭据接口
## Fields Dictionary:

1. [id]:Guid(32)，后台生成
2. [receiptOfInCode]:单号
3. [manager]：库管员
4. [customer]：入库人
5. [qualityControlStaff]：质检员
6. [createTime]：创建时间，后台生成

## New


**description:**  新增入库凭据

**url:** {{apiUrl}}receiptOfIn/new/{{version}}

**Method:** post

**params:** 

>>***sample***

`{`
    `"receiptOfIn": {`
        `"manager": "test1",`
        `"customer": "test1",`
    `},`
    `"listId": [`
        `{`
            `"id": "20D6B22692FD0D13A7D265CC56AB9764"`
        `},`
        `{`
            `"id": "20D6B22692FD0D13A7D265CC56AB9764"`
        `},`
        `{`
            `"id": "329ae5b56ddd469b96976d85b5c285c8"`
        `}`
    `]`
`}`

***json返回***
***存在***
{
    "errMsg": "",
    "errNo": 0,
    "data": {
        "receiptOfInId": "44f30d680e8c4f7c89761686fdebe7ab"
    }
}

* All
>**description:** 查询入库凭据
**url:** {{apiUrl}}receiptOfIn/all/{{version}}?take=100
**Method:** GET
**params:**{
take：[number]，***查询数***
skip：[null/number],***跳过数,默认为0***
}
>```
***返回json***
{
    "errMsg": "",
    "errNo": 0,
    "data": {
        "items": [
            {
                "index": 1,
                "id": "fcd8fc2a97084bc4a167fd8b1d01d793",
                "manager": "test1",
                "customer": "test1",
                "createTime": 1510299021992
            },
            {
                "index": 2,
                "id": "97a5b129b3de4a92aeac4427a56fe1a0",
                "manager": "test1",
                "customer": "test1",
                "createTime": 1510299241207
            },
            {
                "index": 3,
                "id": "6736f40dbb2c453ea5230e8f730c18d9",
                "manager": "test1",
                "customer": "test1",
                "createTime": 1510299375921
            },
            {
                "index": 4,
                "id": "9df47ce2944943dca6ed3bc9406039d6",
                "manager": "test1",
                "customer": "test1",
                "createTime": 1510299682623
            },
            {
                "index": 5,
                "id": "dbd7d17d6add46e2a479cf0f50b33963",
                "manager": "test2",
                "customer": "test2",
                "createTime": 1510539924893
            },
            {
                "index": 6,
                "id": "239044409c154e98b28506ee5d97c823",
                "manager": "test2",
                "customer": "test2",
                "createTime": 1510544927263
            },
            {
                "index": 7,
                "id": "66f3f82326434f55bcda089b00be51c2",
                "manager": "test2",
                "customer": "test2",
                "createTime": 1510552082617
            }
        ],
        "totalNum": 7
    }
}
>```

* listPcEntity  
>**description:** 获取同一个凭据下的构件
**url:** {{apiUrl}}receiptOfIn/listPcEntity/{{version}}
**Method:** get 
**params:**{
id: [string], ***receiptOfInid，必备条件***
}
>>**sample:**
url：{{apiUrl}}receiptOfIn/listPcEntity/{{version}}?id=97a5b129b3de4a92aeac4427a56fe1a0
> **返回Result:**
>```
{
    "errMsg": "",
    "errNo": 0,
    "data": {
        "items": [
            {
                "index": 1,
                "id": "00900dfb39e74e3d855d2989cbbd4f01",
                "pcTypeName": "fgds",
                "partitionName": null,
                "projectName": "完整项目名",
                "batchId": "e64d9c5ee28a4343b2046bb343fb63f3",
                "pcNumber": "001009",
                "topic": "已下单",
                "receiptOfInId": "97a5b129b3de4a92aeac4427a56fe1a0"
            },
            {
                "index": 2,
                "id": "0de801d7671840308bbb4e802e4250c4",
                "pcTypeName": "fgds",
                "partitionName": null,
                "projectName": "完整项目名",
                "batchId": "85fd93ee269f47f484bdc27fc05ab99f",
                "pcNumber": "001001",
                "topic": "已下单",
                "receiptOfInId": "97a5b129b3de4a92aeac4427a56fe1a0"
            }
        ],
        "totalNum": 2
    }
}
>```
* Require
>**description:**  根据条件查询构件类型根 
**url:** api/receiptofin/require/{{version}} 
**Method:** GET 
**params:** 
>>{ 
skip: [null/number], 
take: [number], 
upperLimit---lowerLimit: [null/number], ***时间段筛选 （name）***
manager:[null/string],***模糊筛选***
}





