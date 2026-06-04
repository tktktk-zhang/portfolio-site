# 图片文件夹

这个文件夹用来存放你的项目图片。

## 使用方法

1. 把你的图片文件放到这个文件夹里
2. 在 `src/content.js` 里修改图片路径

## 示例

如果你有一张图片叫 `my-project.jpg`：

1. 把图片放到这个文件夹（`public/images/my-project.jpg`）
2. 在 `src/content.js` 里写：

```javascript
coverImage: "/images/my-project.jpg"
```

## 当前项目需要的图片

根据 `src/content.js` 的默认配置，你需要准备以下图片：

- `project-01-cover.jpg` - 项目01封面
- `project-02-cover.jpg` - 项目02封面
- `project-03-cover.jpg` - 项目03封面

你可以先用占位图片，或者直接修改 `src/content.js` 里的路径指向你已有的图片。