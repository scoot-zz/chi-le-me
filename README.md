# 🥗 吃了么 · 今天吃这个

<p align="center">
  <img src="docs/screenshot-today.jpg" width="260" alt="今日搭配">
  <img src="docs/screenshot-recipes.jpg" width="260" alt="教程库">
  <img src="docs/screenshot-fridge.jpg" width="260" alt="冰箱">
</p>

iOS / SwiftUI 式 grouped-list 设计：系统灰底 `#f2f2f7`、白色 20px 圆角分组卡、32px 大标题、唯一主色绿 `#34c759`、胶囊按钮与分段控件、毛玻璃底部 Tab 栏。五 Tab：今日搭配 / 冰箱 / 一周计划 / 教程库 / 我的手记。

一个极简的个人菜谱小应用：打开就替你决定今天吃什么。轻食、卤牛肉、家常菜一页搞定，收藏和做饭记录存在浏览器本地，不联网、无账号、无追踪。

## ✨ 功能

- **今天吃这个**：随机抽一道，治选择困难；一键打卡「今天做了这道」
- **教程库**：轻食 / 卤牛肉 / 家常菜分类，含食材、步骤、时长、热量估算
- **搜索**：按菜名或食材搜，如「卤牛肉」「生菜」「土豆」
- **收藏**：点 ★ 收藏常做菜，单独成页
- **冰箱配餐**：勾选现有食材，只用已选食材配菜
- **一周计划**：生成 7 天晚餐 + 采购清单
- **我的手记**：本地保存最近打卡，数据只在你自己的浏览器里
- **深色模式**：跟随系统自动切换
- **零依赖**：纯 HTML + CSS + JavaScript，没有构建步骤

## 🚀 运行

```bash
git clone https://github.com/scoot-zz/chi-le-me.git
cd chi-le-me
# 直接用浏览器打开 index.html，或起一个静态服务器：
python3 -m http.server 8000
# 访问 http://localhost:8000
```

也可以直接部署到 GitHub Pages / 任意静态托管。

## 🍳 加自己的菜

编辑 `recipes.js`，照着现有格式加一条即可：

```js
{name:"菜名",cat:"轻食",time:10,kcal:320,
 ings:["食材1","食材2"],
 steps:["第一步","第二步"]}
```

## 📁 结构

```
index.html      页面与交互
recipes.js      菜谱数据（自写简版，欢迎 PR 补充）
docs/           截图
```

## 说明

本仓库为开源重写版，菜谱为自写内容，热量为粗略估算，仅供参考。不含任何个人饮食记录。

## License

MIT
