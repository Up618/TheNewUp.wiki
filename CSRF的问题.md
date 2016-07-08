# 难到标题不应该写在这里？
在调用$.ajax或者使用form进行post提交的时候，你可能会遇到403 Forbidden的错误
> HTTP Status 403 - Invalid CSRF Token 'null' was found on the request parameter '_csrf' or header 'X-CSRF-TOKEN'.   

解决方法如下:
在表单中加入<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
如[注册页面](https://github.com/Up618/TheNewUp/blob/master/src/main/webapp/login.ftl)
```html
<form id="up" action="./register" method="post" style="display:none;">
    <label class="sr-only" for="Username">Username</label>
    <input type="text" class="form-control" id="signup-username" name="username" placeholder="用户名" required>
    <label class="sr-only" for="Username">Username</label>
    <input type="text" class="form-control" id="signup-nickname" name="nickname" placeholder="昵称" required>
    <label class="sr-only" for="Password">Password</label>
    <input type="password" class="form-control" id="signup-password" name="password" placeholder="密码" required>
    <label class="sr-only" for="Password">Password</label>
    <input type="password" class="form-control" id="signup-passwordagain" name="passwordAgain" placeholder="请再次输入密码" required>
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
    <p class="warning-span" id="signup-warning"><span class="glyphicon glyphicon-remove" aria-hidden="true" style="float: left"></span></p>
    <p class="warning-p" id="signup-text"></p>
    <button class="btn btn-lg btn-primary btn-block sign-inup-button" onclick="signupcheck()">注册</button>
</form>
```
或者在$.ajax参数中加入headers如下[bootstrap.ftl](https://github.com/Up618/TheNewUp/blob/master/src/main/webapp/template/bootstrap.ftl)：
```javascript
var token = $("meta[name='_csrf']").attr("content"); //之前已经把对应的变量存入<head>的<meta>中
var header = $("meta[name='_csrf_header']").attr("content");
var headers = {};
headers[header] = token;
$.ajax({
  url: "<@s.url namespace="/api" action="pic-upload"/>",
  headers: headers,
  type: 'POST',
  data: fd,
  contentType:false,
  processData:false
});
```
晚些有空再说其中奥秘