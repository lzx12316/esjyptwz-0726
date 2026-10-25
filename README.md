# 二手交易平台网站

> 🎓 **计算机毕业设计 · 二手交易平台网站**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/11.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>二手交易平台网站</h1>
<h2>项目概述</h2>
<p>本项目为二手交易平台网站，旨在构建一个高效、稳定的后端服务系统，解决个人闲置物品流通与信息交互需求。项目采用纯API架构模式，不包含独立的前端页面与后台管理界面，专注于业务逻辑处理与数据持久化。核心功能涵盖商品信息展示、论坛交流、订单配送管理及商家入驻支持。适用人群主要为需要发布或购买二手物品的用户及平台运营方。技术架构基于Spring Boot框架，集成MyBatis-Plus进行ORM映射，使用Druid作为数据库连接池，确保高并发下的数据访问性能与稳定性。</p>
<h2>技术架构</h2>
<p><strong>后端架构设计</strong>：
项目采用典型的分层架构，基于Spring Boot生态构建。控制层由多个Controller组成，负责接收HTTP请求并分发至业务层；业务层处理核心逻辑，如商品上架、评论审核、订单状态流转等；数据访问层通过MyBatis-Plus实现，简化CRUD操作并提供动态SQL支持。</p>
<p><strong>核心技术选型理由</strong>：</p>
<ol>
<li><strong>Spring Framework系列</strong>：利用<code>spring-core</code>、<code>spring-context</code>、<code>spring-webmvc</code>等模块构建轻量级、解耦的应用容器，支持RESTful API开发。</li>
<li><strong>MyBatis-Plus</strong>：相较于原生MyBatis，提供更便捷的通用Mapper和条件构造器，提升开发效率。</li>
<li><strong>Druid</strong>：阿里巴巴开源的高性能数据库连接池，具备强大的监控和扩展功能，适合生产环境的数据源管理。</li>
<li><strong>事务管理</strong>：引入<code>spring-tx</code>确保订单创建、库存扣减等关键业务场景的数据一致性。</li>
</ol>
<p><strong>数据库设计要点</strong>：
虽未提供具体表结构截图，但根据控制器推断，数据库需包含商品表（<code>shangpinxinxi</code>）、分类表（<code>shangpinfenlei</code>）、商家表（<code>shangjia</code>）、订单信息表（<code>dingdanxinxi</code>）、配送表（<code>dingdanpeisong</code>）、论坛帖子表（<code>forum</code>）、评论表（<code>discussshangpinxinxi</code>）及收藏表（<code>storeup</code>）。设计重点在于实体间的关联关系维护，如商品与分类的多对一关系，订单与用户的关联等。</p>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="架构图"></a></p>
<h2>功能模块</h2>
<p>根据提供的控制器列表及导航菜单，项目主要功能模块划分为以下部分：</p>
<h3>1. 商品交易模块</h3>
<ul>
<li><strong>商品信息 (<code>ShangpinxinxiController</code>)</strong>：负责商品的增删改查、详情展示及搜索过滤。支持用户浏览商品列表。</li>
<li><strong>商品分类 (<code>ShangpinfenleiController</code>)</strong>：管理商品的类别体系，便于用户按类筛选商品。</li>
<li><strong>商家管理 (<code>ShangjiaController</code>)</strong>：处理商家信息的注册、认证及店铺资料维护。</li>
<li><strong>文件服务 (<code>FileController</code>)</strong>：提供图片上传、下载等静态资源管理服务，支撑商品封面图等功能。</li>
</ul>
<h3>2. 订单与物流模块</h3>
<ul>
<li><strong>订单信息 (<code>DingdanxinxiController</code>)</strong>：生成订单、查询订单状态、取消订单等核心交易流程控制。</li>
<li><strong>订单配送 (<code>DingdanpeisongController</code>)</strong>：记录发货信息、物流单号及配送状态更新。</li>
</ul>
<h3>3. 社区互动模块</h3>
<ul>
<li><strong>论坛信息 (<code>ForumController</code>)</strong>：支持发帖、回帖、查看论坛内容，促进用户间交流。</li>
<li><strong>商品评论 (<code>DiscussshangpinxinxiController</code>)</strong>：允许用户对已购买商品发表评价，形成口碑反馈机制。</li>
<li><strong>聊天服务 (<code>ChatController</code>)</strong>：提供买家与卖家之间的即时通讯接口，辅助交易沟通。</li>
</ul>
<h3>4. 个人中心与配置模块</h3>
<ul>
<li><strong>我的收藏 (<code>StoreupController</code>)</strong>：管理用户感兴趣的商品收藏列表，支持添加与移除。</li>
<li><strong>系统配置 (<code>ConfigController</code>)</strong>：加载平台基础配置参数，如轮播图设置、公告信息等。</li>
<li><strong>通用接口 (<code>CommonController</code>)</strong>：提供字典数据获取、权限校验等公共辅助功能。</li>
</ul>
<h2>用户角色与权限</h2>
<p>由于项目为纯API架构且无明确的前台/后台路由区分，角色权限主要依据业务逻辑隐含划分。根据现有代码上下文，可识别出以下两类主要角色及其权限范围：</p>
<h3>1. 普通用户 (User)</h3>
<p>普通用户是平台的主要参与者，拥有以下权限：</p>
<ul>
<li><strong>浏览与搜索</strong>：访问“商品信息”、“商品分类”、“论坛信息”页面，查看公开内容。</li>
<li><strong>交易行为</strong>：在“我的发布”中管理自己发布的二手物品；在“订单信息”中创建新订单、查看历史订单；在“订单配送”中跟踪物流状态。</li>
<li><strong>互动参与</strong>：在“商品信息评论”中对商品进行评价；在“论坛”中发帖讨论；通过“聊天”功能联系其他用户。</li>
<li><strong>个人管理</strong>：在“个人中心”修改基本信息；在“我的收藏”中添加或移除收藏商品。</li>
</ul>
<h3>2. 商家 (Merchant)</h3>
<p>商家角色通常由特定用户升级或单独注册，拥有比普通用户更高级别的商品管理权限：</p>
<ul>
<li><strong>店铺经营</strong>：通过“商家”模块维护店铺资质与信息。</li>
<li><strong>商品上架</strong>：拥有更完善的“商品信息”管理权限，包括批量上传、库存调整等（具体差异取决于后端鉴权逻辑，此处基于控制器名称推断）。</li>
<li><strong>订单处理</strong>：在“订单信息”和“订单配送”中，商家视角可能侧重于接单、发货及物流录入，而非单纯的下单。</li>
</ul>
<p><em>(注：系统中未显式定义独立的“管理员”角色控制器，所有配置与管理操作可能通过超级权限账号复用上述控制器接口完成，或依赖<code>CommonController</code>中的隐式权限判断。)</em></p>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>轻量化API优先架构</strong>：摒弃传统MVC模式中的视图层耦合，完全聚焦于后端业务逻辑与数据服务，使得系统能够灵活对接多种前端载体（如Web、App、小程序），提升了系统的复用性和扩展性。</li>
<li><strong>完整的交易闭环设计</strong>：从商品发布、分类检索、在线沟通（Chat）、下单支付（订单信息）、物流配送到售后评价（评论）及社区交流（论坛），构建了端到端的二手交易生态链路。</li>
<li><strong>高性能数据访问层</strong>：结合MyBatis-Plus的简洁性与Druid连接池的高可用性，在保证开发效率的同时，优化了数据库连接管理与SQL执行性能，适应二手平台高频读写的特点。</li>
<li><strong>模块化社交属性</strong>：将论坛与商品评论分离但并存，既保留了垂直领域的专业评价，又提供了泛化的社区讨论空间，增强了用户粘性与平台活跃度。</li>
</ol>
<h2>部署环境</h2>
<p>为确保项目正常运行，需准备以下软件环境：</p>
<table>
<thead>
<tr>
<th align="left">组件</th>
<th align="left">版本建议</th>
<th align="left">说明</th>
</tr>
</thead>
<tbody><tr>
<td align="left"><strong>JDK</strong></td>
<td align="left">1.8+</td>
<td align="left">Java运行环境，推荐Oracle JDK或OpenJDK 8及以上版本以兼容Spring Boot。</td>
</tr>
<tr>
<td align="left"><strong>Maven</strong></td>
<td align="left">3.6+</td>
<td align="left">项目构建工具，用于依赖管理和打包编译。</td>
</tr>
<tr>
<td align="left"><strong>MySQL</strong></td>
<td align="left">5.7+ / 8.0+</td>
<td align="left">关系型数据库，存储商品、用户、订单等业务数据。需配置正确的字符集（utf8mb4）。</td>
</tr>
<tr>
<td align="left"><strong>IDE</strong></td>
<td align="left">IntelliJ IDEA / Eclipse</td>
<td align="left">开发调试工具。</td>
</tr>
<tr>
<td align="left"><strong>Postman/Curl</strong></td>
<td align="left">-</td>
<td align="left">用于测试API接口的工具，因项目无前端界面，需通过此类工具验证功能。</td>
</tr>
</tbody></table>
<p><strong>启动步骤简述</strong>：</p>
<ol>
<li>安装并配置MySQL数据库，创建对应Schema。</li>
<li>导入项目源码，配置<code>application.yml</code>中的数据库连接信息（URL、用户名、密码）。</li>
<li>使用Maven命令 <code>mvn clean package</code> 进行编译打包。</li>
<li>执行 <code>java -jar target/*.jar</code> 启动服务，默认端口通常为8080，可通过浏览器或API工具访问健康检查接口确认服务状态。</li>
</ol>
<h2>五、技术特性</h2>
<ul>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>后台管理端</h3>
<h4>页面-登录</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="页面-登录"></a></p>
<h4>页面-订单配送</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="页面-订单配送"></a></p>
<h4>页面-订单信息</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="页面-订单信息"></a></p>
<h4>页面-论坛</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="页面-论坛"></a></p>
<h4>页面-商家</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/06.jpg" alt="页面-商家"></a></p>
<h4>页面-商品分类</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/07.jpg" alt="页面-商品分类"></a></p>
<h4>页面-商品信息</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/08.jpg" alt="页面-商品信息"></a></p>
<h4>页面-商品信息评论</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/09.jpg" alt="页面-商品信息评论"></a></p>
<h4>页面-用户</h4>
<p><a href="https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github" title="查看完整源码"><img src="images/10.jpg" alt="页面-用户"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | 二手交易平台网站 |
| 运行截图 | 本文 10 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github](https://geekcode.top/archives/%E4%BA%8C%E6%89%8B%E4%BA%A4%E6%98%93%E5%B9%B3%E5%8F%B0%E7%BD%91%E7%AB%99?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
