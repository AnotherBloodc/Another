# 图片转换Base64

编码：`Base64Util.encode(FileUtil.readFileByBytes(图片链接));`

解码：`byte[] imageBytes = Base64.getDecoder().decode(Base64编码);`

保存为图片

```java
//指定图片的路径，带上图片的名字
String filePath = "D:\\face\\imagedb\\image." + text+"."+(faceData.getText()+1)+ ".jpg";
try (FileOutputStream fos = new FileOutputStream(filePath)) {
	//保存为图片
    fos.write(imageBytes);
}
```

> 以上代码需导入

‍
