# Home Assistant — Litter-Robot 5 + Roborock 联动

猫用完 Litter-Robot 5 之后，Roborock 自动去猫砂盆门口吸猫砂。

设备：
- 猫砂盆：Litter-Robot 5，已在 Whisker App 里能看到状态
- 扫地机：Roborock QX Revo PLUS（Roborock App），带 Multifunctional Dock 3.0
- 主机：Windows 11 PC，24 小时开机、不睡眠

思路：HA 跑在 Docker 里，配置就是这个 repo 里的文件。
换电脑部署 = clone 这个 repo → `docker compose up -d` → 在网页里登录一次
Whisker 和 Roborock 账号。账号密码不进 repo，自动化规则跟着 repo 走。

## 1. 在 Windows 11 PC 上准备

1. 装 [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/)，装完启动它，等它显示 Running。
2. Windows 设置 → 系统 → 电源 → 睡眠设为“从不”，避免 PC 睡眠后 HA 停掉。
3. 建议把 Docker Desktop 设为开机自启，这样 PC 重启后 HA 自己回来。

## 2. 启动 Home Assistant

```powershell
git clone https://github.com/gtong-nv/home-assistant.git
cd home-assistant
docker compose up -d
```

等 1-2 分钟，浏览器打开 http://localhost:8123 ，创建一个 HA 本地管理员账号。
以后同一台电脑上也是 `docker compose up -d` 启动，`docker compose down` 停止。

## 3. 在 HA 网页里接两个设备（只做一次）

Settings → Devices & services → Add Integration：

1. **Whisker**（以前叫 Litter-Robot）
   - 用 Whisker App 同一个邮箱 + 密码登录
   - 成功后会出现 `vacuum.ke_ting_litter_robot_5_litter_box`，状态会跟着猫砂盆走：`cleaning` 就是正在转
2. **Roborock**
   - 用 Roborock App 同一个账号登录（注意：是 Roborock App，不是 Mi Home）
   - 成功后会出现 `vacuum.mud_room_roborock_qx_revo_plus`，地图是 `image.mud_room_roborock_qx_revo_plus_map_0`（新版 HA 里地图是 image 实体，不是 camera 实体）

两个都是云端集成，不需要局域网发现，所以 Windows 上用端口映射 `8123:8123` 就够了。

## 4. 填上你家的 3 个值（关键一步）

实体 ID 已经确认（2026-12-07）：

| 实体 | 值 |
|---|---|
| LR5 | `vacuum.ke_ting_litter_robot_5_litter_box`（ke_ting = 客厅，猫砂盆在客厅） |
| Roborock | `vacuum.mud_room_roborock_qx_revo_plus` |
| 地图 | `image.mud_room_roborock_qx_revo_plus_map_0` |

还差客厅的房间 segment id（`automations.yaml` 里现在先写了 `16` 占位）。
新版 HA 里没有 `camera.*` / `room_numbers` 了，找法是：

Developer Tools → Actions → 选 **Roborock: Get maps** → Target 选
`vacuum.mud_room_roborock_qx_revo_plus` → Run action。
返回结果里每个房间都有 id + 名字，找名字是客厅 / Living Room 的那一项，
把它的 id 填进 `homeassistant/automations.yaml` 的 `segments:` 里。

已确认（2026-12-07）：`'6'` = 客厅，`'17'` = 猫砂区域。
自动化现在用的是 Roborock App 里的 Routine（只选猫砂区域），
HA 里对应 `button.mud_room_roborock_qx_revo_plus_cat_liter`，按一下就执行。
原因是新版 HA 里没有 `roborock.vacuum_clean_segment` 这个动作，
而 `vacuum.clean_area` 只能清 HA Area（客厅/厨房/卧室），清不了 17 号子区域。

改完后去 Settings → Automations & scenes → 右上角 Reload Automations，
或者重启容器：`docker compose restart`。

备选：如果实在找不到 segment id，也可以改用 `automations.yaml` 里注释掉的
方案 B，按矩形区域坐标清扫。

## 5. 测试

- 手动测试：Automations 里找到“猫砂盆清扫完后，扫地机去门口吸猫砂” → Run，Roborock 应该只去猫砂盆那个房间。
- 真实测试：等猫用一次，看 Trace：LR 开始 `cleaning` → 转完 → 5 分钟后 Roborock 出发。
- 查日志：Automations → 点开这条 → Traces，能看到每一步有没有卡住。

如果 Roborock 没动，先看两个状态对不对：LR 是不是 `cleaning` → 离开 `cleaning`，Roborock 是不是 `docked`。

## 换电脑部署

```powershell
git clone https://github.com/gtong-nv/home-assistant.git
cd home-assistant
docker compose up -d
```

配置和自动化都在 repo 里，跟着走。但登录信息存在 `homeassistant/.storage/`，
这个目录被 `.gitignore` 排除了，不会进 repo，所以新电脑上要在 HA 网页里
重新登录一次 Whisker 和 Roborock（第 3 步），并确认 entity_id / segment id
还是不是原来那几个——一般同一个账号、同一台设备，名字不变。

## 文件说明

```
docker-compose.yml                  HA 容器定义（端口 8123，时区 America/Los_Angeles）
homeassistant/
  configuration.yaml                只接 automations.yaml
  automations.yaml                  唯一的自动化：LR 转完 + 5 分钟 → Roborock 清猫砂盆房间
```

## 注意

- 不要在半夜被吵到的话，可以在自动化里加一条时间条件（比如只在 7:00–23:00 运行），现在默认全天都跑。
- 不要把 Whisker / Roborock 密码写进任何文件，全部走 HA 网页登录。
