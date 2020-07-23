1、熟悉bazel，记录bazel环境搭建流程;  
2、确定bazel coverage方法以及各种环境依赖，OS使用centos;  
3、编写简单的脚本，跑同bazel coverage test流程。  


参考资料：  
github：https://github.com/bazelbuild/bazel  
docker ：https://docs.bazel.build/versions/master/bazel-container.html  
构建C++ ：https://docs.bazel.build/versions/master/tutorial/cpp.html  

docker 环境搭建：  
镜像：centos 7.6  

更换阿里镜像源(可以跳过)：https://developer.aliyun.com/article/704987  

安装bazel：  
curl -o /etc/yum.repos.d/vbatts-bazel-epel-7.repo https://copr.fedorainfracloud.org/coprs/vbatts/bazel/repo/epel-7/vbatts-bazel-epel-7.repo  
yum install bazel3  
参考链接：https://docs.bazel.build/versions/master/install-redhat.html  


bazel教程：https://docs.bazel.build/versions/master/tutorial/cpp.html#before-you-begin  
Building a C++ Project    
设置workspace  
通过在某个目录中创建一个名为WORKSPACE的空文件，将该目录指定为Bazel的WORKSPACE 。当Bazel构建项目时，所有的输入和依赖项都必须在同一个WORKSPACE中。驻留在不同worksapce中的文件相互独立，除非链接。  
一个或多个BUILD文件，这些文件告诉Bazel如何构建项目的不同部分。（工作区中包含BUILD文件的目录是一个包。）  

了解BUILD文件  
待 ~~汉化~~ 补充  



逐步深入了解：  
1、https://docs.bazel.build/versions/master/cpp-use-cases.html  
2、learn more about working with local and remote repositories.     
        https://docs.bazel.build/versions/master/external.html  
3、learn more about Bazel. （短时间内应该看不完）  
        https://docs.bazel.build/versions/master/rules.html  