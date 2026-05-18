# 老人大字屏（网页版）

输入文字后自动大字预览，支持横屏全屏显示（白底黑字），适合老人在手机上查看。与 Android 版「老人大字屏」功能一致。

## 在线访问（GitHub Pages）

启用 Pages 后，访问地址为：

**https://fsj0621.github.io/big/**

## 启用 GitHub Pages

1. 打开仓库：https://github.com/fsj0621/big  
2. **Settings** → **Pages**  
3. **Build and deployment** → **Source** 选 **Deploy from a branch**  
4. **Branch** 选 `main`，文件夹选 **/ (root)**，点 **Save**  
5. 等待 1～3 分钟，页面显示绿色提示后，用上面的链接访问

## 本地预览

在项目目录执行：

```bash
python3 -m http.server 8080
```

浏览器打开：http://127.0.0.1:8080/

## 使用说明

1. 在下方输入框输入文字，上方预览会同步变大字。  
2. 点击 **横屏全屏显示**，将手机横屏查看（iPhone 需手动旋转，部分浏览器可自动横屏）。  
3. **轻触屏幕** 返回编辑页。
4. 右上角可以切换主题背景。

## 文件说明

- `index.html` — 单页应用，无需后端
