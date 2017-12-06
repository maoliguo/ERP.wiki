* All
>**description:** 查询所有构件类型根 
**url:** api/pcroot/all/{{version}} 
**Method:** GET 
**params:** 
>>{ 
skip: [null/number], ***跳过数量***
take: [number], ***返回数量***
}

* Require
>**description:**  根据条件查询构件类型根 
**url:** api/pcroot/require/{{version}} 
**Method:** GET 
**params:** 
>>{ 
skip: [null/number], 
take: [number], 
keyword: [null/string], ***模糊查询 （name，id）***
deleted:[null/number],***1为删除，0为未删除***
}
* New
>**description:** 新建构件类型根
**url:** api/pcroot/new/{{version}} 
**Method:** POST 
**params:**
>>{ 
name:[string] (50), ***验重***
order:[null/number] 
}
**返回json数据**
***正确***
{
    "ErrMsg": "",
    "ErrNo": 0,
    "data": {
        "pcRootId": "cf08343588b84f16a5da18fc053d3638",
        "affectnum": 1
    }
}
***错误***
{
    "ErrMsg": "添加失败，已存在的name",
    "ErrNo": 130,
    "data": "null"
}

* Modify
>**description:** 修改构件类型根 
**url:** api/pcroot/modify/{{version}} 
**Method:** PUT 
**params:**
>>{ 
id:[string] (32), ***验存在***
name:[string] (50), ***验重***
order:[null/number]，
deleted:[null/boolean], ***true/false***
}
**返回json数据**
***正确***
{
    "ErrMsg": "",
    "ErrNo": 0,
    "data": {
        "pcRootId": "cf08343588b84f16a5da18fc053d3638",
        "affectnum": 1
    }
}
***错误***
{
    "ErrMsg": "不存在的构件类型",
    "ErrNo": 228,
    "data": "null"
}
* Remove
>**description:** 删除构件类型根 
**url:** api/pcroot/remove/{{version}} 
**Method:** DELETE 
**params:**
>>{ 
id:[string] (32), 
}
**返回json数据**
***正确***
{
    "ErrMsg": "",
    "ErrNo": 0,
    "data": {
        "pcRootId": "cf08343588b84f16a5da18fc053d3638",
        "affectnum": 1
    }
}
***错误***
{
    "ErrMsg": "类型已删除",
    "ErrNo": 269,
    "data": "null"
}



