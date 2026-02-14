# eIcons 图标库模板

嘉立创 EDA 专业版 Easy Icons 扩展的图标库模板

## 图标库结构

```
repo-dir
│  repo.json
│
└─ icons
        icon_1.svg
```

## `repo.json` 格式说明

```json
{
  "name": "eiocns-repo-template",
  "uuid": "e13923b0e90c4f0780c3463dbf2b79b7",
  "displayName": "eIcons 图标库模板",
  "description": "Easy Icons 扩展的图标库模板",
  "homepage": "https://github.com/klxf/eicons-repo-template",
  "version": "1.0.0",
  "publisher": "klxf",
  "formatVersion": 1,
  "license": "Unlicense",
  "baseURL": "https://raw.githubusercontent.com/klxf/eicons-repo-template/refs/heads/master/icons",
  "icons": [
    {
      "id": "icon_1",
      "uri": "/icon_1.svg",
      "title": "示例图标",
      "description": "example icon",
      "type": "svg"
    }
  ]
}

```

### name
图标库名称。仅可包含小写英文字符 `a-z`、数字 `0-9` 与中划线 `-`，长度为 5-30 个字符。

### uuid
UUID。图标库的唯一 ID，仅可包含小写英文字符 `a-z`、数字 `0-9`，长度为 32 个字符。

### displayName
展示名称。

### description
描述。

### homepage
主页。

### version
语义化版本号。

### publisher
发布者。

### formatVersion
图标库格式版本。以最新模板为准。

### license
开源许可协议。

### baseURL
图标库的基础 URL。

### icons
图标列表。
#### icons.id
图标 ID。

#### icons.uri
图标 URI。扩展通过 `baseURL + icons.uri` 访问图标文件。

#### icons.title
图标名称。

#### icons.description
图标描述。

#### icons.type
图标类型。目前仅支持 `svg`。
