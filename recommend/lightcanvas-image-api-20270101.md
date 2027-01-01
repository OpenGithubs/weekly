# 轻画 AI 图标实测，9 个几乎透明的像素怎么让提灯缩小了一半？

## 📌 项目信息

- **项目名称**　lightcanvas-image-api
- **项目地址**　https://github.com/wanggeorge978-web/lightcanvas-image-api
- **项目简介**　轻画 AI 团队维护的 Python 示例，包含批量生图和离线 PNG 检查脚本。配套网页提供免费 AI 生图，免注册，下载的 PNG 无水印。

## ✍️ 推荐理由

给游戏背包做一组道具，提灯和螃蟹都放进 32 像素的格子。自动裁过透明边，提灯还是显得小。问题出在裁剪框把几乎看不见的点也算进去了。

![月牙提灯预览，原图见下表](https://lightcanvasai.com/assets/gallery/transparent-lantern-mobile.webp)

我们用仓库里的 `inspect_icons.py` 测了两张公开样图。把像素计入裁剪框的最低不透明度从 5 调到 12（满值 255），结果差别很大。

| 样图 | Alpha ≥ 5 的范围 | Alpha ≥ 12 的范围 |
|---|---:|---:|
| [月牙提灯](https://lightcanvasai.com/assets/gallery/transparent-lantern.png) | 548 × 895 | 200 × 424 |
| [螃蟹](https://lightcanvasai.com/assets/gallery/transparent-crab.png) | 299 × 255 | 298 × 254 |

我们又单独数了提灯小框外的像素。其中 Alpha 达到 5 的只有 9 个，却把整个框拉高了 471 像素。格子上下各留 2 像素，提灯主体原本只能分到约 13 像素高（424 × 28 ÷ 895），按小框缩放就能用满 28 像素。

## 🔗 相关链接

- [在网页免费生成透明 PNG](https://lightcanvasai.com/zh-hans/free-transparent-png-generator/?utm_source=gh_icon32)　试写「黄铜月牙提灯，正面，轮廓清楚，单个游戏道具，无文字」。每次生成的图会有差异，复现上表请用表里的原图。
- [中文使用说明](https://github.com/wanggeorge978-web/lightcanvas-image-api/blob/main/PNG-BOUNDS.zh-CN.md)　包含检查脚本、另外两张样图和批量输出方法。

## 接入或使用示例

下载仓库，把表中两张 PNG 按原文件名放到脚本旁。以下命令适用于 Python 3.10 及以上版本。

```sh
python -m pip install Pillow
python inspect_icons.py --slot 32 --pad 2 --alpha 5 12 -- transparent-lantern.png transparent-crab.png
```

要复核那 9 个像素，下面几行会算出两项总数的差值。

```python
from PIL import Image

a = Image.open("transparent-lantern.png").convert("RGBA").getchannel("A")
box = a.point([0] * 12 + [255] * 244).getbbox()
print(sum(a.histogram()[5:]) - sum(a.crop(box).histogram()[5:]))  # 9
```

检查脚本只读取本地图片，不改文件，也不用密钥。带光晕的道具要看一眼边缘再定阈值，别把该留的光一起裁掉。若要用仓库里另一套脚本调用生图 API，需先登录领取密钥。
