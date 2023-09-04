# Jenkins

Jenkins是一款开源的持续集成（Continuous Integration）工具，具有自动化构建、测试和部署等功能。

持续集成的流程：

1. 开发人员每天进行代码提交至Git仓库。

2. 然后Jenkins最为持续集成工具，从Git仓库拉取代码到集成服务器，再配合JDK、Maven等软件完成代码编译、代码测试与审查、测试、打包 等任务。在这个过程中任意步骤出错，都会重新再执行一次整个流程。

3. 最后Jenkins将生成的jar或者war包分发到测试服务器或者生产服务器，供测试人员或用户访问应用。

![](https://github.com/Doing-code/guide/blob/main/image/jenkins_持续集成的流程.png)