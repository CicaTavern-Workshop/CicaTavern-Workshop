# CicaTavern 创意工坊

这里是 [CicaTavern](https://github.com/Shikasar7/CicaTavern) 应用内「工坊」的官方内容库：角色卡、预设、文风、世界书、正则集，以及给某张卡用的扩展包。

**你不需要从这里手动下载任何东西。** 在应用里打开角色卡列表顶上的「工坊」，就能浏览、安装、更新和退回上一版。这个仓库只是应用读取内容的地方。

> 工坊还在搭建中，目前内容很少，投稿入口也还没开放。

## 这里的东西是谁的

**每个条目的版权归它的作者，不归本仓库，也不归 CicaTavern。**

本仓库没有统一的开源协议。能不能转载、能不能改编、要不要署名，以每个条目自己标注的为准，在应用里条目的详情页能看到。没有标注的，一律按「不可转载、不可改编」对待。

CicaTavern 应用本身的代码在另一个仓库，协议是 AGPL-3.0，和这里的内容无关。

## 内容范围

- 文字内容最高到 15+，图片一律按全年龄的标准。
- 这里不收成人内容。
- 条目上架前经过程序检查和人工审核。带「已审核」标识的条目，表示审核的就是你装到的这一份文件；文件一旦变了，标识会自动失效。

## 怎么保证装到的东西没被改过

- 内容清单带有签名，应用只认官方钥匙签过的清单。
- 每个文件都记了指纹，下载后对不上就不会安装。
- 发出去的版本不会被悄悄替换，改动只能以新版本的形式出现，旧版本可以退回。

所以即使有人仿造了一个长得一样的仓库，应用也不会把它当成官方工坊。

## 投稿

投稿入口还没开放。开放后会在应用里直接提交，不需要会用 git，也不需要往这个仓库发合并请求。请先不要在这里提交内容文件。

## 举报和下架

发现下面这些情况，请在本仓库开一个 issue，写明条目的名字和理由：

- 搬运了别人的作品，或者没按原作者的条件使用。
- 分级标得不对。
- 里面的脚本做了说明之外的事。

如果你是被搬运作品的原作者，请附上能证明作品是你的的材料（比如更早的发布记录）。核实后条目会被下架，已经安装的用户会在应用里看到提示。

## 仓库里有什么

| 位置 | 内容 |
| --- | --- |
| `source.json` 和 `source.json.sig` | 内容清单的头文件和它的签名 |
| 分片文件 | 条目列表，按内容的指纹命名 |
| 下架表 | 被下架的条目和原因 |
| 图片 | 条目的封面和预览图 |
| 发布页（Releases） | 条目的文件本身，按月归档 |

这些文件由工具生成并签名，请不要手动修改；改过的清单应用不会接受。

国内镜像：<https://cnb.cool/cicatavern/workshop/cicatavern-workshop>，内容和这里一致，应用会自动选能连上的那个。

---

<details>
<summary>English</summary>

This is the official content library for the in-app Workshop of [CicaTavern](https://github.com/Shikasar7/CicaTavern): character cards, presets, writing styles, lorebooks, regex sets, and add-on packs for specific cards.

**You don't need to download anything from here by hand.** Open "Workshop" at the top of the character list in the app to browse, install, update, or roll back. The Workshop is still being set up: there is very little content, and submissions are not open yet.

**Ownership.** Every item belongs to its author, not to this repository or to CicaTavern. There is no repository-wide license. Whether an item may be reposted or adapted, and whether credit is required, is stated on the item itself (shown on its detail page in the app). If nothing is stated, treat it as no reposting and no adaptation. The app's own code lives in a separate repository under AGPL-3.0.

**Scope.** Text is rated up to 15+, images follow an all-ages standard, and adult content is not accepted here. Items are checked by tools and reviewed by a person before listing. A "Reviewed" badge applies to the exact file you install and lapses if the file changes.

**Integrity.** The content list is signed, and the app accepts only lists signed with the official keys. Every file has a recorded fingerprint and is rejected if it doesn't match. Published versions are never replaced silently.

**Submissions.** Not open yet. They will be made inside the app; please don't send content files as pull requests.

**Reports and takedowns.** Open an issue here with the item's name and the reason (reposted without permission, wrong rating, or a script doing more than it says). Original authors should include proof of authorship, such as an earlier publication record.

The files here are generated and signed by tools. Please don't edit them by hand.

</details>
