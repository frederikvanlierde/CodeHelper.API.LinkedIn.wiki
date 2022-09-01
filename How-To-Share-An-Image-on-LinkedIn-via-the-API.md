## PRE-REQUISITES
1. Add the **CodeHelper.API.LinkedIn** Nuget Package to your Project
2. [Get your personal Access Code](https://github.com/frederikvanlierde/CodeHelper.API.LinkedIn/wiki/How-to-get-your-LinkedIn-Access-Token)
3. [Get your Author ID](https://github.com/frederikvanlierde/CodeHelper.API.LinkedIn/wiki/How-to-get-your-LinkedIn-Author-ID)

## CODE
```chsarp
 using CodeHelper.API.LinkedIn;

 string _imagePath = @"c:\\...";   //-- Path to your image to upload
 
 LinkedInHelper _helper = new() {AuthorID= "{AUTHORID}", AccessToken = "{YOURACCESSCODE}" };
 byte[] _image = File.ReadAllBytes(_imagePath );
 await _helper.ShareImage("Post Text Message", _image , VisibilityTypes.Public, "My Image Title", "MyImage Description");
```