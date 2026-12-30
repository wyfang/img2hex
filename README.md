# img2hex

在浏览器中把图片转换为 4 位灰度十六进制数据，并将数据重新渲染为可调颜色的像素预览。

[在线使用](https://play.wangyifang.com/img2hex/) · [参考项目](https://github.com/robertgallup/python-bmp2hex) · [English](./README.en.md)

![img2hex 界面](https://github.com/wyfang/img2hex/assets/17900420/5272104c-75c9-4266-ab19-cafa7d74746e)

## 功能

- 从本地图片生成每像素 4 位灰度数据
- 提供加权、平均、最大、最小与去饱和灰度算法
- 编辑或复制 `0x00`–`0xff` 格式的十六进制数组
- 调整预览宽度、颜色与缩放比例

## 使用

项目是单文件页面，直接打开 `AI-help-xie-de.html` 即可使用。

## 说明

图片只在当前浏览器中处理；每个字节打包两个像素，每像素 4 位。

## 版权说明

原创代码依据 [Apache License 2.0](./LICENSE) 发布。图片、截图、参考项目代码与其他非原创内容不在许可范围内。

许可边界见[许可范围](./LICENSE_SCOPE.md)。
