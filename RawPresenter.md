## 内置脚本列表
### Category
```
${@Category |<cat_name>}
```
#### 说明
获取所有卡片`cats`属性中含有`<cat_name>`的卡片名称列表

输出：卡片名称列表

定义位置：模块/Category

#### 参数
* `cat_name`: 类别的名称

---

### ChildrenPresenter
```
${@ChildrenPresenter}
```
#### 说明
替换为子模版生成的代码

输出：xaml 代码

定义位置：模块/Presenters

---

### ExistCard
```
${@ExistCard |<cardname>}
```
#### 说明
获取库中是否有名为`<cardname>`的卡片

输出：布尔值

定义位置：模块/ExistCard

#### 参数
* `cardname`: 卡片名称

---

### IF_PCLNewerThan
```
${@IF_PCLNewerThan |<versionid>|<content>}
```
#### 说明

> [!IMPORTANT]
> 仅服务器模式可用

判断 PCL 版本是否比`<versionid>`高或相等，若是输出`<content>`内容

输出：字符串

定义位置：模块/pcl_versions

#### 参数
* `versionid`: 三位 PCL 版本号
* `content`: 当真为输出的内容

---
### IF_PCLOlderThan
```
${@IF_PCLOlderThan |<versionid>|<content>}
```
#### 说明

> [!IMPORTANT]
> 仅服务器模式可用

判断 PCL 版本是否比`<versionid>`低，若是输出`<content>`内容

输出：字符串

定义位置：模块/pcl_versions

#### 参数
* `versionid`: 三位 PCL 版本号
* `content`: 当真为输出的内容

---

### PublicConf
```
${@PublicConf |<key>|[default]}
```
#### 说明
获取在 `Public.<key>` 配置的值

输出：字符串

定义位置：模块/config_script

#### 参数
* `key`: 指定的索引键
* `default` (可选)若不存在该配置应提供的默认值

---

### RawPresenter
```
${@RawPresenter}
```

#### 说明
获取卡片的 `data` 属性，将其直接放入 xaml 代码中

输出：xaml 代码

定义位置：模块/Presenters


