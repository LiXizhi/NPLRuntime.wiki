1. 安装xcode最新版本
2. 开发者账号申请步骤 https://www.jianshu.com/p/bfed828e6e2a
3. 安装cmake gui 最新版本 https://www.jianshu.com/p/7466c85d5d6b
4. 进入NPLRuntime/externals/boost/目录并执行build_ios_and_osx.sh脚本 自动下载并且编译boost 编译完成的boost在prebuild目录下可以自行移动到其他位置。 （添加代理可以加快进度）
5. 设置环境变量BOOST_ROOT 指向boost目录
6. 修改NPLRuntime/Platform/iOS/Info.plist文件的CFBundleURLName字段 改成自己的包名  不改包名可以跳过这步
7. 在NPLRuntime/Platform/iOS/下创建assets目录 然后把需要打包的资源文件（脚本 图片 pkg等等）放到assets目录下
8. 执行build_ios_os.sh脚本生成xcode工程 生成的工程在build/ios_os/
9. 打开工程 在工程的signing & capabilities下设置自己的开发者帐号和包名（每次运行cmake后都要设置一次） 要提交审核的话还需要自己在工程的info下设置bundle name和版本号 这方面的设置请自行搜索ios发布流程


