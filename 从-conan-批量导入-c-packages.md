目前采用 pr 的方式导入 pkg 比较常规，长期存在。
但是刚开始我们可能需要有从 conan 批量导入的机制。

* conan-center-index: https://github.com/conan-io/conan-center-index/tree/master/recipes

我们可以通过 conan-center-index 遍历所有 conan 支持的包（以及支持的所有版本）。

可以考虑 llpkg repo 增加一个分支：all。区别于 main 包，all 分支包的所有版本平铺。如下：

```
<pkg1>/
    <ver11>/...
    <ver12>/...
<pkg2>/
    <ver21>/...
    <ver22>/...
```

all 分支的好处：

* 直接保留某个 `<pkg>` 的 C 风格版本 `<ver>`
* 用户可以随时补一个版本，不必关心版本老还是新（有机会锁定一个历史版本）
* 用户 import 包的语法：`import "github.com/goplus/llpkg/<pkg>.<ver>"`
* 支持一个 pr 同时更新很多包，然后打多个 tag（激活 conan 生成多个版本的 release 二进制）

而 main 分支是这样的 (和当前保持一致）：

```
<pkg1>/...
<pkg2>/...
```

main 分支的好处：

* 按 semver 风格命名版本（需要记录与 c version 的映射）。
* 可以考虑要求 all 分支以及存在对应的 c version（也就是把该办更新为当前版本）。
* 可以直接 `import "github.com/goplus/llpkg/<pkg>"`，也支持 `@latest`。

另外关于 `<pkg>` 命名：

* 不倾向于完全和 conan 一致。考虑和该 c package 的原始出处有关。
* 如果是在 github.com 上的，那么包名取 `<user>/<projname>`（其中 `<projname>` 转为全小写）。
* 如果不是 github.com 上的，取 conan 名字但是去掉 `lib` 前缀（如有）。

