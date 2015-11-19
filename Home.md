# Credmap Wiki
Welcome to the credmap wiki!

## Site Template
Here you will find the "site-template.xml" file which contains all possible tags that can be used in the XML file to perform a login on a website. A description of what each tag does can be found [below](https://github.com/lightos/credmap/wiki/#tags-description).

```xml
<properties>
	<name value="" />
	<description value="" />
	<login_url value="" />
	<valid_password value="" />
	<invalid_http_status value="" msg="" />
	<invalid_password value="" />
	<invalid_account value="" />
	<inactive_account value="" />
	<custom_search value="" regex="" />
	<captcha_flag value="" />
	<valid_response_header value="" type="" />
	<custom_response_header value="" msg="" />
	<headers value="" />
	<cookies value="" />
	<user_agent value="" />
	<username_or_email value="" />
	<email_exception value="" />
	<login_parameter value="" type="" />
	<password_parameter value="" type="" />
	<csrf_token_name value="" />
	<csrf_url value="" />
	<csrf_regex value="" />
	<csrf_setcookie_regex value="" />
	<csrf_start value="" />
	<csrf_end value="" />
	<data value="" />
	<multiple_params value="">
	    <param value="" regex="" type="" />
	    <param value="" regex="" type="" />
	    <param value="" regex="" type="" />
	</multiple_params>
</properties>
```  

## Tags Description
### Name
Set the name of the site to be tested. This name is displayed when using the --list arg.

### Description
Set a description of the site to be tested. This information will be displayed via an arg in a future version.

### Login_URL
Set the URL where the login request will be sent to.

**Example**  
> **XML**  
> ```xml
<login_url value="http://www.example.com/login.php" />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/bitbucket.org.xml#l4)*  
  
### Valid_Password
Set a string to be searched for in the login response when the supplied credentials are valid.

**Example**  
> **XML**  
> ```xml
<valid_password value="Sign Out" />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/github.com.xml#l5)*  
  
### Invalid_HTTP_Status
Set an HTTP status code to look for in the login response via the "value" attribute. If the specified status code is detected, the program will output "Credentials were incorrect.", unless a custom message is set via the "msg" attribute.

**Example**  
> **XML**  
> ```xml
<invalid_http_status value="503" msg="All of the servers are busy right now." />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/reddit.com.xml#l6)*  
  
### Invalid_Password
Set a string to be searched for in the login response when the supplied credentials are invalid.

**Example**  
> **XML**  
> ```xml
<invalid_password value="Invalid username/email or password" />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/ebay.com.xml#l5)*  
    
### Invalid_Account
Set a string to be searched for in the login response when the supplied user account does not exist on the website.

**Example**  
> **XML**  
> ```xml
<invalid_account value="There is no user by the name " />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/pinterest.com.xml#l7)*  
    
### Inactive_Account
Set a string to be searched for in the login response when the supplied user account has been disabled or is not active on the website.

**Example**  
> **XML**  
> ```xml
<inactive_account value="Your account is inactive." />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/pastebin.com.xml#l6)*  
  
### Custom_Search
Set a custom REGEX to be searched for in the login response. The "value" attribute is used to set the message that will be displayed on the console and the "regex" attribute to specify the REGEX pattern to match.

**Example**  
> **XML**  
> ```xml
<custom_search value="Temporary server internal error." regex="Internal\sError\.\sPlease\stry\sagain\slater\." />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/en.wikipedia.org.xml#l9)*  
  
### Captcha_Flag
Set a string to be searched for in the login response when a captcha has been detected.

**Example**  
> **XML**  
> ```xml
<captcha_flag value="Please fill out a captcha." />
```  
> *[Reference](https://github.com/lightos/credmap/blob/master/websites/amazon.com.xml#l9)*  
  
### Valid_Response_Header
Set a string to be searched for in the headers, and cookies when a valid login is performed. The specified string to look for is set via the "value" attribute which can be a normal string or a REGEX pattern. The "type" attribute must be set to "regex" for REGEX matching.

**Examples**  
> **HTTP Response**  
> `Set-Cookie: session="zmj8otarj3rljdlq3n3p9i2ci1"; path=/; domain=.example.com`  

> **XML (Normal Search)**
```xml
> <valid_response_header value="session=" />
```  

> *[Reference](https://github.com/lightos/credmap/blob/master/websites/skype.com.xml#l6)*  
  
> **XML (REGEX search)**
> ```xml
<valid_response_header value="session=&quot;[^&quot;]+&quot;" type="regex" />
```  

> *[Reference](https://github.com/lightos/credmap/blob/master/websites/skype.com.xml#l6)*  
  
### Custom_Response_Header
Set a custom message to be displayed when a specified header is detected in the login response. The custom message is specified via the "msg" attribute and the header to look for is specified via the "value" attribute.

> **HTTP Response Header**  
> `Set-Cookie: USERSESSION=zmj8otarj3rljdlq3n3p9i2ci1; path=/; domain=.example.com`  

> **Example**  
> __XML__  
> ```xml
<custom_response_header value="USERSESSION" msg="The provided user exists, but the password was incorrect!" />
```    

> *[Reference](https://github.com/lightos/credmap/blob/master/websites/imgur.com.xml#l8)*
  
### Headers
Set additional headers to be sent with the login request. Each header should be separated by a semi-colon.

> **HTTP Request Header**  
> ```
X-Requested-With: XMLHttpRequest;
Referer: https://example.com/log_in
```  

> **Example**  
> __XML__  
> ```xml
<headers value="X-Requested-With=XMLHttpRequest;Referer=https://example.com/log_in" />
```  

> *[Reference](https://github.com/lightos/credmap/blob/master/websites/vimeo.com.xml#l7)*
  
### Cookies
Set additional cookies to be sent with the login request. Each cookie should be separated by an ampersand.

> **HTTP Request Header**  
> `Cookies: locale=en_US; path=/; domain=.example.com`  

> **Example**  
> __XML__  
> ```xml
<cookies value="locale=en_US" />
```  

> *[Reference](https://github.com/lightos/credmap/blob/master/websites/facebook.com.xml#l8)*  

### User_Agent
Specify a user-agent to be used only for the specific website.

> **HTTP Request Header**  
> `Cookies: locale=en_US; path=/; domain=.example.com`  

> **Example**  
> __XML__  
> ```xml
<user_agent value="Mozilla/4.0 (compatible; MSIE 4.0; Windows 98 )" />
```  

### Username_Or_Email
Specify if the website uses a "username", "email" or "both" for login.

> **Example**  
> __XML__  
> ```xml
<username_or_email value="both" />
```  

> *[Reference](https://github.com/lightos/credmap/blob/master/websites/groupon.com.xml#l9)*  
