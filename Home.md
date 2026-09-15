# NodeFusion Manifest

NodeFusion 使用 manifest 描述内核的构建方式、QEMU 启动参数、可观测事件以及工作负载。添加新内核时，从编写指南开始；查字段含义时，直接查看语法参考。

## 文档

- [添加内核支持](添加内核支持)：从准备内核源码开始，依次完成构建、事件映射、工作负载、录制和验证。
- [Manifest 语法参考](Manifest-语法参考)：列出 TOML 各节、source 类型、遍历步骤、读取器和 profile 字段。

## 相关资料

- [NodeFusion 源码](https://github.com/JosephJoshua/nodefusion)
- [事件流协议](https://github.com/JosephJoshua/nodefusion/blob/main/nodefusion/spec/event-stream.md)
- [内核集成补丁](https://github.com/JosephJoshua/nodefusion/tree/main/nodefusion/integrations)
- [已有 manifest](https://github.com/JosephJoshua/nodefusion/tree/main/nodefusion/manifests)
