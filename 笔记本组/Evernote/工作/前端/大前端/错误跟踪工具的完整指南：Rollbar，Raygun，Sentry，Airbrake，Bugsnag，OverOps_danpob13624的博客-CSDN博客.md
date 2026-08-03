---
source: https://blog.csdn.net/danpob13624/article/details/106778360
---

文章标签： [大数据](https://so.csdn.net/so/search/s.do?q=%E5%A4%A7%E6%95%B0%E6%8D%AE&t=blog&o=vip&s=&l=&f=&viparticle=) [python](https://so.csdn.net/so/search/s.do?q=python&t=blog&o=vip&s=&l=&f=&viparticle=) [java](https://so.csdn.net/so/search/s.do?q=java&t=blog&o=vip&s=&l=&f=&viparticle=) [编程语言](https://so.csdn.net/so/search/s.do?q=%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80&t=blog&o=vip&s=&l=&f=&viparticle=) [人工智能](https://so.csdn.net/so/search/s.do?q=%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD&t=blog&o=vip&s=&l=&f=&viparticle=)

**Rollbar vs Raygun vs Sentry vs Airbrake vs Bugsnag vs OverOps**

我们都希望我们的应用程序尽可能平稳地运行，但并非总是如此。 一旦应用程序启动并运行，我们需要知道是否以及何时引发错误或异常。 这就是为什么市场上有许多错误跟踪工具的原因。

什么是错误跟踪工具？ 您实际上可以做什么？ 这些工具之间有什么区别？ 这些问题的答案以及其他一些相关的问题在下面的文章中都在等您。 准备解决一些错误。

## 错误跟踪工具可以挽救

快速且频繁地部署可能会在我们的应用程序中引入错误，异常和错误，最好在用户使用之前识别它们。

我们已经清除了[较旧的错误跟踪工具，](https://www.javacodegeeks.com/2014/09/5-error-tracking-tools-java-developers-should-know.html)以了解它们在过去几个月中如何演变，升级和更改。 我们已经指出了一些关键功能，价格和特殊添加，因此您将知道哪一个适合您。

将一些新工具与旧工具混合使用，我们就需要知道当前的错误跟踪工具：

## 1.

错误跟踪和监视工具为“所有语言的所有应用程序”提供了完整的错误监视。 它捕获异常的堆栈跟踪和日志文件的消息，这些消息发送到Rollbar的仪表板中。

仪表板显示您的应用程序（或项目，如Rollbar所称）中所有新的和重新激活的错误，可以通过出现图查看。 详细视图包括每个错误发生了多少次，受此错误影响的唯一IP的数量以及是否严重。

尽管Rollbar可以捕获任何未捕获的错误，但是如果您也想捕获捕获的异常，则必须手动将其发送到仪表板。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.6.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/Rollbar-Dashboard.png)

Rollbar的仪表板

### 支持的语言和框架

Rollbar支持的语言很长，包括JavaScript，Angular，Node.js，Python，Ruby，Django，PHP，Clojure，.NET，Android，iOS，Haskell，Drupal，Rails等。

在Java方面，您将需要使用java-rollbar，这是一组Maven模块，该模块允许以任何可以使用Java的方式向Rollbar报告问题。 值得一提的是，Java支持仍在开发中，Rollbar指出该库是由“ [比C语言要好得多的人](https://rollbar.com/docs/notifier/rollbar-java/)编写的”。

### 特征

**Rollbar Zero**是引起我们注意的一件事。 就像清空电子邮件的概念一样，该公司鼓励您仔细检查并“清除”所有发生的错误。 您可以将已知的某些项目静音或隐藏，定义每个错误的严重性，并在错误再次发生时得到通知。 可以将每个错误发送给团队成员进行处理，从而使仪表板保持清洁且无错误。

如果要通过系统查看错误，则“ **重播”**会重新生成GET请求，其中包含相同的URL，标头，Cookie和其他再现该请求所需的信息。 另外，通过“ **人员跟踪”** ，您可以查看感兴趣的每个用户的事件历史记录。

### 整合方式

* 数据狗

* 浮坞
* Github
* 帮助侦察员
* 登录
* Logstash
* Mailgun
* PagerDuty
* 松弛
* 特雷洛
* 网络挂钩

### 价钱

免费版本每月最多可提供5,000个Rollbar活动，对于一个小型项目来说足够了。 接下来的定价步骤是$ 49 /月，$ 149 /月，$ 299 /月和$ 599 /月，具体取决于您感兴趣的事件数量。
**底线：** Rollbar为多种语言和框架提供了令人印象深刻的产品，这很不错，但是它需要进行一些代码更改才能工作，这可能给您带来麻烦。

## 2.

Raygun提供2种服务：真实用户监视（aka Pulse）和崩溃报告。 Pulse监视会话，性能问题和瓶颈，每一个都有一个选项，可以在代码中发生警报时设置警报。 它有一个单独的仪表板，它还可以通知您有关特定国家/地区，浏览器和设备的加载时间。

Crash Reporting旨在提供有关应用程序内部错误和问题的即时通知，在此仪表板中，您将能够查看诊断报告和相关的所需数据。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.1.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/Raygun-Crash-Reporting.png)

Raygun的崩溃报告仪表板

### 支持的语言和框架

在这里，您会发现对.NET，Android，Drupal，Go，iOS，JavaScript，Node.js，PHP，Python，Ruby，Unity等的支持。

如果您正在寻找Java支持，则需要将Raygun4Java库添加到您的应用程序中。 该库使您可以将异常直接发送到Raygun的仪表板。 这有点麻烦，但是[Raygun的文档中](https://raygun.com/docs/languages/java)还有一个额外的解释。

### 特征

为了保持仪表板的清洁，Raygun会在一个组中多次出现错误或错误，以便更快地处理或忽略。 仪表板提供趋势图，显示应用程序中的错误随时间变化的方式，您可以使用标签标记错误或实例，以了解错误的来源。

每个错误组都可以让每个团队成员查看状态更新，评论和其他信息，并且仪表板可以计算受每个错误影响的用户数。

此外，每个错误都可以用自定义标记进行标记，这样每当发生异常时，它就会发送更多的信息。 全文搜索选项使您可以搜索收集的数据，以便日后轻松恢复。 您还可以使用webhooks并将通知发送到第三方API或您自己的系统。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.2.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/Raygun-Pulse.png)

雷军的脉冲仪表板

### 整合方式

* 朝体
* 集合体
* 比特桶
* 营火
* 嘻哈
* 对讲机
* 吉拉
* PagerDuty
* 松弛
* 特雷洛
* 网络挂钩
* Zendesk

### 价钱

这就是棘手的地方：Raygun将Pulse和Crash Reporting视为两种不同的服务，每种服务都有自己的定价计划。 不，没有捆绑销售。

Pulse定价为每月99美元/月，每月100,000个会话。 从正面看，与页面加载不同，用户会话是用户访问您的应用程序到离开之间的时间。 下一步是每月198美元/月（200,000个会话），然后大幅跃升至495美元/月（500,000个会话）。

崩溃报告的起价为每月49美元/月，每月25,000个错误事件，最多5个应用程序。 每月$ 149，将为您提供多达20个应用程序中的250,000个错误事件，每月$ 499，您可以收集多达50个应用程序中的3,000,000个错误事件。

这两种服务还有一个企业步骤，起价为每月999美元，适用于无限制的会话/活动。

**底线：**仪表板看起来很干净而且信息量大，但是具有两个定价计划的两种不同服务已经很麻烦，尤其是如果它基本上总结了现有的日志数据时。

## 3.

最初只是一小部分开源代码，后来变成了成熟的错误监视工具，该工具可以识别和调试生产中的错误。 您可以使用这些见解来了解是应该花费时间来修复某个错误，还是应该回滚到以前的版本。

仪表板使您可以查看堆栈跟踪，对源映射的支持以及检测每个错误的URL，参数和会话信息。 可以使用应用程序，框架或原始错误视图过滤每个跟踪。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.3.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/sentry-dashboard.jpg)

哨兵仪表板

### 支持的语言和框架

JavaScript，Node.js，Python，Go，PHP，Ruby，C＃，Objective-C甚至Swift。

Raven是Sentry的Java客户端，它依赖于流行的日志库来捕获和转换日志文件。 该库将获取该信息，并将相关详细信息发送到Sentry实例中。 该公司强烈建议使用一种受支持的日志记录框架来捕获消息并将其发送到Sentry。

### 特征

您可以在部署时实时捕获错误，每个错误都包含有关软件，环境和用户本身的信息。 如果您认为用户是理解错误的关键，Sentry可让您在遇到错误时提示用户进行反馈。 这样可以将他们的个人经验与您已有的数据进行比较。

### 整合方式

* 嘻哈
* 的GitHub
* 松弛
* 特雷洛
* Heroku
* 营火
* 吉拉
* PagerDuty
* 亚搏体育app

### 价钱

爱好者可以免费使用Sentry，每天最多可以进行5,000个活动。 下一步定价范围为每月$ 29- $ 249，每天最多288,000个事件，最后一步定价为$ 999 /月。

注册后，您可以免费使用14天的中级帐户，因此您可以疯狂奔跑，看看在开始付款之前真正需要多少活动。

**底线：** Sentry有一个开放的方法，我们可以向用户询问有关该应用程序的问题，而其余信息则基于您可以直接从日志文件中获取的信息。

## 4.

[OverOps](http://www.overops.com/)旨在为开发人员提供一个简单问题的简单答案：何时，何地以及为何中断生产代码。 它捕获异常和错误，这是唯一的解决方案，它显示了导致方法和机器之间发生变化的变量状态。

使用OverOps，您可以洞悉抛出异常或错误时运行的实际代码。 因此，您拥有查找，分析和立即修复错误所需的一切。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.4.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/taleOO.png)

OverOps错误分析屏幕

### 支持的语言和框架

OverOps提供对所有JVM语言（包括Java，Scala，Clojure和Groovy）的支持，以及对Web容器和框架的支持。

OverOps专为Java生产环境而构建，并提供了简单的安装过程。 由于它作为Java代理运行，因此无需代码或构建更改，只需将Java代理附加到JVM。

### 特征

如果您仍然希望每次发生错误时都要遍历日志文件，则OverOps会为每个错误添加一个链接，可直接将您带到基于Web的仪表板，显示其堆栈跟踪中每个框架的完整源代码，以及导致错误的变量值。它。 您可以按优先级确定集群中错误发生的频率，是否涉及新代码或修改后的代码以及错误率是否在不断提高。

在仪表板上，您可以根据错误的频率自定义警报，按应用程序，代码位置，时间，事务和层过滤错误，并查看错误的频率和随着时间的影响。

### 整合方式

* 吉拉
* 松弛
* 嘻哈
* PagerDuty
* 石墨
* 格拉法纳
* 纳吉奥斯
* 扎比克斯
* 新遗物
* AppDynamics
* 数据狗

### 价钱

您将获得14天的免费Pro专业试用版，然后是支持1位用户和有限诊断功能的“永久免费”帐户。 对于每月计划，Pro帐户的费用为每个JVM每月$ 99 /月，对于每月计划，每个JVM费用为$ 79 /月。 此优惠包括多达50位用户和完整的根本原因分析。

**底线：** OverOps是唯一一个为您提供错误发生时在JVM中运行的完整源代码的工具，并在整个调用堆栈中提供变量和对象状态。 不利的一面是，它目前仅支持JVM语言。 [免费试用](http://land.overops.com/why-takipi/) 。

## 5.

Rackspace的Airbrake提供基于Web的仪表板，以捕获和跟踪应用程序中的异常和错误。 仪表板提供了一个非常简单明了的已解决和未解决错误的视图，有关每个错误的信息以及一个漂亮的概览图。 每个错误都包括发生错误的环境，首次发现错误的时间，错误类型等等。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.5.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/airbrake.png)

空中刹车的仪表板

支持的语言和框架

Ruby，PHP，JavaScript，.NET，Python，Django，Node.js，iOS，Swift，Android，Go，Angular，Flask和其他一些名称。

您可以通过Maven和log4j将Airbrake与Java结合使用，或者将[Airbrake jar](https://github.com/airbrake/airbrake-java/blob/master/maven2/io/airbrake/airbrake-java/2.2.8/airbrake-java-2.2.8.jar?raw=true)添加到您的类路径中。 如果要将未捕获的异常发送到Airbrake，则需要使用setUncaughtExceptionHandler，如以下示例所示：

    1Thread.currentThread().setUncaughtExceptionHandler(new Thread.UncaughtExceptionHandler() {2    public void uncaughtException(Thread t, Throwable e) {3        logger.error(e);4    }5});

### 特征

通过Airbrake，您可以查看每个错误的堆栈跟踪和元数据，并按类型，用户和环境变量将它们分组。 这样，可以更容易地识别出每个错误在代码中的确切位置。

还有一个视图，用于确定每个错误的修复和部署时间，因此您将知道它们是否是当前周期的新知识，或者在修复后是否再次发生。 还有一个选项可以查看哪个团队成员导致了哪个错误，或者哪个人负责修复这些错误。

### 整合方式

* 集合体
* 比特桶
* 营火
* 浮坞
* 的GitHub
* 亚搏体育app
* 嘻哈
* 吉拉
* 灯塔
* 关键跟踪器
* 松弛
* 特雷洛
* 网络挂钩
* 扎皮尔

### 价钱

好消息是，每个用户都可以在启动级别获得30天的免费试用期。 坏消息是您必须输入信用卡才能开始使用Airbrake。

最低价格计划为每月49美元，其中包括5个应用程序中的每分钟25错误。 对于最多15个应用程序中的每分钟75错误，您每月需支付$ 99，最后一步的无限数量的应用程序中，每200分钟错误/分钟，每月需支付$ 249 /月。

**底线：**我们真的不喜欢在尝试产品之前输入信用卡，并且使用所有这些替代方法，可能是在Airbrake上选择其他工具的原因。

## 6.

Bugsnag允许您监视和捕获应用程序内部的各种错误和异常，并通过专注于解决问题所需的工具来尝试区分自己。 换句话说，公司承认一旦发现错误，就需要工具和工作流程来修复它们。

仪表板提供了所有错误的概述，并提供了筛选出未解决错误的选项。 它对代码中具有相似起源的错误进行分组，并帮助可视化并随时间将不同的错误趋势与图表进行比较。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/bugsnag-dashboard.png)

Bugsnag的仪表板

### 支持的语言和框架

Android，Go，iOS，.NET，Node.js，PHP，Python，Ruby，Unity。

您可以使用Gradle，Maven或通过手动jar安装将Bugsnag添加到Java应用程序中。 还有一个使用Spring和Spring引导项目添加Java的选项，您可以在[此处](https://docs.bugsnag.com/platforms/java/spring/)查看完整的过程。

### 特征

仪表板具有一些功能，包括暂停错误直到满足自定义条件的选项，或者在错误对您不重要的情况下提供静音选项。 每个错误均附带有关受此错误影响的用户数量，发生的次数及其阶段的数据。

错误状态菜单通过显示错误的进度提供了一些额外的信息，活动提要指定了每个错误随时间的完整历史记录。

### 整合方式

* 数据狗
* 嘻哈
* 松弛
* 特威里奥
* 集合体
* 比特桶
* 吉拉
* 特雷洛
* PagerDuty
* 网络挂钩

### 价钱

业余爱好者计划是免费提供的，每天为一个用户支持多达250个错误报告。 团队定价计划的起价为29美元/月，最高可达499美元/月，每天最多可向30位团队成员提供100,000个错误报告。 与其他服务类似，无限企业计划的起价为999美元/月。

**底线：** Bugsnag可以节省我们的时间，因为它可以为我们处理日志文件并创建错误和异常的仪表板，同时提供更好的工作流程。

## 7.

每当您的应用程序内部发生故障时，StackHunter都会通过电子邮件发出警报，提供有关详细信息，以分析和理解每个错误。 该信息包括按天，小时，用户，位置和类型分类的细分，以及发生此错误的次数。

每个错误都包括堆栈跟踪，HTTP请求，JVM属性，JMX属性，当然还有第一次发生的时间和地点。 StackHunter监视未捕获的异常以及通过Log4J，Logback和它们自己的API记录的错误。

[![](./_resources/错误跟踪工具的完整指南：Rollbar，Raygun，Sentry，Airbrake，Bugsnag，OverOps_danpob13624的博客-CSDN博客/format,png.7.png)](https://www.javacodegeeks.com/wp-content/uploads/2016/09/stackhunter-dashboard.png)

StackHunter的仪表板

### 支持的语言和框架

在Java方面，它是专门用于捕获Java异常的工具。 它支持JDK 6或更高版本，并且需要Servlet 2.5或更高版本的容器。 安装非常简单，解压缩安装包后，您所需要做的就是将war文件从server / stackhunter.war部署到Web服务器。

### 特征

StackHunter通过自动挂钩到Log4J和Logback来跟踪异常，从而可以捕获已经记录的异常。 该工具提供了一个基于Web的自托管的界面，您可以在其中查看所有异常。

如果要了解特定信息，则可以查看应用程序的所有异常，过滤出唯一的异常，或查看哪些异常影响了用户或会话。 同样，类似的异常也被分组在一起，因此您将知道应该关注的重点。

整合方式

* Log4J
* 退回

### 价钱

免费试用30天后，定价为1个受监视的应用程序和1个受监视的JVM一次性费用为499美元，并提供1年的免费升级。 对于10个受监视的应用程序和10个JVM，价格跃升至$ 2,495，而对于$ 5,970，您将获得25个受监视的应用程序和25个受监视的JVM，并且均具有1年的免费升级。

**底线：** StackHunter是专门针对Java和基础的小型Beta版工具，可以完成工作。

## 最后的想法

部署来来去去，但是错误和例外仍然存在。 至少直到我们可以找到它们并修复它们为止。 错误跟踪工具是应用程序生命周期中的关键点，每个工具都可以引入一种全新的方式来使用我们的应用程序，这是我们之前从未想到的。

有很多选择，尽管它们都专注于帮助我们发现错误，但是每个都有各自的优缺点，这可能对我们的应用程序至关重要。 如果可能，我们建议您使用提供的免费试用版，并在您的登台环境中测试这些工具。 更改并非易事，但它可以帮助您为用户提供更好的应用程序。

使用我们没有写过的其他工具？ 关于我们编写的工具之一，还有其他补充吗？ 我们希望在下面的评论中听到您的声音。

> 翻译自: <https://www.javacodegeeks.com/2016/09/complete-guide-error-tracking-tools-rollbar-vs-raygun-vs-sentry-vs-airbrake-vs-bugsnag-vs-overops.html>

相关资源： [_java_-bullshifier:_OverOps__的_开源项目。 使用命令行_工具_生成_大_量随机_Java_应用程序](https://download.csdn.net/download/weixin_42099755/18610478?spm=1001.2101.3001.5697)
