# 配置 Maven 镜像

编辑 `settings.gradle.kts` ：

```
pluginManagement {  
    repositories {  
        maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin") }  
        maven { url = uri("https://maven.aliyun.com/repository/google") }  
        maven { url = uri("https://maven.aliyun.com/repository/central") }  
  
        google {  
            mavenContent {  
                includeGroupAndSubgroups("androidx")  
                includeGroupAndSubgroups("com.android")  
                includeGroupAndSubgroups("com.google")  
            }  
        }        
        mavenCentral()  
        gradlePluginPortal()  
    }  
}  
  
dependencyResolutionManagement {  
    repositories {  
        maven { url = uri("https://maven.aliyun.com/repository/google") }  
        maven { url = uri("https://maven.aliyun.com/repository/central") }  
  
        google {  
            mavenContent {  
                includeGroupAndSubgroups("androidx")  
                includeGroupAndSubgroups("com.android")  
                includeGroupAndSubgroups("com.google")  
            }  
        }        
        mavenCentral()  
    }  
}
```

`https://repo.aliyun.com/maven/`

备选：

腾讯云 (`https://mirrors.cloud.tencent.com/nexus/repository/maven-public/`) 
华为云 (`https://repo.huaweicloud.com/repository/maven/`)