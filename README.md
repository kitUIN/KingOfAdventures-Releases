<p align="center">
  <img src="https://github.com/user-attachments/assets/11bf59c5-d352-4855-8878-c6f2eceffb2f" width="256" height="256" alt="KingOfAdventures-kitUIN"></a>
</p>
<div align="center">

# 冒险王·神兵传奇·K版(kitUIN复刻版)

✨原《冒险王·神兵传奇》的复刻版，并进行衍生开发✨

</div>
<p align="center">
  <a href="https://github.com/kitUIN/KingOfAdventures-Releases/releases"><img src="https://img.shields.io/github/v/release/kitUIN/KingOfAdventures-Releases?style=flat-square" alt="release"></a>
  <a href="https://github.com/kitUIN/KingOfAdventures-Releases/releases"><img src="https://img.shields.io/badge/Windows_x64-0078D4?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNCAxNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0wIDBoNnY2SDB6TTggMGg2djZIOHpNMCA4aDZ2Nkgwek04IDhoNnY2SDh6Ii8%2BPC9zdmc%2B" alt="Windows x64"></a>
<a href="https://github.com/kitUIN/KingOfAdventures-Releases/releases"><img src="https://img.shields.io/badge/Windows_Arm64-0078D4?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNCAxNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0wIDBoNnY2SDB6TTggMGg2djZIOHpNMCA4aDZ2Nkgwek04IDhoNnY2SDh6Ii8%2BPC9zdmc%2B" alt="Windows Arm64"></a>
<a href="https://github.com/kitUIN/KingOfAdventures-Releases/releases"><img src="https://img.shields.io/badge/Android-00875F?style=flat-square&logo=android&logoColor=white" alt="Android"></a>
</p>

## KingOfAdventures-Releases

《冒险王·神兵传奇》K版（kitUIN复刻版）的 Windows 版本下载、更新公告与问题反馈。

根据原《冒险王·神兵传奇》Flash版进行的Unity复刻版本，并在此基础上进行衍生开发，仅供学习交流使用，禁止用于商业。

## 后续功能衍生
- [x] [画面改进](#%E7%94%BB%E9%9D%A2%E6%94%B9%E8%BF%9B)，多分辨率支持
- [x] [伤害颜色与暴击闪避](#%E4%BC%A4%E5%AE%B3%E9%A2%9C%E8%89%B2)
- [x] [远程联机](#%E8%BF%9C%E7%A8%8B%E8%81%94%E6%9C%BA)功能
- [x] 货币系统
- [ ] （测试中）支持`Android`端，`Windows ARM64`端
- [ ] （测试中）九项基础属性(力量，体质，强壮，智力，知识，精神，精准，灵巧，会心)
- [ ] （测试中）商城系统
- [ ] 人物更高等级
- [ ] 装备更高强化等级
- [ ] 装备镶嵌宝石
- [ ] 新装备：饰品
- [ ] 技能树：被动技能
- [ ] 新关卡
- [ ] 药剂系统

### 画面改进

| 画面 | 源Flash | K版(本作) |
|---|---|---|
| 营地 | ![源 Flash 双人营地](assets/beautify/old/02-双人营地.png) | ![K 版双人营地](assets/beautify/new/02-双人营地.png) |
| 背包 | ![源 Flash 背包](assets/beautify/old/01-背包.png) | ![K 版背包](assets/beautify/new/01-背包.png) |
| 装备强化 | ![源 Flash 装备强化](assets/beautify/old/04-装备强化.png) | ![K 版装备强化](assets/beautify/new/04-装备强化.png) |
| 精灵仓库 | ![源 Flash 精灵仓库](assets/beautify/old/03-精灵仓库.png) | ![K 版精灵仓库](assets/beautify/new/03-精灵仓库.png) |

### 伤害颜色

| 战斗飘字 | 数字颜色 | 示意图 |
|---|---|---|
| 玩家或出战精灵受到物理伤害 | 紫色-玫红渐变 | <img width="128" height="128" alt="ally-physical" src="https://github.com/user-attachments/assets/55f55378-8b92-44cb-9464-33a0b5f7d5f9" />|
| 玩家或出战精灵受到魔法伤害 | 亮蓝-冰青渐变 |<img width="128" height="128" alt="ally-magic" src="https://github.com/user-attachments/assets/21520f2a-ab15-419d-8495-6f765306d60d" />|
| 怪物受到物理伤害 | 橙红-金黄渐变 | <img width="128" height="128" alt="enemy-physical" src="https://github.com/user-attachments/assets/97d14f20-c659-4d15-ab4f-032d8a738b0c" />|
| 怪物受到魔法伤害 | 亮红-粉白渐变 |<img width="128" height="128" alt="enemy-magic" src="https://github.com/user-attachments/assets/d39b5d4a-ae65-4b9f-a3e8-cf635c297c04" />|
| 玩家或出战精灵回血 | 翠绿-亮黄绿渐变 | <img width="128" height="128" alt="healing" src="https://github.com/user-attachments/assets/a1b8be2f-2036-4c83-b366-3b60a985087b" />|

### 远程联机

| 联机方式 | 示意图 |
|---|---|
|局域网联机|<img width="428" height="220" alt="image" src="https://github.com/user-attachments/assets/7f339f37-1b1b-48fd-b0d5-e0e9c893e58d" />|
|ZeroTier联机|<img width="428" height="220" alt="image" src="https://github.com/user-attachments/assets/886ca57f-393b-4cd1-b33d-8865732b392e" />|

## 鸣谢
- 《冒险王·神兵传奇》Flash版
- [libzt](https://github.com/zerotier/libzt)
