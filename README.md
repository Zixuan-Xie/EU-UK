# 英国与欧盟生物多样性披露时间线（1996–2026）

> 三个窗口逐层叠加：过去十年 = ①；过去二十年 = ① + ②；过去三十年 = ① + ② + ③。  
> 颜色和标签表示**适用范围**：🟦【英】只在英国 · 🟨【欧】只在欧盟 · 🟩【英+欧】脱欧前的欧盟规范，英国转化为国内法后两边都适用 · ⬜【国际】国际框架，两边企业都可自愿采用。  
> ★ 表示对企业年报中生物多样性披露影响最直接的节点。英国 2020年1月31日脱欧，过渡期 2020年12月31日结束，此后欧盟新规原则上不直接适用于英国公司。

## ① 过去十年（2016–2026）：专项化与强制化

```mermaid
flowchart TB
    subgraph Y0_2016["2016"]
        direction LR
        N0_2016_0["【国际】GRI 304<br>生物多样性准则"]:::intl
        N0_2016_1["【国际】自然资本议定书"]:::intl
        N0_2016_0 ~~~ N0_2016_1
    end
    subgraph Y0_2017["2017"]
        direction LR
        N0_2017_0["【英+欧】NFRD 首个适用年度<br>（英国转化为<br>非财务信息声明）"]:::both
    end
    subgraph Y0_2018["2018"]
        direction LR
        N0_2018_0["【英】《25年环境计划》"]:::uk
    end
    subgraph Y0_2020["2020"]
        direction LR
        N0_2020_0["【欧】★ 分类法条例<br>（生物多样性为<br>六大目标之一）"]:::eu
        N0_2020_1["【欧】2030<br>生物多样性战略"]:::eu
        N0_2020_2["【英】1月31日脱欧<br>12月31日过渡期结束"]:::uk
        N0_2020_0 ~~~ N0_2020_1 ~~~ N0_2020_2
    end
    subgraph Y0_2021["2021"]
        direction LR
        N0_2021_0["【国际】TNFD 成立"]:::intl
        N0_2021_1["【英】Dasgupta 报告"]:::uk
        N0_2021_2["【英】《环境法》（BNG）"]:::uk
        N0_2021_0 ~~~ N0_2021_1 ~~~ N0_2021_2
    end
    subgraph Y0_2022["2022"]
        direction LR
        N0_2022_0["【国际】★ 昆明-蒙特利尔<br>GBF 目标15"]:::intl
        N0_2022_1["【欧】★ CSRD 通过"]:::eu
        N0_2022_0 ~~~ N0_2022_1
    end
    subgraph Y0_2023["2023"]
        direction LR
        N0_2023_0["【国际】★ TNFD v1.0"]:::intl
        N0_2023_1["【欧】★ ESRS E4<br>生物多样性与生态系统"]:::eu
        N0_2023_2["【欧】SFDR 生物多样性<br>PAI 适用"]:::eu
        N0_2023_0 ~~~ N0_2023_1 ~~~ N0_2023_2
    end
    subgraph Y0_2024["2024"]
        direction LR
        N0_2024_0["【国际】GRI 101 发布<br>（2026年生效）"]:::intl
        N0_2024_1["【欧】CSDDD 与<br>《自然恢复法》生效"]:::eu
        N0_2024_2["【英】BNG 强制实施"]:::uk
        N0_2024_0 ~~~ N0_2024_1 ~~~ N0_2024_2
    end
    subgraph Y0_2025["2025"]
        direction LR
        N0_2025_0["【欧】Omnibus 提出<br>与暂停时钟指令"]:::eu
        N0_2025_1["【英】放弃绿色分类法"]:::uk
        N0_2025_0 ~~~ N0_2025_1
    end
    subgraph Y0_2026["2026"]
        direction LR
        N0_2026_0["【国际】★ ISSB 自然相关<br>披露征求意见稿（10月）"]:::intl
        N0_2026_1["【欧】Omnibus I 生效<br>修订版 ESRS E4<br>（FY2027 起）"]:::eu
        N0_2026_2["【英】UK SRS S1 S2 定稿<br>（尚无自然准则）"]:::uk
        N0_2026_0 ~~~ N0_2026_1 ~~~ N0_2026_2
    end
    Y0_2016 --> Y0_2017 --> Y0_2018 --> Y0_2020 --> Y0_2021 --> Y0_2022 --> Y0_2023 --> Y0_2024 --> Y0_2025 --> Y0_2026
    classDef uk fill:#DCEBFA,stroke:#2B6CB0,color:#1A365D
    classDef eu fill:#FFF3C4,stroke:#B7791F,color:#5F370E
    classDef both fill:#D9F2E1,stroke:#2F855A,color:#1C4532
    classDef intl fill:#EDEDED,stroke:#666666,color:#222222
    classDef yr fill:#FFFFFF,stroke:#999999
    class Y0_2016 yr
    class Y0_2017 yr
    class Y0_2018 yr
    class Y0_2020 yr
    class Y0_2021 yr
    class Y0_2022 yr
    class Y0_2023 yr
    class Y0_2024 yr
    class Y0_2025 yr
    class Y0_2026 yr
```

## ② 十到二十年前（2006–2015）：环境信息进入年报法定叙述部分

```mermaid
flowchart TB
    subgraph Y1_2006["2006"]
        direction LR
        N1_2006_0["【国际】GRI G3（EN11–EN15）<br>与 IFC PS6"]:::intl
        N1_2006_1["【欧】生物多样性<br>行动计划"]:::eu
        N1_2006_2["【英】《2006年公司法》<br>business review"]:::uk
        N1_2006_3["【英】NERC 法案<br>生物多样性义务"]:::uk
        N1_2006_4["【英】Defra<br>环境 KPI 报告指南"]:::uk
        N1_2006_0 ~~~ N1_2006_1 ~~~ N1_2006_2 ~~~ N1_2006_3 ~~~ N1_2006_4
    end
    subgraph Y1_2010["2010"]
        direction LR
        N1_2010_0["【国际】爱知目标<br>（目标4 企业）"]:::intl
        N1_2010_1["【国际】TEEB for Business"]:::intl
        N1_2010_0 ~~~ N1_2010_1
    end
    subgraph Y1_2011["2011"]
        direction LR
        N1_2011_0["【欧】2020<br>生物多样性战略"]:::eu
        N1_2011_1["【英】《自然环境白皮书》"]:::uk
        N1_2011_0 ~~~ N1_2011_1
    end
    subgraph Y1_2012["2012"]
        direction LR
        N1_2012_0["【英】自然资本委员会"]:::uk
        N1_2012_1["【英】Defra 新增<br>生物多样性 KPI<br>征求意见"]:::uk
        N1_2012_0 ~~~ N1_2012_1
    end
    subgraph Y1_2013["2013"]
        direction LR
        N1_2013_0["【国际】IIRC 框架<br>（自然资本）"]:::intl
        N1_2013_1["【英】★ 战略报告条例"]:::uk
        N1_2013_0 ~~~ N1_2013_1
    end
    subgraph Y1_2014["2014"]
        direction LR
        N1_2014_0["【英+欧】★ NFRD 通过<br>（英国2016年转化）"]:::both
    end
    subgraph Y1_2015["2015"]
        direction LR
        N1_2015_0["【国际】巴黎协定与 SDGs"]:::intl
    end
    Y1_2006 --> Y1_2010 --> Y1_2011 --> Y1_2012 --> Y1_2013 --> Y1_2014 --> Y1_2015
    classDef uk fill:#DCEBFA,stroke:#2B6CB0,color:#1A365D
    classDef eu fill:#FFF3C4,stroke:#B7791F,color:#5F370E
    classDef both fill:#D9F2E1,stroke:#2F855A,color:#1C4532
    classDef intl fill:#EDEDED,stroke:#666666,color:#222222
    classDef yr fill:#FFFFFF,stroke:#999999
    class Y1_2006 yr
    class Y1_2010 yr
    class Y1_2011 yr
    class Y1_2012 yr
    class Y1_2013 yr
    class Y1_2014 yr
    class Y1_2015 yr
```

## ③ 二十到三十年前（1996–2005）：自愿报告与建议性规范

```mermaid
flowchart TB
    subgraph Y2_1997["1997"]
        direction LR
        N2_1997_0["【国际】GRI 成立"]:::intl
    end
    subgraph Y2_1998["1998"]
        direction LR
        N2_1998_0["【国际】奥胡斯公约<br>（环境信息获取）"]:::intl
    end
    subgraph Y2_2000["2000"]
        direction LR
        N2_2000_0["【国际】GRI G1"]:::intl
    end
    subgraph Y2_2001["2001"]
        direction LR
        N2_2001_0["【英+欧】★ 欧盟委员会<br>年报环境事项<br>披露建议"]:::both
        N2_2001_1["【英+欧】哥德堡目标<br>2010年遏制<br>生物多样性丧失"]:::both
        N2_2001_0 ~~~ N2_2001_1
    end
    subgraph Y2_2002["2002"]
        direction LR
        N2_2002_0["【国际】CBD 2010目标"]:::intl
        N2_2002_1["【国际】GRI G2"]:::intl
        N2_2002_0 ~~~ N2_2002_1
    end
    subgraph Y2_2003["2003"]
        direction LR
        N2_2003_0["【英+欧】★ 账目现代化指令 AMD<br>（英国2005年转化）"]:::both
        N2_2003_1["【国际】赤道原则"]:::intl
        N2_2003_0 ~~~ N2_2003_1
    end
    subgraph Y2_2004["2004"]
        direction LR
        N2_2004_0["【英+欧】《环境责任指令》"]:::both
    end
    subgraph Y2_2005["2005"]
        direction LR
        N2_2005_0["【英】OFR 取消<br>改为 business review<br>（落实 AMD）"]:::uk
    end
    Y2_1997 --> Y2_1998 --> Y2_2000 --> Y2_2001 --> Y2_2002 --> Y2_2003 --> Y2_2004 --> Y2_2005
    classDef uk fill:#DCEBFA,stroke:#2B6CB0,color:#1A365D
    classDef eu fill:#FFF3C4,stroke:#B7791F,color:#5F370E
    classDef both fill:#D9F2E1,stroke:#2F855A,color:#1C4532
    classDef intl fill:#EDEDED,stroke:#666666,color:#222222
    classDef yr fill:#FFFFFF,stroke:#999999
    class Y2_1997 yr
    class Y2_1998 yr
    class Y2_2000 yr
    class Y2_2001 yr
    class Y2_2002 yr
    class Y2_2003 yr
    class Y2_2004 yr
    class Y2_2005 yr
```
