## Lambda
### **Android studio 3.0 以下**
  lamdba会导致butterknife注解不可用，引入Jack编译工具后需导入第三方插件retrolambda
### **Android studio 3.0 以上**
  studio自带支持lamdba插件包,所以只需在build/gradle中设置
``android {``
  ``compileOptions {``
        ``//设置JDK1.8``
        ``sourceCompatibility JavaVersion.VERSION_1_8``
        ``targetCompatibility JavaVersion.VERSION_1_8``
    ``}``
``}``
### 且无需引入Jack编译工具