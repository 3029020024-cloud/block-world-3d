# 方块世界 3D

一个面向手机和桌面浏览器的轻量 3D 方块沙盒原型。

## 运行
直接用浏览器打开 `index.html`，需要联网加载 Three.js（jsDelivr CDN）。

## 操作
- 桌面：WASD 移动、空格跳跃、鼠标移动视角、左键挖掘、右键放置、数字键 1–6 选方块。
- 手机：左下摇杆移动，拖动画面转向，右侧按钮跳跃/挖掘/放置。
- 底部快捷栏选择草方块、泥土、石头、木头、树叶和沙子。

## GitHub Pages 发布
仓库 Settings → Pages → Build and deployment → Deploy from a branch，选择 `main` 和 `/(root)` 并保存。等待 GitHub Pages 部署完成后即可通过 Pages 地址访问。

这是 V1.0 可玩基础版；当前包含程序生成地形、树木、昼夜光照、方块挖掘与放置及触屏控制。生存数值、背包物品持久化和生物系统将在后续版本扩展。
