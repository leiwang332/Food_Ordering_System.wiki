**API**

Product List
GET /product/list
 

 
return

{
    "code": 0,
    "msg": "sucessful",
    "data": [
        {
            "name": "desert",
            "type": 1,
            "foods": [
                {
                    "id": "123456",
                    "name": "pancake",
                    "price": 1.2,
                    "description": "delicious pancake",
                    "icon": "http://xxx.com",
                }
            ]
        },
        {
            "name": "sea food",
            "type": 2,
            "foods": [
                {
                    "id": "123457",
                    "name": "cat fish soup",
                    "price": 10.9,
                    "description": "very fresh and delicious",
                    "icon": "http://xxx.com",
                }
            ]
        }
    ]
}

Note:
the return "name", when you implement this in the java code, "name" is a very confusing word, we need to name it something like "categoryName", with not consistent with the return json file "name", we need to add  @JsonProperty("name")