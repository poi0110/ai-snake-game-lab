# AI实验室－贪吃蛇小游戏合集

这是一个纯静态网站，不依赖 Replit、Node.js 或数据库，可直接发布到 Vercel。

## 文件结构

```text
index.html              合集首页
style.css               首页样式
hero-snake-lab.png      首页插画
games/
  game01.html           仔仔
  game02.html           伪人
  game03.html           佐助
  game04.html           凯文
  game05.html           小北
  game06.html           桐桐
  game07.html           矛退
  game08.html           翊冰
  game09.html           晨晨
  game10.html           陈奕迅
  game11.html           陈艺泽-火柴人
```

## 本地预览

进入本文件夹后运行：

```bash
python -m http.server 8000
```

浏览器打开 `http://localhost:8000`。

## 发布到 Vercel

### 最简单：直接上传

1. 登录 Vercel。
2. 打开 `https://vercel.com/new`。
3. 选择直接部署本地项目（或安装 Vercel CLI）。
4. 上传本文件夹内的全部文件。
5. Framework Preset 选择 `Other`，无需填写构建命令。
6. 点击 Deploy。

### 推荐：通过 GitHub

1. 在 GitHub 新建仓库 `ai-snake-game-lab`。
2. 把本文件夹内的全部内容上传到仓库根目录。
3. 在 Vercel 选择 Add New → Project，导入该仓库。
4. Framework Preset 选择 `Other`。
5. Build Command、Output Directory、Install Command 均留空。
6. 点击 Deploy。

发布后可直接访问：

- 首页：`https://你的域名.vercel.app/`
- 晨晨：`https://你的域名.vercel.app/games/game09.html`
- 陈艺泽-火柴人：`https://你的域名.vercel.app/games/game11.html`

以后修改 GitHub 的 `main` 分支，Vercel 会自动重新发布。
