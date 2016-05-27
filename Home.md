## 安装jenkins
[安装jenkins教程](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu)
### installation

    wget -q -O - https://jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
    sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
    sudo apt-get update
    sudo apt-get install jenkins

### upgrade
    sudo apt-get update
    sudo apt-get install jenkins

[哥哥的jenkins地址](http://45.32.54.208:8080/)

## jenkins 上android打包
1. 在jenkins上新建一个软件项目
1. 在源码管理中选择git（如果是github上的一定要填写URL，填写git@github.com 无法成功）
1. 在execute shell 中填写：

        chmod +x gradlew
        ./gradlew assembleDebug

    如

        ./gradlew assembleDebug 编译并打Debug包
        ./gradlew assemblexiaomiDebug 编译并打xiaomi的debug包，其他类似
        ./gradlew assembleRelease 编译并打Release的包
        ./gradlew assemblexiaomiRelease 编译并打xiaomi的Release包，其他类似
        ./gradlew installRelease Release模式打包并安装
        ./gradlew uninstallRelease 卸载Release模式包
1. 在jenkins上安装sdk
    [ubuntu14.04-command-line-install-android-sdk](https://gist.github.com/wenzhixin/43cf3ce909c24948c6e7)
1. 配置ANDROID_HOME和JAVA_HOME

        vim ~/.bashrc
        export PATH=${PATH}:$HOME/android-workspace/sdk/android-sdk-linux/platform-tools:$HOME/android-workspace/sdk/android-sdk-linux/tools
        export ANDROID_HOME=$HOME/android-workspace/sdk/android-sdk-linux/
        export JAVA_HOME=/usr/lib/jvm/default-java/
        source ~/.bashrc 使.bashrc文件生效

1. 如果jenkins读不到目录，则修改jenkins服务已root身份运行

        [jenkins as a root user](http://stackoverflow.com/questions/29926773/run-shell-command-in-jenkins-as-root-user)

    ubuntu : 

        vim /etc/default/jenkins

        JENKINS_NAME = $NAME 改为JENKINS_USER=root
        JENKINS_GRUOP=$NAME 改为 JENKINS_GROUP=root

  Then change the ownership of Jenkins home, webroot and logs：

        chown -R root:root /var/lib/jenkins
        chown -R root:root /var/cache/jenkins
        chown -R root:root /var/log/jenkins

  Restart Jenkins and check the user has been changed：

        service jenkins restart
        ps -ef | grep jenkins

1. apk包存放位置

        /var/lib/jenkins/workspace/testapp/app/build/outputs/apk

