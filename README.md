# 东方王朝 × Unlimited Spouse 兼容补丁

**v1.1** · Crusader Kings III `1.21.*`

本补丁保留东方王朝的文化传统效果，让玩家在适用的婚姻规则下最多拥有 99 位配偶。

## 功能与适用场景

| 遇到的问题 | 处理方式 | 影响范围 | 引入版本 |
| --- | --- | --- | --- |
| 「宫闱权谋」覆盖了 99 人上限 | 启用补丁后，保留该传统的宗法和行政效果，配偶及侧室上限均为 99。 | 拥有该传统的玩家和 AI | [v1.0](#v10) |
| 信仰允许结婚，同家族角色仍被拦截 | 自动跳过东方王朝的同家族禁婚检查。血亲、信仰等婚姻条件仍然生效。 | 调用该检查的玩家和 AI | [v1.1](#v11) |

### 99 人上限对 AI 有什么影响？

传统中的数量上限对玩家和 AI 都生效。角色能否再婚还取决于法律、信仰和双方的婚姻资格。补丁没有调高 AI 接受求婚的权重。

以下两道限制来自 Unlimited Spouse 1.21.1.1。若其他模组覆盖相关脚本，实际效果可能不同。

- **选择对象时**，已有配偶或侧室的 AI 通常不能再婚。玩家还有空位，也可能选不到这样的 AI。
- **结婚、纳侧室及年度检查时**，清理脚本通常只为 AI 保留主配偶，没有配偶时最多保留一位侧室。如果该 AI 的配偶或侧室中有玩家，脚本会跳过对该 AI 的整次清理。这项例外只适用于清理，选人时仍要检查资格。

本版仅合并「宫闱权谋」的数量设置，其他文化传统沿用各自的定义。

## 安装和加载顺序

在启动器的同一播放集中按以下顺序启用三个模组。

1. [Oriental Empires (All Under Heaven)](https://steamcommunity.com/sharedfiles/filedetails/?id=2506311074) `2506311074`
2. [Unlimited Spouse](https://steamcommunity.com/sharedfiles/filedetails/?id=3205136615) `3205136615`
3. Oriental Empires + Unlimited Spouse Patch（本补丁）

将补丁目录 `oe_unlimited_spouse_compat` 和启动器文件 `oe_unlimited_spouse_compat.mod` 并排放在 `文档/Paradox Interactive/Crusader Kings III/mod/` 下。检查外部 `.mod` 的 `path` 是否指向本机的补丁目录，避免解压时多套一层文件夹。

从 Git 安装时，仓库根目录就是补丁目录。将其中的 `descriptor.mod` 复制到上一级，重命名为 `oe_unlimited_spouse_compat.mod`，在副本末尾加上 `path="mod/oe_unlimited_spouse_compat"`。如果目录通过符号链接接入启动器，保留现有链接及已生效的外部路径即可。

## 更新日志

### v1.1

**解除同家族禁婚的额外检查**

在东方王朝的「安排婚姻」交互中，只要一方文化带有 `house_marriage_banned`，双方属于同一家族（House）就无法结婚。即使信仰允许这段婚姻，检查也会失败。同一宗族下的不同家族不受这条检查限制。

让 `oe_house_marriage_banned_check` 通过，并同步更新中英文传统提示。信仰的血亲规则和其他婚姻资格检查仍然生效。

**对玩家和 AI 的影响**

玩家和 AI 调用这项检查时，同家族成员都可能进入候选名单。补丁没有改动 AI 的求婚接受度，也没有删除文化参数。其他交互若自行检查该参数，仍可能限制婚姻。

### v1.0

**合并「宫闱权谋」的传统效果与配偶上限**

两个模组都定义了「宫闱权谋」（`tradition_tgp_court_machinations`）。东方王朝的定义后加载时，Unlimited Spouse 设置的 99 名配偶和 99 名侧室上限会丢失。反过来用 Unlimited Spouse 的整段定义覆盖，又会丢失东方王朝的宗法和行政效果。

以东方王朝的传统定义为基础，仅合入 Unlimited Spouse 的 `partners` 配置。

**对玩家和 AI 的影响**

采用「宫闱权谋」的玩家和 AI 共用这组数值。配偶上限从 1 提高到 99，普通侧室上限从 3 提高到 99，霸权等级的侧室上限从 20 提高到 99。AI 采纳该传统的权重和 Unlimited Spouse 的单伴侣限制均未改动。

> 首版压缩包未留存。仓库中的 v1.0 依据初次生成记录和后续版本中未变的传统脚本重建。
