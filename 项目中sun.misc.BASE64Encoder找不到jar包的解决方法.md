项目中sun.misc.BASE64Encoder找不到jar包的解决方法 (2012-05-18 09:22:47)转载▼
标签： base64decoder sun misc eclipse jar it 	分类： JAVA
在MyEclipse中编写Java代码时，用到了BASE64Decoder，import sun.misc.BASE64Decoder；可是Eclipse提示：
Access restriction: The type BASE64Decoder is not accessible due to restriction on required library C:\Program
files\java\jre6\lib\rt.jar
Access restriction : The constructor BASE64Decoder() is not accessible due to restriction on required library C:\Program files\java\jre6\lib\rt.jar
解决办法：
在项目的Build path中先移除JRE System Library，再添加库JRE System Library，重新编译后就一切正常了。