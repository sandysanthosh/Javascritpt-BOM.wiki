Welcome to the Javascritpt-BOM wiki!


window:
->open the window in browser
->closed,document,length,screenx,screeny,status,top
->location
->print
 
window methods:
->alert,confirm,prompt,focus,blur,close,backward,forward
 
window open:
 
var b= window.open("", "", "width=200, height=100");
b.document.write("<p>A new window!</p>");
alert(b);
var c=window.blur();
alert(c);
 
Navigator:
->cookieEnabled;
->language
->appName
->javaEnabled
->geolocation
->online
->userAgent
