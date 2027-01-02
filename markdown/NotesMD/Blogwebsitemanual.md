## 博客网站概述
本博客全站采用前端 vue2 + 后端gist框架搭建的，前端页面由多个html文件组成，页面中通过引入 vue 开发版本的包实现前端页面请求后端数据，并渲染到页面中，现在页面全部框架已搭建完毕，后端数据采用gist+本地备份的方式存储，全站汇集本人大学区间所有开发的网站作品、PS作品、实践笔记、PDF笔记、markdow笔记、markdow随记、旅游足迹及工作日记等，是一套集作品、笔记、旅游、工作全生态的小型系统，虽然作者本人目前从事的不是关于计算机行业，但作者目前还一直在坚持维护网站的布局及内容，这也许算是作者的第二个个人空间吧。

本博客全站采用 github + cloudflare 部署的，后端数据存储在gist仓库中

## 全站目录概述
```
blog
|-- .git
|-- .vscode
|-- commonpart                             存放页面共同部分的组件
|----CommonFooter.html                     公共页脚模版（所有页面的页脚部分只需要引用这个文件即可，不需要重新在页面文件中重复编写页脚代码）
|-- css                                    存放网站一级页面css样式文件
|-- database                               存放本地备份的后端json数据
|-- database                               存放网站的一级页面img图像文件
|-- js                                     存放网站的一级页面js脚本文件
|-- notes                                  存放网站中的所有网页笔记
|-- robot                                  存放网站中的语音助手小凯页面代码及脚本
|-- works                                  存放网站中的所有网页作品
|-- graphicDesign.html                     平面设计页面
|-- index.html                             网站首页
|-- job.html                               工作日志页
|-- notes.html                             实践笔记页
|-- PDFnotes.html                          PDF文件在线阅读页
|-- travel.html                            旅游足迹页
|-- works.html                             网站作品页
```

## 后端接口请求及说明
后端数据存放在gist上  
后端数据接口是
```
https://gist.githubusercontent.com/xkai003/6cfe392a7106292cdb6c0f542cd2c23d/raw/myblog-vue.json?_t=${Date.now()}
```
前端页面请求地址及拿去数据逻辑统一放在  
```
js/Commonscript.js
```
前端页面请求顺序是

第一步：先引入 vue 开发版本的包
```
<script src="https://cdn.jsdelivr.net/npm/vue@2.7.14/dist/vue.js"></script>
```
第二步：引入公共脚本
```
<script src="./js/Commonscript.js"></script>
```
第三步：调用外部文件 js/Commonscript.js  (注意：要修改对应字段名称，不然请求的数据赋值不了)
```
async mounted() {
    console.log("页面加载时读取JSON");
    // 调用外部Commonscript里面的方法
    const { TravelList } = await window.CommonJs.loadBlogGistData();
    this.travellist = TravelList;
}
```

