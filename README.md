```
npx create-electron-app MyElectronGame
```
- 将 Cocos 构建生成的整个 web-desktop 文件夹（或你命名的输出文件夹）复制到src下
- 修改index.js 加载index.html
```
const createWindow = () => {
  // Create the browser window.
  const mainWindow = new BrowserWindow({
    width: 700,
    height: 1200,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
    },
  });

  // and load the index.html of the app.
  mainWindow.loadFile(path.join(__dirname, 'web-desktop/index.html'));

  // Open the DevTools.
  mainWindow.webContents.openDevTools();
};
```
- 执行npm start 运行起来则成功
- 解决网络问题：创建 .npmrc 文件 (淘宝镜像)
```
registry=https://registry.npmmirror.com
electron_mirror=https://npmmirror.com/mirrors/electron/
```

- 打包 
```
npm run make
```