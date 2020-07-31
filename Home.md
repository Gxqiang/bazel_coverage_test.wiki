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





















参考资料：
github：https://github.com/bazelbuild/bazel
构建C++ ：https://docs.bazel.build/versions/master/tutorial/cpp.html

docker 环境：
机器：test@192.168.64.22   hello123 (黄区机器)
镜像：ubuntu:16.04



安装bazel：
1、依赖包安装
 apt install g++ unzip zip
apt-get install openjdk-8-jdk
2、执行安装
https://github.com/bazelbuild/bazel/releases 中获取对应版本的bazel-<version>-installer-linux-x86_64.sh，如bazel-2.0.0-installer-linux-x86_64.sh
chmod +x bazel-<version>-installer-linux-x86_64.sh
./bazel-<version>-installer-linux-x86_64.sh --user
通过--usr将bazel安装到$HOME/bin下
3、激活环境
export PATH="$PATH:$HOME/bin"

参考链接：https://docs.bazel.build/versions/master/install-ubuntu.html


调试示例：
目录结构：
|-- BUILD
|-- README.md
|-- WORKSPACE
|-- coverage
|   |-- BUILD
|   `-- genhtml.bzl
|-- gtest.BUILD
|-- lib
|   |-- BUILD
|   |-- hello-time.cc
|   `-- hello-time.h
|-- main
|   |-- BUILD
|   |-- hello-greet.cc
|   |-- hello-greet.h
|   `-- hello-world.cc
|-- run.sh
`-- test
    |-- BUILD
    `-- hello-test.cc



















含有coverage的optional(这里只列出调查时涉及到的)

--coverage_report_generator=<a build target label> default: "@bazel_tools//tools/test:coverage_report_generator"
Location of the binary that is used to generate coverage reports. This must currently be a filegroup that contains a single file, the binary. Defaults to '//tools/test:coverage_report_generator'.
Tags: changes_inputs, affects_outputs, loading_and_analysis

--coverage_support=<a build target label> default: "@bazel_tools//tools/test:coverage_support"
Location of support files that are required on the inputs of every test action that collects code coverage. Defaults to '//tools/test:coverage_support'.
Tags: changes_inputs, affects_outputs, loading_and_analysis


--[no]instrument_test_targets default: "false"
When coverage is enabled, specifies whether to consider instrumenting test rules. When set, test rules included by --instrumentation_filter are instrumented. Otherwise, test rules are always excluded from coverage instrumentation.
Tags: affects_outputs

--instrumentation_filter=<a comma-separated list of regex expressions with prefix '-' specifying excluded paths> default: "-/javatests[/:],-/test/java[/:]"
When coverage is enabled, only rules with names included by the specified regex-based filter will be instrumented. Rules prefixed with '-' are excluded instead. Note that only non-test rules are instrumented unless --instrument_test_targets is enabled.
Tags: affects_outputs



bazel coverage -s --instrument_test_targets=true --instrumentation_filter="/test[/:],/main[/:]" --combined_report=lcov   //...


https://stackoverflow.com/questions/46447218/using-bazel-to-generate-coverage-report/46527069#46527069
可以bazel实现
https://github.com/hchauvin/bazel-coverage-report
https://github.com/blaizard/cpp-async/blob/51d5d24a9f8c69482639161a0334c7cb0cb27247/tools/coverage/coverage.py
后接 genhtml

https://github.com/bazelbuild/rules_scala/blob/master/docs/coverage.md
官方自己的使用方法













load(":genhtml.bzl", "genhtml_report")

genhtml_report(
    testonly=True,
    name = "genhtmlreport",
    inputs = [
        "//:coverage_files",
        "//test:hello-test",
    ],
#    input = "//test:hello-test",
    output = ":result",
)





def _genhtml_report_impl(ctx):
    # Both the input and output files are specified by the BUILD file.
    files = []
    for input in ctx.files.inputs:
        files.append(input)

    out_file = ctx.outputs.output
    ctx.actions.run_shell(
        outputs = [out_file],
        inputs = depset(direct = files),
        arguments = [out_file.path],
        command = "cd /workspace/examples/cpp-tutorial/stage3 && genhtml -o ./coverage_report bazel-out/k8-fastbuild/testlogs/test/hello-test/coverage.dat | tee $1 ",
    )

genhtml_report = rule(
    implementation = _genhtml_report_impl,
    attrs = {
        "inputs": attr.label_list(allow_files = True, mandatory = True),
#        "input": attr.label(
#            default = Label("//:coverage_files"),
#            allow_single_file = True,
#            mandatory = True,
#            doc = "The file to transform",
#        ),
        "output": attr.output(doc = "The generated file"),
    },
    doc = "Transforms a coverage.dat file to html report.",
)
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