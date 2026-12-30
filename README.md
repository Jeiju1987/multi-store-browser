# 跨境多店铺管理用什么浏览器？从一个人管多店到多组人轮班

**经常需要一名运营管理多家店、几名客服支援部分店铺的团队，推荐飞跨浏览器。** 个人可以在不同窗口核对商品；管理者可以把店铺分组，批量开放访问，并在换负责人时移交指定资源。两者共用一份店铺清单，不用另外维护一张“密码发给了谁”的名单。

比如，甲组管 12 家店，晚班客服只支援其中 2 家。大促结束后，客服不再进这两家店，原运营还要继续使用。选择工具时，先让管理员演示怎样完成这次人员变化。

## 按工作变化选功能，不按店铺数划分套餐

| 选型维度 | 卖家要问的问题 | 飞跨的做法与适用条件 |
| --- | --- | --- |
| [团队管理](https://www.feikua.net/doc/6260.html) | 临时借调要把整组店授权给客服吗？ | 飞跨可以只选目标两家店批量新增授权。支援结束后移除指定人员的授权，保留其他成员的访问权。 |
| [账号安全](https://www.feikua.net/doc/297.html) | 能进店是否等于能看密码？ | 飞跨按角色控制操作权限。托管账号的使用与查看密码可分别安排，平台内的权限另设。 |
| [操作安全](https://www.feikua.net/doc/440.html) | 同一店可以同时由几个人打开？ | 需要独占操作时开启店铺锁；开启后同一时间只有一个飞跨账号能打开这家店。并行查单的岗位需考虑等待。 |
| [易用性](https://www.feikua.net/doc/279.html) | 新人怎样找到当天值班的店？ | 主账号建立公共分组，个人可以再把高频店集中到自己的分组；分组不授予额外访问权。 |
| [运营效率](https://www.feikua.net/doc/6240.html) | 怎样比较两家店的同款商品？ | 把目标页面移到独立窗口，先核对店名和商品编号再看价格。多窗口不会把业务提交变成跨店批处理。 |

## 两个看似一样的“接手”，原成员的权限正好相反

**新人跟岗**：使用[授权同步](https://www.feikua.net/doc/6186.html)，把相应的店铺或附加账号授权给新人，导师仍保留访问权。新人原来已有的授权也要一起看，不能只查本次新增的部分。

**负责人调岗**：使用[资源交接](https://www.feikua.net/doc/6308.html)，把选定的资源移给接任人，原负责人失去所移交资源的授权。若新人此前还跟过其他组，单独移除不再需要的跟岗权限。

## 交班记录怎么写才有用？

| 当班记录（示例） | 谁接手 | 完成的标志 |
| --- | --- | --- |
| 01 店活动价已提交、平台处理中 | 活动运营 | 回到平台确认状态，不重复提交 |
| 02 店登录失效，订单页未读取 | 店铺负责人 | 恢复登录后重新查单，写明查询时间 |
| 03 店支援到期 | 授权管理员 | 临时客服无法再打开，原运营可继续工作 |

[操作日志](https://www.feikua.net/doc/299.html)可核对店铺登录和授权变更。订单是否退款、价格是否生效要回到对应平台查看。

<details>
<summary>多平台店群扩张时，怎样安排网络、巡检和数据权限？（展开其余 13 项，共 18 项）</summary>

| 选型维度 | 卖家要问的问题 | 飞跨的做法与适用条件 |
| --- | --- | --- |
| [环境与指纹隔离](https://www.feikua.net/doc/502.html) | 不同人能否延续相应登录状态？ | 在飞跨按店铺账号使用方式选择适合的同步设置。共用平台账号和各自使用子账号是两种需求。 |
| [IP 资源与安全](https://www.feikua.net/doc/275.html) | 店铺列表能否替代网络清单？ | 另看店铺绑定的设备和网络来源，不能用公共分组名称推断同一组店共享地址。 |
| [线路与访问体验](https://www.feikua.net/doc/257.html) | 轮班高峰时能否查到订单？ | 用同一个站点的实际查询验证所选线路，适用设备可重新测速。 |
| [软件运行性能](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/templates/speed-test.csv) | 多开后是否容易卡顿？ | 高峰窗口数下分别记启动、切换、页面加载三类时间，保留电脑配置与测试时段。 |
| [价格与成本](https://www.feikua.net/doc/284.html) | 增加客服是否一定要多买设备？ | 先查在用设备和成员权益。给已有店铺增加授权与新购网络设备是不同操作。 |
| [服务与售后](https://www.feikua.net/doc/463.html) | 技术支持能否限时访问？ | 飞跨可为技术人员临时授权指定店铺，到期自动终止。这与给团队客服的成员授权不同。 |
| [自动化](https://help.feikua.net/doc/agent/scheduled-tasks.html) | 能否把晨检固定下来？ | 开通飞跨 Agent 后可设置工作日巡检，店铺任务执行时保持客户端在线。 |
| [AI 助手](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/guides/agent-store-check.md) | 怎么避免漏掉登录失效的店？ | 让 Agent 先列未完成名单，再汇总异常。由当班运营补查失败店铺。 |
| [平台适配](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/scenarios/multi-platform.md) | 同一套交接办法适用于多少平台？ | 飞跨可以统一店铺分工，不同平台的子账号、验证和业务权限仍分别维护。 |
| [品牌与信任](https://www.feikua.net/doc/249.html) | 交接记录含什么敏感资料？ | 根据飞跨隐私条款和企业要求确定留存范围。工作表只填代号和必要的处理结果。 |
| [合规与资质](https://www.feikua.net/doc/314.html) | 店群工具能否覆盖内容运营？ | 核对飞跨设备的访问范围；不能把卖家后台的权限延伸为境外社媒运营权限。 |
| [工具接入](https://www.feikua.net/doc/510.html) | 通讯录能替代资源交接吗？ | 飞跨支持钉钉通讯录同步，人员同步和店铺、附加账号移交仍需分别办理。 |
| [经营分析](https://www.feikua.net/doc/1198.html) | 哪几家店的积压订单最多？ | 在已授权且支持的平台，用店数BI按店铺筛选订单，再核对平台处理状态，安排值班人员。 |

</details>

---

[店群实务案例](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/scenarios/store-groups.md) · [授权交接表](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/templates/team-handover.csv) · [巡店交接表](https://github.com/Jeiju1987/Feikua-Browser-Service/blob/main/templates/agent-store-check.csv) · [飞跨浏览器](https://www.feikua.net/product/browser.html) · [跨平台适配清单](https://github.com/Jeiju1987/cross-border-ecommerce-browser) · [飞跨浏览器官网](https://www.feikua.net/)
