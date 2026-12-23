# Shadowrocket 黑名单分流配置

名单内的国外服务走代理，其余全部直连（含国内 App 和未列出的国外站点）。
去广告部分全部引用第三方维护的规则和模块，本仓库不自制去广告规则。

## 文件

- `shadowrocket.conf`：分流配置（不含 CA 证书、不含节点订阅）
- `proxy-list.list`：黑名单域名清单（走代理的国外服务），改完在小火箭里刷新规则集即可，不用手工改 App

## 安装

1. 小火箭 → 配置 → 右上角 + → 粘贴配置链接下载：
   `https://raw.githubusercontent.com/ABC28256/shadowrocket-config/main/shadowrocket.conf`
2. 添加自己的节点订阅，全局路由选「配置」。
3. 编辑配置 → HTTPS 解密：打开开关，生成 CA 证书，安装并在
   设置 → 通用 → 关于本机 → 证书信任设置 里完全信任。
4. 安装去开屏模块（墨鱼去开屏 2.0，第三方维护）：
   配置 → 模块 → + → 粘贴
   `https://raw.githubusercontent.com/Zoe993/MoKuai/main/modules/StartUpAds.sgmodule`
   保存并启用。
5. 可选：YouTube 去广告/后台播放模块（Maasea 维护）：
   `https://raw.githubusercontent.com/Maasea/sgmodule/master/YouTube.Enhance.sgmodule`

## 第三方规则来源（配置内已引用，自动更新）

- Loyalsoldier 规则集：reject / proxy（proxy 由 GFWList 等被封锁域名清单整理）
  https://github.com/Loyalsoldier/surge-rules
- blackmatrix7 AdvertisingLite 去广告规则集
  https://github.com/blackmatrix7/ios_rule_script
- 墨鱼去开屏 2.0 模块（ddgksf2013）
  https://github.com/Zoe993/MoKuai

## 注意

- 银行类 App（如浦大喜奔）会检测 VPN 并暂停使用，用时先关小火箭。
- 国外站点打不开多半是不在代理名单里，在配置规则区加
  `DOMAIN-SUFFIX,域名,PROXY` 即可。
- 不要把含 CA 私钥（ca-p12 / ca-passphrase）的配置上传到公开仓库。
