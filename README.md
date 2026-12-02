## 繁塔 · 开封繁塔数字展览

本项目为开封繁塔主题的纯静态数字展览站，面向 PC 端滚动浏览。全站以本地 GSAP + ScrollTrigger 串联七章叙事，砌筑章另含 Three.js 线框示意；资源离线引用，无构建、无 CDN。建议按「序 → 层岁 → 砌筑 → 佛砖 → 刻经 → 登塔 → 档案」顺序参观。

---

## 一、项目功能详细介绍

### 序章（index.html）

展览门户与首屏压场，建立繁塔气质与进入展线的入口。

### 层岁（ages.html）

沿塔身层岁推进，交代年代脉络与侧影氛围。

### 砌筑（masonry.html）

工地氛围与砌筑过程；含 Three.js 线框示意，强调结构如何被「砌」出来。

### 佛砖（bricks.html）

聚焦塔身佛砖墙面与近景纹样，阅读砖面与造像细节。

### 刻经（scripture.html）

塔内刻经与拓片层，擦显阅读经文与砖面肌理。

### 登塔（ascent.html）

绕台、登层、观经等动作段落，完成登塔体验。

### 档案（archive.html）

档案屉陈列与本机 `localStorage` 留存，收束展览。

### 全站共用

顶栏导航、阅读进度条、噪点层与页脚；公共脚本负责进度与导航当前页高亮。

---

## 二、标准目录和备注

```
homework-kaifeng-fanta-gsap/
├── index.html                 序章页面
├── ages.html                  层岁章页面
├── masonry.html               砌筑章页面
├── bricks.html                佛砖章页面
├── scripture.html             刻经章页面
├── ascent.html                登塔章页面
├── archive.html               档案章页面
├── .gitignore                 忽略规则
├── README.md                  本说明
├── 演示材料/                  演示相关素材
│   └── 音频.MP3               演示用音频，页面未引用
└── assets/
    ├── css/
    │   ├── site.css           全站：变量、顶栏、进度条、页脚、噪点层
    │   └── pages/             各章专用样式
    ├── js/
    │   ├── site.js            全站：进度条、顶栏压缩、导航当前页
    │   └── pages/             各章动效与交互（砌筑含 Three.js；档案含 localStorage）
    ├── img/                   展陈图片与品牌图
    └── vendor/
        ├── gsap.min.js
        ├── ScrollTrigger.min.js
        └── three.min.js       仅砌筑页
```
---

## 获取完整源码

- 网站：[AI源码](https://www.aiyuanma.vip)
- 本项目详情：[https://www.aiyuanma.vip/posts/homework-kaifeng-fanta-gsap](https://www.aiyuanma.vip/posts/homework-kaifeng-fanta-gsap)

## 联系方式

- QQ：861077046
- 邮箱：861077046@qq.com

> 本文由 AI源码 自动同步，完整源码与技术支持请访问官网。
