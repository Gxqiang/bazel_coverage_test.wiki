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


执行如下命令，获取代码覆盖率结果

bazel coverage -s --instrument_test_targets=true --instrumentation_filter="/test[/:],/main[/:]" --combined_report=lcov   //... 
genhtml -0 ./coverage_result  ./bazel-out/_coverage/_coervage_report.dat

注意事项：
1、test目录下为基于gtest编写的测例，使用bazel coverage 启动代码覆盖率测试必须含有测试项，如本示例中的cc_test，否则bazel不会启动代码覆盖测试。
2、bazel coverage自动分析代码覆盖率结果，但是对gcov版本有要求，gcov需要有-i选项。
3、注意参数--instrument_test_targets，--instrumentation_filter，--instrument_test_targets=true表明统计结果时包含测试代码，--instrumentation_filter用于屏蔽一些不想统计的代码。详细说明参考bazel的参数介绍。


相关依赖：
1、bazel_tools
2、remote_coverage_tools
3、gtest
4、remote_coverage_tools/     remote_java_tools_darwin/  remote_java_tools_linux/   remote_java_tools_windows/ remotejdk11_linux/  

拓展：
查找资料时有人提到可以将genhtml的步骤写成rules，只需执行bazel coverage -s --instrument_test_targets=true --instrumentation_filter="/test[/:],/main[/:]" --combined_report=lcov   //... 即可以得到html结果。（https://stackoverflow.com/questions/46447218/using-bazel-to-generate-coverage-report/46527069#46527069 ）
但是网上未找到实现方法，官方给出的使用方法是bazel coverage 得到。dat文件后，调用genhtml作转换（https://github.com/bazelbuild/rules_scala/blob/master/docs/coverage.md ）。
github上搜索大多数用法都与官方相同，如
https://github.com/hchauvin/bazel-coverage-report  
https://github.com/blaizard/cpp-async/blob/51d5d24a9f8c69482639161a0334c7cb0cb27247/tools/coverage/coverage.py 
所以这里采用官方相同的用法。



含有coverage的optional(这里只列出调查时涉及到的)  

--coverage_report_generator=<a build target label> default: "@bazel_tools//tools/test:coverage_report_generator"  
Location of the binary that is used to generate coverage reports. This must currently be a filegroup that contains a single file, the binary. Defaults to '//tools/test:coverage_report_generator'.  
Tags: changes_inputs, affects_outputs, loading_and_analysis  

--coverage_support=<a build target label> default: "@bazel_tools//tools/test:coverage_support"  
Location of support files that are required on the inputs of every test action that collects code coverage. Defaults to '//tools  /test:coverage_support'.  
Tags: changes_inputs, affects_outputs, loading_and_analysis  


--[no]instrument_test_targets default: "false"  
When coverage is enabled, specifies whether to consider instrumenting test rules. When set, test rules included by --instrumentation_filter  are instrumented. Otherwise, test rules are always excluded from coverage instrumentation.  
Tags: affects_outputs  

--instrumentation_filter=<a comma-separated list of regex expressions with prefix '-' specifying excluded paths> default: "-/javatests[/:],-/test/java[/:]"  When coverage is enabled, only rules with names included by the specified regex-based filter will be instrumented. Rules prefixed with '-' are excluded instead. Note that only non-test rules are instrumented unless --instrument_test_targets is enabled.  
Tags: affects_outputs  



bazel coverage -s --instrument_test_targets=true --instrumentation_filter="/test[/:],/main[/:]" --combined_report=lcov   //...  


 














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