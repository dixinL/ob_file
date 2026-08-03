---
title: "从UPS到800V HVDC：下一代数据中心供电产业趋势与SST机遇 | MIR DATABANK"
source: "https://zhuanlan.zhihu.com/p/1985044615649333327"
published:
created: 2026-02-27
description: "在人工智能竞赛白热化的今天，算力需求的爆炸式增长正将数据中心推向“功率密度革命”的临界点。传统不间断电源（UPS）在效率、散热与空间上的瓶颈，已成为制约超大规模数据中心发展的关键因素。在此背景下，以高…"
tags:
  - "clippings"
---
在人工智能竞赛白热化的今天，算力需求的爆炸式增长正将[数据中心](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLmlbDmja7kuK3lv4MiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.WUy-fo-r5Uk7J_8H4SPY9pyMDg9Yz9g3iWx8IZ-1Prc&zhida_source=entity)推向“功率密度革命”的临界点。传统不间断电源（[UPS](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=UPS&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiJVUFMiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.3UzaMg05R42i-x9SPHHbAWlBWwDL7eMN1sWarxJbHBk&zhida_source=entity)）在效率、散热与空间上的瓶颈，已成为制约超大规模数据中心发展的关键因素。在此背景下，以[高压直流](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E9%AB%98%E5%8E%8B%E7%9B%B4%E6%B5%81&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLpq5jljovnm7TmtYEiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ZRIhlW5XeKWrGER4PngpPPPOezsZ5IIO2XD9YcyvEJw&zhida_source=entity)（HVDC）供电，特别是[800V架构](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=800V%E6%9E%B6%E6%9E%84&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiI4MDBW5p625p6EIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MjY3ODM2NzE5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.r1CiM57sOC1b1OBhAzEqYYiiflp8xQtbCfYnpQJsP44&zhida_source=entity)为代表的新一代供配电方案，凭借其显著的能效与成本优势，正从技术备选走向主流实践。**本文将深入剖析这一技术变革的动因，解读800V HVDC的核心优势及其关键器件——[固态变压器](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E5%9B%BA%E6%80%81%E5%8F%98%E5%8E%8B%E5%99%A8&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLlm7rmgIHlj5jljovlmagiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9._IzbCsXxlp4YozAqlfe2CuZfklxB5FOeaT2mOeEYVS8&zhida_source=entity)（SST），并展望其带来的产业链新机遇。**

  

**01**

**市场现状：HVDC优势驱动替代浪潮**

[MIR DATABANK](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=MIR+DATABANK&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiJNSVIgREFUQUJBTksiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.SR_WYvFwZASNJmapoonm1FySCa-tpR-UYtayIO7Coq0&zhida_source=entity)

  

传统数据中心供配电系统从变电所变压器低压端开始，通过配电柜、UPS、列头柜、PDU等环节，将电能逐级输送至IT设备的电源模块，最终转换为直流电为计算、存储等部件持续供电。

  

在AI时代，出现了新的供配电方案：[高压直流系统](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E9%AB%98%E5%8E%8B%E7%9B%B4%E6%B5%81%E7%B3%BB%E7%BB%9F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLpq5jljovnm7TmtYHns7vnu58iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.p_VeAXCjgONPkIJbz6_EFIc_pIe6meFrGAItqYs-hTw&zhida_source=entity)（HVDC）。该系统主要由交流配电、[整流柜](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E6%95%B4%E6%B5%81%E6%9F%9C&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLmlbTmtYHmn5wiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.9QoF88mk5qWUMygm-KYDMRsu57z9Bw1_11jYSq9lDPQ&zhida_source=entity)、蓄电池、[直流配电](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E7%9B%B4%E6%B5%81%E9%85%8D%E7%94%B5&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLnm7TmtYHphY3nlLUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.VqBXCIr1AZF-V8yTePRnoO6WX6ROIb7eja3N7U0zXRA&zhida_source=entity)及监控模块等组成。其中，整流柜是核心部件，它由多个整流模块构成，正常时将380/400V交流电转换为240V直流电，为IT负载供电并为电池充电；市电异常时，则由蓄电池持续为负载供电。

  

UPS系统和HVDC[系统结构图](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E7%B3%BB%E7%BB%9F%E7%BB%93%E6%9E%84%E5%9B%BE&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLns7vnu5_nu5PmnoTlm74iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.yLMQlKrmbolOO5WZdB7etG8FzX-PmaA72u0cfXYNFok&zhida_source=entity)对比

![](./_resources/%E4%BB%8EUPS%E5%88%B0800V%20HVDC%EF%BC%9A%E4%B8%8B%E4%B8%80%E4%BB%A3%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83%E4%BE%9B%E7%94%B5%E4%BA%A7%E4%B8%9A%E8%B6%8B%E5%8A%BF%E4%B8%8ESST%E6%9C%BA%E9%81%87%20%20MIR%20DATABANK/95b643f7b09d5d7e609729a37f57b668_MD5.jpg)

信息来源：《HVDC和交流UPS供电系统的对比及其效益分析》

  

随着AI算力需求快速提升，具有显著优势的HVDC未来有望逐步替代交流UPS。HVDC相较于交流UPS，具有结构相对简单且可靠性高、占地面积小、投资成本低、运营成本低等优势。

  

HVDC与交流UPS特点比较

![](./_resources/%E4%BB%8EUPS%E5%88%B0800V%20HVDC%EF%BC%9A%E4%B8%8B%E4%B8%80%E4%BB%A3%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83%E4%BE%9B%E7%94%B5%E4%BA%A7%E4%B8%9A%E8%B6%8B%E5%8A%BF%E4%B8%8ESST%E6%9C%BA%E9%81%87%20%20MIR%20DATABANK/b975c8c55f015185e6235b66cfeca2f5_MD5.jpg)

信息来源：《HVDC和交流UPS供电系统的对比及其效益分析》

  

- **HVDC技术通过提升电压等级，可满足AI数据中心日益增长的供电需求。**
    

随着AI算力需求攀升，服务器功率密度显著增加。以[英伟达芯片](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E8%8A%AF%E7%89%87&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLoi7HkvJ_ovr7oiq_niYciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Z99Z2tzJTwX1ELhpakzzSfgCTBHULaJQtogBMYZPoaQ&zhida_source=entity)为例，其功耗已从A100的400W提升至B200的1000W以上，进而推动数据中心供电电压向更高等级发展。目前HVDC系统常用240V与336V两种电压，其中240V占主流，因其可兼容原有220V交流设备。未来，HVDC向更高电压升级，将进一步支持AI数据中心实现更高的功率密度。

  

- **HVDC省去逆变环节，损耗更低，可靠性更高。**
    

交流UPS供电需经过整流和逆变两次转换，而HVDC只需整流一次即可输出直流电，变换环节更少，有效降低了电能损耗。同时，交流UPS结构复杂，整流、逆变、静态开关等任一模块故障均会导致系统失效，因此其可靠性低于结构更简洁的HVDC系统。

  

- **HVDC系统在空间占用和综合成本上显著优于交流UPS。**
    

以100kW供电系统为例，相比传统的120kVA（1+1）冗余交流UPS，采用HVDC方案可节省面积约28%、降低建设成本约49%、减少运营成本约14%，综合效益突出。

  

**目前，国内HVDC市场集中度较高，中恒电气、[维谛技术](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E7%BB%B4%E8%B0%9B%E6%8A%80%E6%9C%AF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLnu7TosJvmioDmnK8iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.0mtPlXoUuw7TXKzNoCBW6s8Ok1Oyaco-2U4CI6zt4Jw&zhida_source=entity)等头部企业占据主要份额，但随着AI需求爆发，产业链正加速创新。**

  

**02**

**HVDC发展演进：从240V到800V**

MIR DATABANK

  

HVDC技术起源于海外，但在中国市场快速成熟。早期由中国电信运营商率先结合海内外经验推出了240V HVDC 和336V HVDC的两款架构，其中240V由中国电信主推，336V由中国移动主推。而后腾讯、阿里等国内头部互联网厂商在降本增效需求的推动下开始在自建数据中心中有所应用。由于国内服务器电源主要采用220V电源输入，大部分可直接兼容240V HVDC系统，因此也成为主流的HVDC技术路线。阿里巴巴、腾讯等互联网巨头率先在自建数据中心中规模应用，如杭州东冠机房、[张北](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E5%BC%A0%E5%8C%97&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLlvKDljJciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.abWoKJ467iVNMpTXw8hx5z9ueEMp4hW9zgrO5AvwyqI&zhida_source=entity)数据中心等均采用240V HVDC方案。

  

HVDC解决方案在数据中心的应用

![](./_resources/%E4%BB%8EUPS%E5%88%B0800V%20HVDC%EF%BC%9A%E4%B8%8B%E4%B8%80%E4%BB%A3%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83%E4%BE%9B%E7%94%B5%E4%BA%A7%E4%B8%9A%E8%B6%8B%E5%8A%BF%E4%B8%8ESST%E6%9C%BA%E9%81%87%20%20MIR%20DATABANK/47e54d0b0e0ad162f0507f81624b3a69_MD5.jpg)

信息来源：《数据中心新动力--高压直流技术应用现状与前景分析》

  

**随着AI服务器功率密度持续提高，转换效率和集成化程度更高的800V HVDC 电源产品愈发受到关注。**202年5月，英伟达联合维谛、英飞凌、纳微半导体、[施耐德电气](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E6%96%BD%E8%80%90%E5%BE%B7%E7%94%B5%E6%B0%94&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLmlr3ogJDlvrfnlLXmsJQiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Q0-x0LQvJ-ntFo23uarAMYWZKx1kr0mWiBa2Yf4oBRw&zhida_source=entity)等厂商成立供应商联盟，目标是在2027年实现800V HVDC架构的规模化应用，以支持单IT 机架1MW 及以上的功率需求。相较于传统HVDC 技术，800V HVDC技术优势在于：

  

- 传统54V直流架构在1MW机架中需200kg铜母线，而**800V HVDC可减少45%的铜用量，同时释放机架空间以容纳更多的GPU**；
    
- 减少带风扇的电源单元（PSU）数量，**降低散热需求（冷却成本可降低30%），同时PSU故障率减少使维护成本降低70%**；
    
- 传统的IT[机架式电源](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E6%9C%BA%E6%9E%B6%E5%BC%8F%E7%94%B5%E6%BA%90&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLmnLrmnrblvI_nlLXmupAiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.KK1FlBa4byzlCICo6pqbUXX2Wzq1504OCaF_S8MX_EE&zhida_source=entity)依靠冗余配置来减少停机时间，但这会导致频繁的维护周期，需要更换故障模块，**[高压直流输电系统](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E9%AB%98%E5%8E%8B%E7%9B%B4%E6%B5%81%E8%BE%93%E7%94%B5%E7%B3%BB%E7%BB%9F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLpq5jljovnm7TmtYHovpPnlLXns7vnu58iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.t0RheeTTSNUsqtBjYUBjvYZi5WAkPZaF0iqkfAAmmlc&zhida_source=entity)的故障检测机及维护保养更加便利**。
    

  

由于海外电网稳定性较差、停电频率较高，欧美数据中心运营商对于800V HVDC的需求较国内更加迫切，预计800V HVDC产品将首先在海外市场推广。

  

**03**

**SST机遇：中国厂商积极布局**

MIR DATABANK

  

HVDC做到800V电压这个等级，在之前是不可想象的，因为传统变压器作为电力转换设备，难以承受高的输入电压，但是随着半导体技术（宽禁带）的发展，用一个新的变压器就可以实现AC/DC的高校转换，就是固态变压器(SST)。

  

布局固态变压器的公司需具备的关键knowhow主要包括**电力电子技术、[高频变压器](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E9%AB%98%E9%A2%91%E5%8F%98%E5%8E%8B%E5%99%A8&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLpq5jpopHlj5jljovlmagiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.eXcQlQOn9gl0kpWd9pzZ_fGtrx1BQQA8JvOysIkR5mk&zhida_source=entity)技术、中压处理能力等，同时需要拥有数据中心项目经验和服务能力。**

  

由自身特点出发，可以梳理出当前切入布局固态变压器的国内厂商主要分为三种类型：

  

- **传统电力设备企业：**凭借在电网复杂工况多年的经验积累，在[中压侧](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E4%B8%AD%E5%8E%8B%E4%BE%A7&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLkuK3ljovkvqciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.SahSpgGL_2Q4VDlm8KaKC5mkdMCyI2upzqmjz2c26Dc&zhida_source=entity)技术具有较强的优势，部分公司已经有固态变压器产品应用在交直流混合微网等工程中。
    
- **AI 服务器电源企业：**对接数据中心项目具备经验，熟悉数据中心工况需求，同时在弱电侧有积累。
    
- **光储充企业：**依托电力电子技术起家，核心技术可迁移至数据中心项目拓展。
    

  

UPS 系统和HVDC 系统结构图对比

![](./_resources/%E4%BB%8EUPS%E5%88%B0800V%20HVDC%EF%BC%9A%E4%B8%8B%E4%B8%80%E4%BB%A3%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83%E4%BE%9B%E7%94%B5%E4%BA%A7%E4%B8%9A%E8%B6%8B%E5%8A%BF%E4%B8%8ESST%E6%9C%BA%E9%81%87%20%20MIR%20DATABANK/90361266e09c9fbb1272a6ff7eeed60e_MD5.jpg)

信息来源：《SST固态变压器行业深度—市场现状、发展空间、产业链及相关公司深度梳理》

  

**重点厂商介绍**

  

- **[中国西电](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E4%B8%AD%E5%9B%BD%E8%A5%BF%E7%94%B5&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLkuK3lm73opb_nlLUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.RR3J0yKhBdrbtw1V52yCVUlVS_77qzSTuhI3ZpXVbLs&zhida_source=entity)**
    

  

[中国西电电气股份有限公司](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E4%B8%AD%E5%9B%BD%E8%A5%BF%E7%94%B5%E7%94%B5%E6%B0%94%E8%82%A1%E4%BB%BD%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLkuK3lm73opb_nlLXnlLXmsJTogqHku73mnInpmZDlhazlj7giLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ixhANmC2sgf6DCEvrwmkHovP6pzdnRk2ovuIwbF3U9c&zhida_source=entity)位于陕西省西安市，成立于2008年，、主营业务涉及输配电及控制设备研发、设计、制造、销售、检测、相关设备成套、技术研究、服务与工程承包等。2025年前三季度营业收入为169.59亿元，同比增长11.85%；归母净利润为9.39亿元，同比增长19.29%。其变压器业务业绩约占40%。

  

![](./_resources/%E4%BB%8EUPS%E5%88%B0800V%20HVDC%EF%BC%9A%E4%B8%8B%E4%B8%80%E4%BB%A3%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83%E4%BE%9B%E7%94%B5%E4%BA%A7%E4%B8%9A%E8%B6%8B%E5%8A%BF%E4%B8%8ESST%E6%9C%BA%E9%81%87%20%20MIR%20DATABANK/fa4557c5c7a54d4905c904075b120a63_MD5.jpg)

  

- **[台达电子](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E5%8F%B0%E8%BE%BE%E7%94%B5%E5%AD%90&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLlj7Dovr7nlLXlrZAiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.DHuItldNFs2k99ncml9zHW7E4krv35ftgpuKoLYLyOw&zhida_source=entity)**
    

  

台达电子总部位于中国台湾，是全球领先的电源管理与散热解决方案提供商，成立于1971年，主要业务涵盖电力电子、自动控制、能源管理及智能绿建筑等领域。2025年前三季度营收约3932亿新台币，同比增长约28.12%；固态变压器产品归属于基础设施板块，前三季度整个基础设施板块占总营收比约31.25%。

  

2025年11月，台达电子在美国圣何塞OCP全球峰会上推出新一代 800V高压直流供能体系，以重电 + 电源跨领域技术突破，打通从10kV电网到GPU芯片的全链路供电闭环，为AI数据中心提供高效、安全、可扩容的终极供电解决方案。

  

台达电子800V直流体系的核心是固态变压器（SST），集成 SiC（碳化硅）MOSFET 第三代半导体器件，该设备可将10-35kV [中压交流电](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E4%B8%AD%E5%8E%8B%E4%BA%A4%E6%B5%81%E7%94%B5&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLkuK3ljovkuqTmtYHnlLUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.GNT9yY4okgEcR_RHF_wj6v0EYWgXXpgLgUmU7gOnrYc&zhida_source=entity)直接转换为[800V直流](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=2&q=800V%E7%9B%B4%E6%B5%81&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiI4MDBW55u05rWBIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MjY3ODM2NzE5LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjIsInpkX3Rva2VuIjpudWxsfQ.AfXJ6gkeG4jD2cDDpI2aOJHw0J_7qMjfAAjjuak0N7c&zhida_source=entity)，将传统6级转换链路压缩至2级，端到端总能效从89.1%提升至92.1%，转换效率高达98%。

  

![](./_resources/%E4%BB%8EUPS%E5%88%B0800V%20HVDC%EF%BC%9A%E4%B8%8B%E4%B8%80%E4%BB%A3%E6%95%B0%E6%8D%AE%E4%B8%AD%E5%BF%83%E4%BE%9B%E7%94%B5%E4%BA%A7%E4%B8%9A%E8%B6%8B%E5%8A%BF%E4%B8%8ESST%E6%9C%BA%E9%81%87%20%20MIR%20DATABANK/b6bf72606e4de035ab98b60de1026a91_MD5.jpg)

  

- **[特变电工](https://zhida.zhihu.com/search?content_id=267836719&content_type=Article&match_order=1&q=%E7%89%B9%E5%8F%98%E7%94%B5%E5%B7%A5&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3ODQ4OTA3MDEsInEiOiLnibnlj5jnlLXlt6UiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjc4MzY3MTksImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ASTs3Rmg_Xs9IqDSJmfyiApQa1aCNgYAaaD8jH205qE&zhida_source=entity)**
    

  

特变电工是中国领先的输变电设备制造企业，成立于1988年，总部位于新疆昌吉市， 1997年在上海证券交易所上市，是中国变压器行业“第一股”。公司以“传统电网 + 新能源”双轮驱动，兼具高端制造、工程总包、资源保障与技术创新能力。2025年前三季度总营收为729.18亿元人民币，同比增长0.84%，输变电业务占比接近50%。

  

目前，特变电工已对固态变压器产品进行研发，随着固态变压器应用场景增加，公司可迅速推进相关产品的市场化，但是现阶段应用有限。

  

**写在最后**

从UPS到800V HVDC，再到核心组件SST，数据中心供电技术的演进本质是对效率极致追求的体现。这一变革不仅局限于供电系统本身，更将催生与之配套的全直流生态链。

  

**还需值得关注的是，在800V HVDC电源供电系统下，暖通产品领域正面临新的电气化转型机遇。目前，适用于直流供电环境的暖通设备，包括直流制冷设备、直流输入间接蒸发冷却系统、直流DX系统、直流风机与水泵等，制造商还比较缺乏，产品选择相对有限。**

  

这一市场空白预示着暖通厂商将迎来新的业务增长点。随着800V HVDC在数据中心的规模化应用，与之匹配的直流暖通设备将成为刚需，推动暖通行业向高效化、电气化方向转型升级。

  

随着AI算力需求持续飙升，供电系统的高效化、集成化与绿色化将成为核心竞争力。从供电到制冷，整个数据中心能源链条正在经历深刻变革，中国企业有望在SST、直流暖通设备等新兴赛道实现技术突破，为全球数据中心产业注入新动能。