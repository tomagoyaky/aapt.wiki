# Welcome to the custom－aapt wiki!
>这个项目是为了在编译阶段将资源名称进行混淆，用来缩小apk包体积  
>项目根据官方源码下载而来，版本为android4.4，依赖于源码环境，不能独立编译
>项目参考:  
 * [Android插件化开发之OpenAtlas资源打包工具补丁aapt的编译](http://blog.csdn.net/sbsujjbcy/article/details/47778879)  
 * [如何修改android aapt源码实现自定义package ID](http://blog.chinaunix.net/uid-28764633-id-5395048.html)  
 * [美团Android资源混淆保护实践](http://www.cnblogs.com/jhj117/p/4894767.html)  
 * Proguard源码Obfuscation部分命名规则  

***

## 0x01 aapt源码的位置
`$cd WORKING_DIRECTORY/frameworks/base/tools/aapt`
## 0x02 aapt编译后生成的位置(相对于aapt源码目录)
`$ll ../../../../out/host/linux-x86/obj/EXECUTABLES/aapt_intermediates/`
## 0x03 源码修改
`$vi WORKING_DIRECTORY/frameworks/base/tools/aapt/Main.cpp`  
> 这里对分析步骤做个记录，从main函数开始:  
> main()->handleCommand()->doPackage()->buildResources()  

```cpp
status_t buildResources(Bundle* bundle, const sp<AaptAssets>& assets){
    sp<AaptGroup> androidManifestFile = assets->getFiles().valueFor(String8("AndroidManifest.xml"));
    status_t err = parsePackage(bundle, assets, androidManifestFile){
        sp<AaptFile> file = grp->getFiles().valueAt(0);
        ResXMLTree block;
        status_t err = parseXMLResource(file, &block);
        ...
        makeFileResources(bundle, assets, &table, layouts, "layout");
        ...
    };
}
static status_t makeFileResources(Bundle* bundle, const sp<AaptAssets>& assets,
     ResourceTable* table,
     const sp<ResourceTypeSet>& set,
     const char* resType)
{
    String8 type8(resType);
    String16 type16(resType);

    bool hasErrors = false;

    ResourceDirIterator it(set, String8(resType));
    ssize_t res;
    while ((res=it.next()) == NO_ERROR) {
        if (bundle->getVerbose()) {
            printf("    (new resource id %s from %s)\n",
                   it.getBaseName().string(), it.getFile()->getPrintableSource().string());
        }
        String16 baseName(it.getBaseName());
        const char16_t* str = baseName.string();
        const char16_t* const end = str + baseName.size();
        while (str < end) {
            if (!((*str >= 'a' && *str <= 'z')
                    || (*str >= '0' && *str <= '9')
                    || *str == '_' || *str == '.')) {
                fprintf(stderr, "%s: Invalid file name: must contain only [a-z0-9_.]\n",
                        it.getPath().string());
                hasErrors = true;
            }
            str++;
        }
        String8 resPath = it.getPath();
        resPath.convertToResPath();

        String8 obfuscationName;
        String8 obfuscationPath = getObfuscationName(resPath, obfuscationName);

        table->addEntry(SourcePos(it.getPath(), 0), String16(assets->getPackage()),
                        type16,
                        baseName, // String16(obfuscationName),
                        String16(obfuscationPath), // resPath
                        NULL,
                        &it.getParams());
        assets->addResource(it.getLeafName(), obfuscationPath/*resPath*/, it.getFile(), type8);
    }

    return hasErrors ? UNKNOWN_ERROR : NO_ERROR;
}
```
## 0x04 编译命令
`make aapt`
## 0x05 部署说明
1. 脚本部署  
`python patchApplay.py {Your_Android_SDK_Home_Path}`
2. 手动部署  
`将{Your_Android_SDK_Home_Path}目录中的aapt进行备份后，把aapt拷贝至{Your_Android_SDK_Home_Path}/build-tools/{SDK_Version}/目录下。注意：{SDK_Version}一定要和编译的时候选择的targetVersion保持一致`