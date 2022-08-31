From version v1.0.1, you can have a method GetAuthorID() available which will return your Author ID

## .Net
```csharp
 using CodeHelper.API.LinkedIn;
 
 LinkedInHelper _helper = new() {AccessToken = "{ACCESSTOKEN}" };
 string _id = await _helper.GetAuthorID();
```

## CURL
```curl
curl -H "Authorization: Bearer <ACCESSTOKEN>" \
"https://api.linkedin.com/v2/me?projection=(id)"
```
