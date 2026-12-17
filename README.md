# GKD_config

个人 GKD 订阅，基于已停止维护的官方规则库 `gkd-kit/subscription` v186，并加入本地自定义规则。

## 订阅地址

```
https://raw.githubusercontent.com/DingCouqui/GKD_config/main/dist/gkd.json5
```

GKD → 订阅 → 添加订阅 → 粘贴上面的链接。

> 国内访问 raw.githubusercontent.com 不稳定的话，可以用镜像前缀，例如
> `https://ghfast.top/https://raw.githubusercontent.com/DingCouqui/GKD_config/main/dist/gkd.json5`

## 内容

| 项 | 说明 |
|---|---|
| id | 233 |
| 基础 | gkd-kit/subscription v186（610 应用 / 1371 组规则，2024-05 归档） |
| 自定义 | 哔哩哔哩 · 视频下方卡片广告 |
| 默认开启 | 开屏广告（全局）、全屏广告、局部广告、分段广告、更新提示 |
| 其余 | 默认关闭，按需在「订阅 → 规则类别」里批量打开，或到具体应用里单独开 |

### 自定义规则：哔哩哔哩 · 视频下方卡片广告

视频页下方的推广卡，右上角 ⋮ 的 view-id 是 `more_layout`（推荐卡用的是「更多操作」，不会误伤），
点开「屏蔽广告」菜单后选「不想看该内容」，卡片消失并上报 B 站。

```json5
{
  key: 0,
  name: '视频下方卡片广告',
  rules: [
    { key: 0, name: '点广告卡片更多', matches: ['[vid="more_layout"]'] },
    { key: 1, name: '点不想看该内容', matches: ['[text="不想看该内容"]'] },
  ],
}
```

注意：B 站现在弹出的是「屏蔽广告」菜单，原因选项为「不想看该内容 / 不想看该品牌 / 相似内容过多 …」，
旧文案「与视频内容不相关」「不喜欢此商品」已经不存在；只点「不想看该内容」，避免同时匹配多个选项。

## 更新

改完规则后：

1. 提高 `dist/gkd.json5` 里的 `version`（同时改 `dist/gkd.version.json`）
2. 提交并推送
3. GKD 订阅页下拉检查更新

## 免责

规则来自公开仓库，仅供个人使用；因规则误触造成的任何问题自行承担。
原规则库版权归 [gkd-kit/subscription](https://github.com/gkd-kit/subscription) 作者所有。
