欢迎浏览 vue-WeChat wiki
## 知识储备
* [Vue.js2.0 英文文档](https://vuejs.org/){:target="_blank"}
* [Vue.js2.0 中文文档](https://vuefe.cn/v2/guide/)
* [Webpack 中文指南](http://webpackdoc.com/)
* [Sass 中文指南](http://www.sass.hk/guide/)
* [Vuex2.0 中文文档](https://vuex.vuejs.org/zh-cn/)
* [Vuex2.0 英文文档](https://vuex.vuejs.org/en/)
* [vue-router2.0 中文文档](http://router.vuejs.org/zh-cn/)

## 开发工具
> 不需纠结哪个工具更好，自己用起来顺手很重要 

[VS Code](https://code.visualstudio.com/docs) 

Visual Studio Code是一个轻量但功能强大的代码编辑器，适用于Windows，macOS和Linux。 它内置对JavaScript，TypeScript和Node.js的支持。对于其他语言（如C ++，C＃，Python，PHP，Go）也有着丰富的扩展支持。

[Sublime Text](https://www.sublimetext.com/3)

前端开发神器，可根据需要配合使用丰富的插件，绝对是一种享受。

[Koala](http://koala-app.com/)

koala是一个前端预处理器语言图形编译工具，支持Less、Sass、Compass、CoffeeScript，帮助web开发者更高效地使用它们进行开发。跨平台运行，完美兼容windows、linux、mac，免费使用。

[TinyPNG](https://tinypng.com/)

非常棒的一个在线压缩图片的网站，在图片大小和画质之间达到一种完美的平衡。

> 其他开发神器后期补上

## 命令行工具

[Cmder](http://cmder.net/)

Cmder是一款Windows环境下非常简洁美观易用的cmd替代者，同时它也支持了大部分的Linux命令，推荐使用。

[Git](https://git-scm.com/downloads)

Git是目前世界上最先进的分布式版本控制系统，与它配套使用的Git工具也有不俗的表现。

## 项目组织图（部分）
项目开发遵循“**从大到小**，**自顶向下**”的原则，前期规划好页面模块，会使开发思路非常清晰。

![项目组织图](https://sinacloud.net/vue-wechat/images/vue-WeChat-chart.png)

## 运行项目

```bash
git clone https://github.com/zhaohaodang/vue-WeChat.git
cd vue-WeChat
npm install
npm run dev //开发环境
npm run build //生产环境
```
> 建议使用 [淘宝 NPM 镜像](https://npm.taobao.org/)

> 运行npm run dev命令，会自动打开浏览器访问http://localhost:8888/，本项目端口号已修改为8888，可在/config/index.js再次修改

## 问题反馈

建议移步[Issues](https://github.com/zhaohaodang/vue-WeChat/issues)，欢迎反馈项目中的不良/错误表现，以及你在开发过程遇到的问题，作者会积极回复