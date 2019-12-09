# Pipcook 是什么？

Pipcook 以前端工程师 0 门槛应用机器学习能力为使命，以引领前端技术领域走向智能化为愿景,  发展成为了从处理数据、训练模型到服务部署的一站式前端算法工程平台。Pipcook 将专注在前端领域，始终秉持着站在前端工程师视角开发，对前端工程师友好的原则，最终推动装上机器学习引擎的前端行业向前发展。

<a name="wB8yF"></a>
### 工作原理

---


Pipcook 的核心是一条 pipeline， 在这个 pipeline 中，将会有一系列插件嵌入，每个插件负责机器学习生命周期特定的环节。每个插件的输入和输出的数据将会在这个 pipeline 中流通。Pipcook 基于 Rxjs 的响应式框架，负责对 pipeline 中的数据进行响应、调度和管理。Pipcook 的这条 pipeline 如下图所示：

![image.png](https://intranetproxy.alipay.com/skylark/lark/0/2019/png/218635/1573781596317-6c3766a3-7531-4e85-98b9-dcb6f03d910e.png#align=left&display=inline&height=485&name=image.png&originHeight=969&originWidth=2323&size=320688&status=done&style=none&width=1161.5)

我们的插件机制有很高的可扩展性，遵循着一个插件只做一件事情的原则，Flowcook 通过串联起这些插件来实现一个机器学习工程链路。同时，对于用户来讲，用户只需调用一些简单的 API，即可指定所需要的插件，搭建起一个项目来。

<a name="fUpgW"></a>
### 快速开始

---

是否已经迫不及待开始一个 Pipcook 工程?，请[参考这里来快速开始](https://yuque.antfin-inc.com/d2c-group/d2c/ciht8b)一个工程吧

<a name="uXh3I"></a>
### 概念

---

- plugin：Pipcook 插件，我们将提供内置插件, 同时支持第三方插件，每个插件负责做一件事，负责具体的一项机器学习生命周期中的任务
- component：component 由 Pipcook 提供，负责解析插件内容，用户在使用的时候需要将 plugin 传入到 component 当中解析
- pipeline： Pipcook 的插件插入到 pipeline 中，pipeline 中流通数据和模型，每个插件会拦截这些数据做处理，然后再释放数据
- runner： Pipcook 核心调度，我们将所有 component 传入给 runner 启动 Pipcook 工程

<a name="3UYG8"></a>
### 进阶

---

在亲手搭建了一个机器学习项目之后，您是否想了解 pipcook 的更多信息，您可以查看以下链接了解更多

- [了解更多关于插件的信息](https://yuque.antfin-inc.com/d2c-group/d2c/ffhdlh) 
- [想要使用 python ？](https://yuque.antfin-inc.com/d2c-group/d2c/hkdnzo)
- [了解更多命令行工具 pipcook-cli 的信息](https://yuque.antfin-inc.com/d2c-group/d2c/klar62)


<a name="fi47u"></a>
### 想要 Contribute ?

---

[了解我们的数据集规范](https://yuque.antfin-inc.com/d2c-group/d2c/fc5c0e)<br />了解我们的插件开发规范

- [Data Collect](https://yuque.antfin-inc.com/d2c-group/d2c/nlsmh7)
- [Data Access](https://yuque.antfin-inc.com/d2c-group/d2c/um9pvg)
- [Data Process](https://yuque.antfin-inc.com/d2c-group/d2c/arfnaz)
- [Model Load](https://yuque.antfin-inc.com/d2c-group/d2c/zys2gq)
- [Model Train](https://yuque.antfin-inc.com/d2c-group/d2c/mrsx1g)
- [Model Evaluate](https://yuque.antfin-inc.com/d2c-group/d2c/twqf2t)
- [Model Deploy](https://yuque.antfin-inc.com/d2c-group/d2c/gt67ls)
