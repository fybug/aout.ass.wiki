移除了部分路径常量配置

### 默认路径配置

|配置|修改为|
|---|---|
|模块输出路径|script/[id][name][chunkhash:8].js|
|样式输出路径|style/[id][name][contenthash:8].css|
|字体输出路径|static/textstyle/[name].[ext]|
|图片输出路径|static/pic/[name].[ext]|
|开发配置模块输出路径|[name][hash:9][id].js|
|开发配置样式输出路径|[name][hash:9][id].css|

### 追加的配置项

- `Out.absolutePath: [boolean]` 在注册到框架对象中的时候内部是否使用绝对路径
- 依赖了 `Webpack` 配置中的 `resolve.extensions` 配置项作为要扫描的模块的路径后缀

### 修改了加载顺序

- 在载入 `ConfigLoad` 对象后会载入 [Aout_Ass](./框架对象%20aout_ass?sort_id=2223783) 对象
- 进行源码文件的扫描
- 运行 `run.js` 但是用户应该使用的对象改为了 `aout_ass`
- 将 `Aout_Ass` 对象的数据载入到 `ConfigLoad` 中
- `ConfigLoad` 生成 `Webpack` 配置