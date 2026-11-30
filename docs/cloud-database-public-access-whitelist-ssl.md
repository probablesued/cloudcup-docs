# 云数据库公网地址与白名单：能走专有网络就不要开公网，来源不要写成 0.0.0.0/0

应用和托管数据库如果能放在同一张专有网络里，就用内网地址或私有 IP。公网地址、Public access、外网地址解决的是「客户端根本不在这张网络里」的问题，同时把数据库端口暴露到公网可扫描的范围。白名单、授权网络、绑在数据库上的安全组或服务器防火墙，决定的是谁可以发起连接；写成 `0.0.0.0/0` 或 `::/0`，等于允许所有来源去试这个端口。传输加密只保护链路上的字节，不代替来源限制。

备份保留多久、能不能回档、实例删掉以后备份还在不在，见 [云数据库自动备份、保留期与恢复演练](cloud-database-backup-restore.md)。那篇不在这里重复。云服务器弹性网卡或实例防火墙上的安全组、网络安全组、网络 ACL，见 [安全组与防火墙规则：只开放必要端口，避免把云服务器直接暴露到公网](security-group-firewall-least-exposure.md)。那一层守的是云服务器。本文写的是数据库实例自己的公网地址，以及白名单、授权网络、绑到数据库实例上的安全组或数据库防火墙。两层不是同一个开关：云服务器入方向放行了 3306，数据库侧仍可能拒绝；数据库放行了来源，云服务器自己的出方向如果收得很死，连接一样出不去。闲置的弹性公网 IP、负载均衡和 NAT 网关怎么清理，见 [闲置公网 IP、负载均衡与 NAT 网关：空转计费与清理清单](idle-public-ip-lb-nat-cleanup.md)。腾讯云开外网时自动带出的负载均衡，关闭外网后文档写会删掉，不要和那篇里手动购买、停用后仍可能计费的实例当成同一条。

核对时间：2026-11-30。资料核对日期：2026-11-30。公网默认开还是关、控制台入口、来源怎么写、`0.0.0.0/0` 的风险说明、SSL/TLS 是否强制、证书从哪下载、改白名单后已有连接会怎样，都来自这一天打开的官方页面，并附有链接。打不开、正文没有写明，或同一家两站说法不同的，下面按读到的原文分开写，不补成一套各云通用的按钮或统一默认值。

范围：阿里云中国站打开了 help.aliyun.com 上 RDS MySQL 的外网地址、IP 白名单、白名单常见案例、关联安全组和云端证书 SSL。国际站打开了 www.alibabacloud.com 上对应的外网地址、白名单和 SSL 三页，这三页带有 Last Updated。RDS SQL Server、PostgreSQL、MariaDB 的外网地址页没有打开。腾讯云中国站打开了 cloud.tencent.com 上 TencentDB for MySQL 的开启外网、外网连接、数据库安全组、SSL 和数据通信安全。国际站打开了 www.tencentcloud.com 的 Enabling Public Network Address 和 Setting SSL Encryption。国际站安全组逐步页和「通过外网地址连接」专页这次没有整页打开。AWS 使用 docs.aws.amazon.com 的全球文档，产品按 Amazon RDS 数据库实例（MySQL 的 SSL 与 `PubliclyAccessible`）核对，不是 Aurora 的操作步骤。没有打开 AWS 中国区 docs.amazonaws.cn。Azure 使用 learn.microsoft.com 的全球文档，产品按 Azure Database for MySQL Flexible Server 核对。由世纪互联运营的 Azure 没有打开。Azure Database for PostgreSQL Flexible Server 的网络和 TLS 页这次没有按同样深度打开。Google Cloud 使用 docs.cloud.google.com，只按 Cloud SQL for MySQL 核对公网 IP、授权网络、私有 IP 和 SSL。Cloud SQL for PostgreSQL、SQL Server 没有按同样深度打开。页面改版后，以你账号所属站点的当前文档为准。

## 先看这几件事

1. 能走专有网络就不要开公网。阿里云外网地址页写：外网地址会降低实例安全性，建议把应用迁到与 RDS 同地域、同网络类型的 ECS，用内网地址。腾讯云数据通信安全页写：私有网络中的 MySQL 默认只能被同一个私有网络里的 CVM 访问；必须走外网时配合安全组，业务访问仍建议内网。AWS 把「不公开」写成实例只有私有 IP，DNS 解析到私有地址。Azure 把专用网络接入写成没有公网终结点。Cloud SQL 私有 IP 页写：私有 IP 比公网 IP 更安全、延迟更低。

2. 公网地址开着，不等于来源已经放行。阿里云开通外网时如果选「否」，不会自动加白名单；`default` 分组里的 `127.0.0.1` 表示不允许任何外部 IP。腾讯云外网开了以后，安全组仍须放通内网端口（默认 3306），因为外网是映射到内网端口。AWS 写明：要从 VPC 外连接，实例必须可公开访问，并且安全组入站规则放行。Azure 公网接入默认不允许任何 IP。Cloud SQL 启用公网 IP 之后，还要把客户端地址写进授权网络。

3. `0.0.0.0/0` 不是各云通用的一个按钮，但打开的页面都把它或它的等价写法当成全网放行。阿里云开通对话框和白名单页写：加入 `0.0.0.0/0` 允许所有 IP，只建议测试时临时使用。腾讯云安全组页写 `0.0.0.0/0` 匹配所有 IPv4，`::/0` 或 `0::0/0` 匹配所有 IPv6；「放通全部端口」模板写有一定安全风险。AWS Security Hub 把安全组来源写成 `0.0.0.0/0` 或 `::/0` 的情况列为开放暴露。Azure 这次打开的防火墙页没有出现 `0.0.0.0/0` 这串字符；它把「允许 Azure 内的服务和资源访问」写成放行所有来自 Azure 的连接，包括其他客户的订阅。Cloud SQL 这次打开的授权网络页没有单独的 `0.0.0.0/0` 风险原句，授权网络要填的是客户端公网 IPv4 或 CIDR。

4. 传输加密的默认值不是同一句话。阿里云 RDS MySQL 的 SSL 默认关闭；不开启强制加密时，客户端仍可以走非加密。腾讯云 SSL 开关默认未打开，这次打开的 SSL 页没有写「打开开关后服务器拒绝非加密连接」。AWS 上 MySQL 9.7 的 `require_secure_transport` 默认是 `1`（ON），MySQL 8.4 及更低默认是 `0`（OFF）。Azure Database for MySQL Flexible Server 默认 `require_secure_transport = ON` 且 `tls_version = TLS 1.2`，并默认拒绝 TLS 1.0 和 1.1。Cloud SQL 的 SSL 模式默认是 `ALLOW_UNENCRYPTED_AND_ENCRYPTED`，允许加密和非加密；使用公网 IP 时，该页强烈建议强制所有连接走 SSL。

5. 收紧来源，不一定马上踢掉已经连上的会话。阿里云中国站白名单常见案例写：白名单修改只对新建连接生效，已建立的连接不会自动断开，要立刻生效必须手动断开再连；大约 1 分钟生效，且不会因此做主备切换。Cloud SQL 写：从授权网络删掉一个地址后，来自该地址的已有连接不会断开，要断开需重启实例。腾讯云关闭外网页写关闭后无法再通过该外网域名和端口访问，没有写已建立的 TCP 会话是否立刻被拆掉。AWS 修改 `Public access` 的设置页写变更立即生效、不发生停机；这次打开的 RDS 安全组页没有写改入站规则后已有会话是否断开。Azure 公网接入页写防火墙变更最多大约 5 分钟才生效，没有写已有连接会不会被拆掉。

6. 同一条域名在 VPC 内外解析到哪里，各云不一样，不能合成一句「内网机器用了公网域名就一定绕出公网」。AWS 的 CreateDBInstance 写明：实例可公开访问时，从 VPC 外连，DNS 解析到公有 IP；从同一 VPC 内连，解析到私有 IP。阿里云内外网是两套地址，外网地址页没有写在 VPC 内解析外网域名会落到哪一个 IP。Azure 公网接入页写流量走公共互联网路径，服务器不在你的虚拟网络里。Cloud SQL 的公网 IP 和私有 IP 是分开配置的地址。

## 对照

下表只填这次打开的页面写明的规则。单元格写「本次文档未写明」，是因为对应页面没有打开，或打开了但正文没有这句。不要把某一格抄到旁边的云。

| 产品 | 公网地址默认 | 允许来源 | 页面怎么写全网放行 | 传输加密默认 | 改访问范围后，已有连接 |
| --- | --- | --- | --- | --- | --- |
| 阿里云 RDS MySQL，中国站 | 默认有内网地址，不能释放。外网地址要手动开通 | IP 白名单。也可在实例上关联 ECS 安全组，两边命中都可以访问 | 开通对话框可选把 `0.0.0.0/0` 加入白名单，仅建议测试。白名单页写避免全放行 | SSL 默认关闭。强制加密是另一步，且有版本条件 | 白名单只影响新建连接，已有连接不断开。约 1 分钟生效 |
| 阿里云 RDS MySQL，国际站 | 与中国站同方向。Last Updated: Aug 26, 2026 | 白名单页与中国站同方向。Last Updated: Oct 19, 2026 | 同样把 `0.0.0.0/0` 写成安全风险，仅用于临时测试 | SSL 默认关闭。Last Updated: Oct 13, 2026。版本表和中国站不完全相同，见下文 | 国际站白名单页和这次没有打开的国际站「常见案例」里，没有读到「已有连接不断开」 |
| 腾讯云 MySQL，中国站 | 同账号、同地域、同 VPC 的 CVM 走内网。外网地址手动开启 | 绑到数据库实例的安全组。外网连接页还写了账号主机位，以及自建公网 CLB 的安全组 | 安全组来源可以填 `0.0.0.0/0`（全部 IPv4）或 `::/0`（全部 IPv6）。「放通全部端口」模板写有风险 | 数据安全里的 SSL 默认未打开。前提是 5.6/5.7/8.0，双节点或三节点 | 关闭外网后不能再用该外网域名。已有会话是否立刻断开，本次文档未写明 |
| 腾讯云 MySQL，国际站 | Enabling Public Network Address，Last updated: 2026-03-23 17:33:18。手动开启，业务访问用私网 | 开启页写健康检查要在安全组放通 `100.64.0.0/10`。安全组逐步页这次没有整页打开 | 本次打开的两页没有把 `0.0.0.0/0` 单独写成一句禁令 | SSL 默认关闭。Last updated: 2026-10-12 10:04:53。证书有效期 20 年 | 与中国站开启页同方向：关闭后域名释放。已有会话是否立刻断开，本次文档未写明 |
| AWS RDS 实例 | API 未指定 `PubliclyAccessible` 时分两种，不是一律关闭，见 AWS 节。控制台预选项这次没有写成一句「默认 No」 | 关联到实例的 VPC 安全组。该页写默认网络访问关闭 | Security Hub 把来源 `0.0.0.0/0` 或 `::/0` 写成开放安全组 | MySQL 9.7 默认要求 TLS。8.4 及更低默认不要求 | 改 Public access：立即生效，修改页写不发生停机。改安全组规则后的已有会话，本次文档未写明 |
| Azure MySQL Flexible Server | 创建时在公网接入和 VNet 集成里选一种，之后不能改这种接入方式 | 公网接入用服务器级防火墙。默认不允许任何 IP。最多 500 条 | 防火墙页没有 `0.0.0.0/0` 原文。「允许 Azure 内的服务」会放行所有 Azure 连接，包括其他客户订阅 | 默认强制 TLS 1.2。可以改成 OFF，页面不建议 | 防火墙变更最多约 5 分钟生效。已有连接是否断开，本次文档未写明 |
| Cloud SQL for MySQL | 公网 IPv4 要单独启用，启用后是静态地址。创建向导是否默认勾选，本次文档未写明 | 直连公网 IP 必须配置授权网络。私有 IP 上，RFC 1918 客户端被隐式授权 | 授权网络页没有 `0.0.0.0/0` 风险原句。不能把 `10.0.0.0/8` 等三段私网再填进授权网络 | SSL 模式默认允许加密和非加密。公网 IP 时强烈建议强制 SSL | 删除某个授权地址不断开已有连接。要断开，重启实例 |

## 阿里云 RDS MySQL

中国站规则来自 help.aliyun.com。国际站三页的按钮名是英文，Last Updated 写在各节。国际站账号不要只按中文菜单操作。

### 内网地址默认就有，外网地址要申请

[申请或释放外网地址](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/apply-for-or-release-a-public-endpoint-for-an-apsaradb-rds-for-mysql-instance)（页上「更新时间」栏为空）把地址分成两种：

| 地址 | 文档写明的规则 |
| --- | --- |
| 内网地址 | 默认提供，不用申请，也不能释放。可以切换网络类型。ECS 与 RDS 在同一地域且网络类型相同（都是专有网络时还要同一 VPC，见白名单页附录）时，走内网，不必申请外网。该页写内网安全性高，并且能拿到 RDS 的最佳性能 |
| 外网地址 | 必须手动申请，不需要时可以释放。适用场景是：ECS 与 RDS 不同地域或网络类型不同，或者阿里云以外的设备要访问。该页把外网地址写成会降低安全性，请谨慎使用 |

计费这一页写得很明确，这里只引用，不另加单价：申请外网地址，以及之后经外网地址连接产生的公网流量（出方向和入方向），均不收费。常见问题又写：不限制内网和外网带宽，内网和外网流量（出、入）均免费。这是 RDS 这一页的原文，不要套到其他云，也不要理解成「任何公网产品都不收费」。

路径：RDS 实例列表，选地域，打开实例，左侧「数据库连接」。申请点「开通外网地址」，释放点「关闭外网地址」。集群系列也可以在基本信息页的实例拓扑图上做。对话框里要选是否把 `0.0.0.0/0` 加入白名单：

- 选「是」：允许所有 IP，仅建议测试阶段临时使用。
- 选「否」：不自动添加。外网地址开通后，还要自己把具体公网 IP 写进白名单。

警告写明：把 `0.0.0.0/0` 加入白名单有安全风险，测试完要重新配置。查本机公网 IP，该页写的命令是 `curl ipinfo.io/ip`。

释放后再申请，新外网地址和已释放的那个不一致，连接配置要改成新地址。若外网地址上已经开了 SSL，释放外网前必须先关 SSL；关 SSL 会重启实例，建议低峰期做。外网连接地址分配后不会自己变，只有主动释放或重新申请才变。连接地址不能设成固定 IP：主备切换或配置变更可能导致 IP 变化，该页建议代码里用连接地址，而不是把当时解析到的 IP 写死。

国际站 [Request or release a public endpoint](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-mysql/apply-for-or-release-a-public-endpoint-for-an-apsaradb-rds-for-mysql-instance)（Last Updated: Aug 26, 2026）对默认内网、外网手动申请、流量不收费、`0.0.0.0/0` 仅用于临时测试、释放后地址会变、释放前若开了 SSL 必须先关，与中国站同方向。英文按钮是 Database Connection、Apply for Public Endpoint、Disable Public Endpoint。

### 白名单：默认拒绝，`127.0.0.1` 不是放行

[设置 IP 白名单](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/configure-an-ip-address-whitelist-for-an-apsaradb-rds-for-mysql-instance)（页上未见具体更新日期）写：实例创建后，要把 IP 加进白名单，该地址上的设备才能访问。另有一条不显示的系统白名单，给系统账号做维护，不是你的业务来源。

路径：实例左侧「白名单与安全组」，在 `default` 分组上点修改。也可以新建分组，分组只用于管理，所有分组里的 IP 权限相同。多个 IP 用英文逗号分隔，逗号前后不能有空格。该页写单个实例最多 1000 个 IP 或 IP 段；同一页后面的报错说明又写单个白名单分组最多 1000 个。两句都保留。零散 IP 可以收成 CIDR，例如 `10.10.10.0/24`。

模式：MySQL 5.5、5.6、5.7 且存储为高性能本地盘的实例可以切到高安全模式，其他版本或存储类型用通用模式。高安全模式下，公网 IP 放到经典网络分组，专有网络 ECS 的私网 IP 放到专有网络分组。放错分组时，白名单常见案例写：写在专有网络分组里的地址只能从专有网络访问。

该页的安全建议：

- 开通公网有风险，白名单只放业务需要的公网 IP，避免 `0.0.0.0/0`。
- 优先用白名单减少非法连接尝试，再配合 SSL 和密码复杂度。该页没有写密码策略的具体参数，这里不补。
- 把整个 VPC 大段（例子是 `172.16.0.0/12`）加进去，段内所有 IP 都能访问。要最小权限，就改成具体 ECS 的私网 IP。
- 希望内网放开、外网只允许指定 IP 时，内网分组写 VPC 网段，外网分组写指定公网 IP。这是通用模式下用分组区分的写法。高安全模式还要再看网络类型分组，两套不要混用。

内网条件在同一页的附录：同一地域，网络类型相同；都是专有网络时 VPC ID 也要相同。任意一条不满足，就不能走内网。不满足时，ECS 要加的是公网 IP，并且要先有外网地址。本地设备加的是本机公网 IP，命令是 `curl ipinfo.io/ip` 或 `curl ifconfig.me`。该页说明：公网 IP 在数据库升级或变更时可能变化；查 IP 的网站也可能不准，对不上就按外网无法连接那篇排查。这篇外网无法连接的专页这次没有打开，不转述它的步骤。

没有固定 IP 时，该页写不要设 `0.0.0.0/0`。它给的办法是动态 DNS、把流量收到固定 IP 的反向代理或负载均衡再只加那一个 IP，或者 IP 只在一段里变时定期更新白名单。这是官方原文，不是绕过审核的做法。

不要删 `default`（里面有 `127.0.0.1`），也不要改系统分组 `ali_dms_group`、`hdm_security_ips`。DMS、DTS、DAS 会自动带出 `dms`、`dts`、`hdm_security_ips`。2020 年 12 月之后新建的实例，`hdm_security_ips` 对用户不可见。白名单常见案例写：日志里不认识的 IP，先看是不是 DAS 用的这组地址，不要删。

[白名单常见案例](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/whitelist-common-cases-and-issues)（页上未见具体更新日期）把几个容易写错的值分开：

- 白名单里只有 `127.0.0.1`：不允许任何 IP 访问。
- 写成 `0.0.0.0`：不是有效 CIDR。若要允许所有 IP，应写 `0.0.0.0/0`，并且只建议连接测试时临时使用，测完移除。
- 已经是 `0.0.0.0/0` 时，不能再「排除某一个 IP」。白名单是默认拒绝、显式允许，没有黑名单。要收紧，先去掉 `0.0.0.0/0`，再只加需要的地址。
- 白名单看的是直接连数据库的客户端。网站前面有 CDN 时，通常加的是应用服务器出口，不是 CDN 节点。间歇性失败、一开 `0.0.0.0/0` 就好，该页认为可能是客户端 IP 或 DNS 解析在变。

国际站 [Configure an IP address whitelist](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-mysql/configure-an-ip-address-whitelist-for-an-apsaradb-rds-for-mysql-instance)（Last Updated: Oct 19, 2026）对 1000 条上限、高安全模式的适用范围、避免 `0.0.0.0/0`、不要删 `default`、内网条件，与中国站同方向。英文入口是 Whitelist and SecGroup。国际站这一页没有收录中国站「常见案例」里关于已有连接、1 分钟生效和黑名单的问答，下面那三句只标在中国站。

### 关联到 RDS 的安全组，不是 ECS 网卡上的那条规则

[设置安全组](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/set-security-group)（页上未见具体更新日期）写的是另一条入口：在 RDS 上关联一个 ECS 安全组，该安全组里的 ECS 可以访问这台 RDS。版本范围是 MySQL 8.4、8.0、5.7、5.6。

可以同时设 IP 白名单和安全组。白名单里的 IP，以及被关联安全组里的 ECS，都可以访问。白名单常见案例的问答是同一句。所以「某个 IP 没在白名单里却能连上」，除了查是不是有 `0.0.0.0/0`，还要查关联的安全组是不是包含它。

限制：只能加与 RDS 网络类型相同的安全组，专有网络实例只能加带 VPC 标识的安全组。切换网络类型后，原来的安全组失效，要重新加。单个实例最多 10 个安全组。部分地域暂不支持，那些地域用 IP 白名单。路径：白名单与安全组，安全组页签，添加安全组。

这和 ECS 安全组入方向是否放行 3306 不是同一层。网卡上的规则怎么写，见安全组一文。国际站的「设置安全组」专页这次没有打开，10 个上限和「部分地域不支持」不要直接套到国际站账号。

### 白名单改完，旧连接还在

中国站白名单常见案例写了两层时间：

- 保存后大约 1 分钟生效。不是点确定的那一秒。
- 只对新建连接生效。已经建立的连接，不会因为添加或删除 IP 而自动断开。要从某个 IP 上立刻掐断，需要手动断开旧连接再重连。
- 调用 ModifySecurityIps 不会导致主备切换，该页也写这和备节点复制延迟没有直接关系。

因此：刚从白名单删掉办公网出口，旧会话仍可能继续查数据。这是这一页的原文，不是故障。

### SSL：默认关，云端证书一次只保护一个地址

[使用云端证书快速开启 SSL](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/configure-a-cloud-certificate-to-enable-ssl-encryption)（页上未见具体更新日期）写：SSL 默认关闭。它加密的是客户端和 RDS 之间的传输，防止监听、截取和篡改。开启之后如果没有打开强制加密，客户端仍可以选择加密或非加密。打开强制加密后，客户端或数据库代理的非加密连接会被拒绝。

中国站前提：SSL 功能用于 MySQL 8.4、8.0、5.7、5.6。强制加密要求 MySQL 8.4，或者 MySQL 8.0、5.7 且内核小版本大于等于 20241130。非 Serverless 基础系列转成 Serverless 基础系列后，SSL 要重新开。有的实例即使版本符合也会报不支持，该页写先升级内核小版本。

云端证书和自定义证书都只保护 1 个连接地址。云端证书有效期 365 天。自定义证书有效期由你定，自定义证书的配置页这次没有打开。

开启或关闭 SSL 会重启实例（该页写所有版本），出现实例切换，建议低峰期做，应用要能自动重连。更新证书时，MySQL 5.6、5.7、8.4 会重启，MySQL 8.0 不重启。加密连接会明显增加 CPU，该页建议只在有加密需求的外网链路上使用，内网相对较安全、一般不必加密。这是建议，不是「内网禁止开 SSL」。

路径：数据安全性，SSL 页签，打开「未开通」旁边的开关，选择加密内网链路或外网链路，只能选一条。需要强制时再开「是否开启强制加密」。开通大约 1 分钟。只读实例不继承主实例的 SSL，要在只读实例自己的页面上单独开。

证书在同一页签「下载 CA 证书」。压缩包里有 PEM（多数客户端）、JKS（Java，密码是 `apsaradb`，不能改）、p7b（少数要 PKCS#7 的 Windows 应用）。客户端校验用的是这份 CA，用来确认服务器身份，防止中间人。该页写 RDS MySQL 目前不支持在 SSL 握手时验证客户端身份，访问控制靠白名单和账号。

MySQL 5.7.11 及以后的客户端用 `--ssl-mode`：

| 值 | 该页写明的行为 |
| --- | --- |
| `DISABLED` | 不加密 |
| `PREFERRED`，或不加这个参数 | 尝试加密，不行就退回非加密 |
| `REQUIRED` | 必须加密，否则失败 |
| `VERIFY_CA` | 必须加密，并用本地 CA 验证服务器证书 |
| `VERIFY_IDENTITY` | 在 `VERIFY_CA` 之上，再核对证书里的主机名或 IP 是否与实际连接的一致 |

强制加密打开后，非加密会被拒绝。国际站把客户端侧能连上的模式写成只有 `REQUIRED`、`VERIFY_CA`、`VERIFY_IDENTITY`。中国站写的是「只能使用 SSL 加密连接」，没有把 `PREFERRED` 再排除一次。两句都保留：服务器拒绝的是非加密；`PREFERRED` 在强制加密的服务器上能否协商成功，以你使用的客户端为准，本文不补测试结果。

也可以对单个账号要求加密，例如 `ALTER USER 'testuser'@'%' REQUIRE SSL;`。这是账号属性，不是上面的实例级强制开关。

云端证书到期前不更新，加密连接的客户端会连不上。即将到期时，中国站写通过短信、邮件和站内信提醒。可以做计划内自动更新；自动更新后，客户端不用重新下载 CA。手动更新在 SSL 页签的「更新有效期」。

国际站 [Configure the SSL encryption feature](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-mysql/configure-a-cloud-certificate-to-enable-ssl-encryption)（Last Updated: Oct 13, 2026）默认关闭、一次只保护一个地址、证书 365 天、JKS 密码 `apsaradb`、只读实例不继承，与中国站同方向。下面这些不要并成一句：

- 国际站「能使用 SSL」的版本表列的是 8.0、5.7、5.6，并按高可用、集群、基础版分开；表里没有 8.4。强制加密一节又写 MySQL 8.4、8.0 或 5.7，且小版本大于等于 20241130。中国站把 8.4 写进 SSL 功能的版本前提，TLS 表里也有 8.4。
- 国际站 TLS 表没有 8.4 这一行。中国站写 8.4 只支持 TLS 1.2 和 1.3。
- 更新证书：国际站写 5.6 和 5.7 会重启，8.0 不重启，影响表里没有单列 8.4。中国站写更新证书时 8.4 会重启。
- 到期提醒：国际站写邮件或站内信。中国站还写了短信。
- 国际站开启、关闭 SSL 的影响表把 5.6、5.7、8.0 都写成会重启并触发主备切换。中国站写开启或关闭对所有版本都会重启。

TLS 1.0 和 1.1 已在 2021 年被 IETF 废弃（RFC 8996），两边都建议 TLS 1.2 及以上。中国站还写：5.7 的 20230831 和 8.0 的 20230930 把 OpenSSL 升到 3.0 后，用 `ssl_cipher` 默认值 `"ALL:@SECLEVEL=0"` 恢复了 TLS 1.0 和 1.1；如果业务只使用 TLS 1.2 及以上，建议把 `ssl_cipher` 设成空串。国际站有同一段。

## 腾讯云 TencentDB for MySQL

中国站来自 cloud.tencent.com。国际站只打开了开启外网和 SSL 两页。国际站安全组的菜单不要用中国站逐步页直接代替。

### 私有网络默认，外网要手动开

[数据通信安全](https://cloud.tencent.com/document/product/236/42036)（最近更新时间：2024-10-17 22:03:12）写：私有网络里的 MySQL，默认只能被同一个私有网络中的 CVM 访问。CVM 不在同一个私有网络时，可以申请外网，但该页不建议用外网访问数据库；必须用时，配合安全组做客户端访问控制。

[开启外网连接地址](https://cloud.tencent.com/document/product/236/102016)（最近更新时间：2026-03-23 17:00:52）写：外网访问的故障不计入整体可用性；外网会降低安全性，只推荐管理、测试或辅助管理，不提供可用性 SLA，业务访问用内网。用外网域名，不要用外网 IP。调整规格、重新开通外网、网络升级都可能导致外网 IP 变化。

自北京时间 2024 年 5 月起，外网底层是负载均衡 CLB。开启后，系统在同地域自动创建一个简约型 CLB。该页的限额是：并发连接 2000，新建连接 200/s，包量不限制，入带宽 20Mbps，出带宽 20Mbps。这是架构限额，不是单价。费用这一页写：开启外网的功能免费；自动创建的负载均衡可以免费使用，开启成功后不产生费用。开启前会检查账户，余额小于 0 不能开。关闭外网后，对应的 CLB 会自动删除；关闭时 CLB 在 3 到 5 分钟内下线。

2024 年 5 月中旬起，CLB 健康检查来源是 `100.64.0.0/10`。简约型 CLB 健康状态异常时，该页写在数据库安全组里放通这个网段。这是健康检查来源，不是业务客户端来源，不要把它理解成「必须对全网开放」。

地域：广州、上海、北京、成都、重庆、南京、中国香港、新加坡、首尔、东京、硅谷、弗吉尼亚、法兰克福、雅加达、利雅得的主实例支持开启外网。只读实例以控制台为准。不支持的地域，该页指向通过 CLB 自行开外网，那一页这次没有打开，不写购买 CLB 的步骤。

路径：MySQL 控制台，实例详情，外网地址处点开启，确定。生效大约 5 分钟，之后用系统分配的域名和端口。关闭前要确认没有系统还在用这个地址。关闭后域名释放，再次申请不保证域名不变。

[外网连接](https://cloud.tencent.com/document/product/236/102006)（页上未见更新日期）把三种连接的计费写成：内网「暂不收费」，外网「暂不收费」，云联网另见云联网计费说明，云联网的价目这次没有打开。常见问题又写「外网连接免费使用，暂不收费」。外网适用开发和辅助管理，不建议正式业务，原因包括可能被入侵或攻击，以及 DDOS、突发大流量等导致外网不可用。这是可用性说明，不是备份或恢复。

同一页的地域问答没有列出雅加达和利雅得，开启外网页的使用限制列了这两地。两页不一致时，以你账号控制台能否点开为准，不要把问答里较短的名单当成已经删掉了开启页上的地域。

国际站 [Enabling Public Network Address](https://www.tencentcloud.com/document/product/236/58097)（Last updated: 2026-03-23 17:33:18）对默认建议私网、外网不计入 SLA、用域名而不是 IP、CLB 限额、余额小于 0 不能开、健康检查 `100.64.0.0/10`、大约 5 分钟生效、关闭后 3 到 5 分钟下线 CLB，与中国站同方向。费用用词不同：国际站写自动创建的 CLB can be tried for free，开启公网能力 complimentary，成功后该 CLB incur no charges。不把中国站的「免费使用」和这三句合并成一个新的承诺。英文入口在实例详情的 Public IP Address，按钮是 Enable 和 Disable。

### 数据库上的安全组：入站生效，出站对数据库不生效

[管理云数据库安全组](https://cloud.tencent.com/document/product/236/9537)（页上未见更新日期）写：安全组是有状态的虚拟防火墙，用来控制一台或多台云数据库的访问。云数据库和云服务器共享安全组列表，但规则是绑到数据库实例上之后才管这台数据库。目前只支持私有网络的内网访问和外网访问，不支持基础网络。数据库没有主动出站流量，所以出站规则对云数据库不生效。主实例、只读实例和灾备实例可以配。

创建安全组在云服务器控制台的安全组页。模板：

- 「放通全部端口」：默认放通全部端口到公网和内网，该页写具有一定安全风险。
- 「放通 22、80、443、3389 和 ICMP」：该页写此模板对云数据库不生效。
- 自定义：再建规则。连接 MySQL 时，该页推荐类型选 MySQL(3306)。

来源可以是单个 IPv4 或网段。`0.0.0.0/0` 表示匹配所有 IPv4。IPv6 用 `::/0` 或 `0::0/0` 表示匹配所有 IPv6。也可以引用安全组 ID：当前安全组表示关联了这个安全组的云服务器。策略默认允许；拒绝是丢弃数据包并且不回应。

注意这几句，它们和「只开了外网」直接相关：

- 内网默认端口 3306，改过端口就要放通新端口。
- 外网端口由系统分配，不能改。外网开启后仍受安全组控制，配置时要放通的是内网端口 3306，不是把外网端口当成另一套规则。
- 控制台安全组页上的规则，对内网地址和外网地址（如果已开启）一起生效。

案例表里，来源一列同时写了「全部 IP：`0.0.0.0/0`」和「指定 IP」。这是案例给出的两种填法，不是建议生产使用全部 IP。

绑定路径：MySQL 实例管理页的安全组页，配置安全组。可以在购买时绑，也可以买完再绑。只支持私有网络实例。

外网连接页解释了为什么外网也要放通内网端口：外网是后端集群访问数据库内网端口，做端口映射再转发出去。自查失败时，该页还写了云服务器这一层：CVM 安全组的出站如果目标不是 `0.0.0.0/0` 且协议端口不是 ALL，要把 MySQL 的外网地址和端口加到 CVM 出站。MySQL 安全组入站则要放通内网端口。两句话同时成立：CVM 出站是云服务器防火墙，MySQL 入站是数据库安全组。只改其中一层，对不上另一层的限制。

「开启外网后如何只允许指定 IP」这一问，外网连接页的回答不是「在数据库安全组来源里填单个 IP」，而是：改数据库账号的授权主机地址，或者自己用公网 CLB 转发，用 CLB 上的安全组限制来源。安全组页则写数据库安全组规则对外网地址同样生效，来源可以填指定 IP。两页都打开了，操作前对一下自己用的是实例上的安全组、账号主机位，还是另外购买的 CLB。主机位和自建 CLB 的逐步页这次没有打开。

国际站安全组逐步页这次没有整页打开。中国站的模板名称、`::/0` 写法和「出站对数据库不生效」，不要直接当成国际站现行菜单。

### SSL：默认关，打开和关闭都会重启

[设置 SSL 加密](https://cloud.tencent.com/document/product/236/76511)（最近更新时间：2026-10-10 15:25:31）写：非加密连接在网络上是明文，有被窃听、篡改、冒充的风险。SSL 保护的是数据库和客户端之间的流量，不保护已经落在库里的数据，并且会增加连接响应时间。

前提：版本 MySQL 5.6、5.7 或 8.0；架构双节点或三节点；引擎 InnoDB 或 RocksDB。TLS 表只列了 5.7 和 8.0：5.7 不支持 TLS 1.0 和 1.1，支持 1.2 和 1.3；8.0 四个版本都支持。5.6 在前提里，不在这张 TLS 表里。单节点、云盘版是否支持，这一页没有写，不补。

开关默认未打开。路径：实例管理，数据安全，SSL，打开后确定。打开时会重启实例以加载证书，业务要能重连。只读实例打开 SSL 会同步到同一只读组里的其他只读实例。这和阿里云「只读实例不继承」相反，不要互相套用。

然后下载证书，有效期 20 年。压缩包 `TencentDB-CA-Chain.zip` 里有 p7b、jks（Java 的 truststore 和 keystore，密码是 `tencentdb`）、pem。每开启或关闭一次 SSL，证书都会新生成，客户端要换新的 CA。关闭同样会重启，用来卸载证书。

命令行：5.7 和 8.0 客户端可以用 `--ssl-ca` 加上 `--ssl-mode=REQUIRED` 或 `VERIFY_CA`。该页推荐 REQUIRED 和 VERIFY_CA，并写这两档都要求验证服务器证书；`VERIFY_IDENTITY` 还要求客户端使用的主机名与证书里的标识一致，否则客户端拒绝连接。MariaDB 客户端和 MySQL 5.6 客户端的参数不同，用该页给出的 `--ssl` 或 `--ssl-ca`，不要把 5.7 的 `--ssl-mode` 套到 5.6 客户端上。

同一页的 PHP 示例加了 `MYSQLI_CLIENT_SSL_DONT_VERIFY_SERVER_CERT`，用来关掉主机名校验，否则可能报证书不匹配。页面同时存在「推荐 VERIFY_CA」和「PHP 示例不校验主机名」。要校验身份时，按命令行那一节选 `VERIFY_CA` 或 `VERIFY_IDENTITY`，不要只复制会关掉主机名校验的那一个标志。

国际站 [Setting SSL Encryption](https://www.tencentcloud.com/document/product/236/48452)（Last updated: 2026-10-12 10:04:53）对默认关闭、重启、20 年有效期、每次开关都重新生成证书、只读组同步、密码 `tencentdb`，与中国站同方向。压缩包成员的英文写成 jsk file，中国站写成 jks 文件。下载后以压缩包里的实际文件名称为准，不要因为英文页多了一个字母就去找一个不存在的扩展名。国际站这一页同样没有写「打开 SSL 后服务器拒绝所有非加密连接」。

## AWS RDS

本节是 Amazon RDS 数据库实例。CreateDBInstance 里 Aurora 在未指定子网组时的默认公开性与非 Aurora 不同，Aurora 的连接步骤这次不展开。全球文档在 docs.aws.amazon.com。docs.amazonaws.cn 没有打开，中国区账号不要只凭下面的默认值推断。

### Public access 和私有 IP 是同一条 DNS 的两种解析

[Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)（页上未见更新日期）写：实例在 VPC 里启动后就有一个私有 IP，这个私有地址不能从公网直接访问。Public access 决定在私有 IP 之外是否再有公网可达性。

可公开访问时：从 VPC 内部解析，DNS 端点落到私有 IP；从 VPC 外部解析，落到公有 IP。真正能不能连上，仍由安全组入站规则决定。安全组没有放行，公开访问也不会通。另外，子网组里的子网都要是公有子网，并且子网所在 VPC 要有互联网网关。子网是公有还是私有，取决于路由表和网络 ACL。不要在一个对外公开的实例的子网组里混用公有和私有子网；把其中一块子网改成私有后，落在那块子网上的实例从 VPC 外就到不了。VPC 还要打开 DNS hostnames 和 DNS resolution。

不公开时，DNS 名称解析到私有 IP。常见做法是：Web 放在公有子网，数据库放在私有子网，只有 Web 能访问数据库。从办公网或机房访问这样一台实例，该页写可以用 Site-to-Site VPN 或 Direct Connect，而不是把实例改成公开。这两份专页这次没有打开，不写配置步骤。

改这个开关的位置：修改实例，Connectivity 里的 Additional connectivity configuration，Public access。[修改设置](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ModifyInstance.Settings.html)（页上未见更新日期）写：CLI 是 `--publicly-accessible` 或 `--no-publicly-accessible`，API 参数是 `PubliclyAccessible`。变更立即发生，忽略 apply immediately，并且这次读到的这张表写明不发生停机。所有数据库引擎都有这项。立即生效且不写停机，不等于安全组里旧会话的行为；安全组那一页没有写旧会话。

[CreateDBInstance](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateDBInstance.html)（页上未见更新日期）对「创建时没写这个参数」给了分叉，不要记成一个默认值：

- 没有指定 `DBSubnetGroup`：Aurora 默认 `false`，非 Aurora 默认 `true`。
- 指定了 `DBSubnetGroup`：默认 `false`，除非子网组的名字就是 `default`，那时默认 `true`。
- `PubliclyAccessible` 为 true，但子网组所在 VPC 没有互联网网关，API 返回错误。

控制台创建向导里 Yes/No 哪一个被预选，这次打开的创建说明页只解释了两个选项的含义，没有写预选值。看控制台上当前选中的是哪一个，不要用 API 的分叉代替控制台。

[ModifyDBInstance](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_ModifyDBInstance.html) 又写了一句：`PubliclyAccessible` 只适用于 VPC 中的实例；实例必须位于公有子网，并且这个参数要打开，才算可公开访问。变更立即应用，与 `ApplyImmediately` 无关。

[Security Hub 的 RDS 暴露说明](https://docs.aws.amazon.com/securityhub/latest/userguide/exposure-rds.html)（页上未见更新日期）把可公开访问写成潜在的攻击入口，包括端口扫描、暴力破解和针对引擎的利用尝试。处置是：不需要从互联网访问时，修改实例，关掉公开访问。同一页把开放安全组定义成允许任意 IP 不受限制地访问，并点名来源 `(0.0.0.0/0 or ::/0)`。需要保留公开访问时，把安全组收紧到可信 IP 或地址段。它还区分了「配置上看起来可达」和「从互联网扫描确认端口确实接受连接」。这是 Security Hub 的说明，不是 RDS 控制台上的一个新开关。

### 安全组绑在数据库实例上，默认不放行入站

[Controlling access with security groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html)（页上未见更新日期）写：VPC 安全组控制进出数据库实例的流量。默认情况下，数据库实例的网络访问是关闭的。规则可以用来源地址段、端口，或另一个安全组。同一个安全组上的入站规则，会作用到所有关联了它的数据库实例。该页写一个安全组最多 20 条规则。这是这一页的原文；配额能否提高，配额页这次没有打开。

来源写成另一个安全组时，表示允许使用那个安全组的实例（通常是应用服务器）进来，而不是允许整个 VPC。出站规则通常不适用于数据库实例，除非实例自己要当客户端，例如带向外链接的 Oracle。创建安全组用的是 EC2 API 或 VPC 控制台的 Security Group，不是在 RDS 里另做一套规则语言。

该页的分层例子是：应用安全组允许客户端访问 EC2；数据库安全组的来源填应用安全组，端口与数据库端口一致（MySQL 常用 3306）；创建实例时把数据库放进第二个安全组。EC2 入方向开了 3306，并不等于数据库安全组已经允许应用进来。

关联方式：RDS 控制台 Modify，或 `modify-db-instance` 的 `--vpc-security-group-ids`。不指定时，CreateDBInstance 写默认用子网组所在 VPC 的 default 安全组。default 安全组里具体有哪些规则，以 VPC 控制台当前规则为准，这次没有把 default 安全组的规则表再打开一遍。

从 VPC 外连接，[Connecting to your MySQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html)（页上未见更新日期）要求三件事同时成立：实例可公开访问，安全组入站放行，以及其他连接条件。连接串里的主机用端点的 DNS 名，端口用端点上的端口。如果使用 IAM 数据库身份验证，该页要求走 SSL/TLS。IAM 身份验证的逐步页这次没有打开。

### SSL：除了 MySQL 9.7，默认不强制

[Requiring SSL/TLS for all connections](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-ssl-connections.require-ssl.html)（页上未见更新日期）用参数 `require_secure_transport`：

- MySQL 9.7 默认 `1`（ON）。不走 SSL/TLS 的连接会被拒绝。要允许非加密，在自定义参数组里设为 `0`。
- MySQL 8.4 及更低默认 `0`（OFF）。需要强制时设为 `1`。

改参数组即可，该页写不需要重启实例。设为 ON 后，客户端建立不了加密连接时，会看到类似 `MySQL Error 3159 (HY000): Connections using insecure transport are prohibited while --require_secure_transport=ON.` 的错误。

[Using SSL/TLS to encrypt a connection](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)（页上未见更新日期）写：SSL/TLS 加密客户端和实例之间的数据，并可以选用服务器证书做身份校验。当前用于签发服务器证书的 CA 是 `rds-ca-rsa2048-g1`（默认）、`rds-ca-rsa4096-g1`、`rds-ca-ecc384-g1`，后两个支持自动轮换。默认 CA 可以用 `modify-certificates` 按账号改掉。用这三种 CA 时，RDS 管理服务器证书，并在过期前自动轮换。

服务器证书有效期取决于引擎和版本：如果该版本支持不重启轮换，有效期 1 年；否则 3 年。控制台在实例的 Connectivity & security、Endpoints 下的 Security 里可以看到 Certificate authority；有的话还会显示 CA 日期和实例证书过期日。CLI 用 `describe-db-instances`。`describe-certificates` 的 `ValidTill` 是 CA 的有效期，和实例服务器证书的 1 年或 3 年不是同一个字段。

客户端要校验服务器时，下载对应区域的证书包，或商业区通用的 `global-bundle.pem` / `global-bundle.p7b`。信任库里只放根 CA，不要放入中间 CA，否则自动轮换时可能连不上。RDS Proxy 使用的是 AWS Certificate Manager 的证书；走代理时不用下载这套 RDS 证书，也不用为代理连接去更新应用。代理的 TLS 专页这次没有打开。

MySQL 客户端 `--ssl-mode` 的逐步页这次打开后没有载入正文，不把阿里云那张 `PREFERRED` / `VERIFY_CA` 表抄成 AWS 的客户端参数说明。证书包下载地址和「是否强制」以上面两页为准。

## Microsoft Azure

本节只写 Azure Database for MySQL Flexible Server，文档在 learn.microsoft.com。PostgreSQL Flexible Server 的防火墙和 TLS 没有按同样深度打开。世纪互联运营的 Azure 文档没有打开；下面有一处全球文档提到 China regions 和 Mooncake，会标明那是全球页上的句子。

### 三种接法，公网和 VNet 集成创建后不能对调

[网络概述](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking)（ms.date：2026-01-05）写了三种：

- 公网接入：通过可公开解析的 DNS 访问。允许哪些 IP，由防火墙规则决定。
- 专用终结点：虚拟网络里的主机经 Private Link，用私有 IP 访问。
- 专用网络接入（虚拟网络集成）：服务器部署进你的虚拟网络，没有公网终结点，同 VNet 或对等 VNet 里的资源用私有 IP 访问，不必再配专用终结点。虚拟网络以外的客户端用 VPN 或 ExpressRoute。

创建之后不能在「公网接入」和「虚拟网络集成」之间修改。该页写的改法是时间点还原，还原步骤不在本文。公网接入模式下，仍可以按需启用或关闭专用终结点，也可以再关掉公网访问。虚拟网络集成的服务器不能再有公网终结点，也不能再换到另一个虚拟网络或子网。

无论哪种，该页都要求连接串使用 FQDN `服务器名.mysql.database.azure.com`，不要把当时的私有 IP 或公有 IP 写进主机名，因为 IP 不保证不变。访问控制在服务器级，不在库或表；库表权限用 MySQL 自己的角色。连接加密对两种接法都可用，细节在 TLS 页。

同一页写了自定义端口，并把范围印成 between 250001 and 26000，默认端口 3306。250001 到 26000 读不成一个可用区间。本文不把这组数字当成可填写范围，创建时以门户当前校验为准。该页同时写：自定义端口在创建后不能改。

### 公网接入：默认一条 IP 都不允许

[公网接入概述](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-public)（ms.date：2026-01-05）写：公网接入让服务器通过互联网访问。公网终结点是可公开解析的 DNS。只有你允许的 IP 能连。默认没有任何 IP 被允许，可以在创建时加，也可以创建后加。服务器不在你的某一个虚拟网络里，流量不走私网，走的是公共互联网路径。

防火墙规则就是「允许一个 IP 或一段」。来源不在规则里时，客户端会看到错误。最多 500 条。规则必须是 IPv4，写成 IPv6 会校验失败。变更最多大约 5 分钟才生效。动态公网 IP 连不上时，该页的办法是向 ISP 要分配给这些客户端的地址段并加进规则，或者改用静态 IP。不要为了动态 IP 去放行整个互联网；这一页没有提供 `0.0.0.0/0` 这种写法。

「允许 Azure 服务和 Azure 内部资源公开访问」会把防火墙配成允许所有来自 Azure 的连接，包括其他客户订阅里的连接。该页要求这时用登录账号和权限把人限制住。没有固定出口 IP 的 Azure 服务才会考虑这个选项。[门户防火墙页](https://learn.microsoft.com/en-us/azure/mysql/security/security-how-to-manage-firewall-portal)（ms.date：2026-07-17）把同一选项再说了一遍，并建议需要安全访问时改用专用网络接入（VNet 集成）。

门户路径：创建时 Networking 页，Connectivity method 选 Public access (allowed IP addresses)，填写规则名、起始 IP 和结束 IP。只允许一个地址时，起始和结束填同一个。创建之后：服务器的 Settings，Networking。Add current client IP address 加的是门户看到的那台电脑的公网 IP，可能和你访问 Azure 时真正的出口不一致，保存前要核对，必要时改起始和结束。该页举例可以用搜索引擎查自己的 IP。删除规则后仍要点 Save。

打开防火墙只表示客户端可以尝试连接。账号或密码不对，仍然会被拒绝。防火墙不代替数据库账号。

### 专用终结点，以及关掉公网之后防火墙不能再改

[Private Link](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-private-link)（ms.date：2025-07-21）写：专用终结点是某个虚拟网络和子网里的一个私有 IP。启用 Private Link 只适用于创建时选择了公网接入的 Flexible Server。虚拟网络集成那种「从一开始就没有公网终结点」的服务器，不走这一节。

专用终结点可以和防火墙并存，结果分三种：没有防火墙规则、也没有专用终结点时，服务器不可访问；所有已批准的专用终结点都被删除或拒绝、又没有公网接入时，同样不可访问。禁止公网流量之后，只能从专用终结点进来，并且不能再改防火墙规则。这个「拒绝公网」开关不影响 SSL 和 TLS 配置。门户上怎么点 Deny Public Network Access，该页指向另一篇操作文，那篇这次没有打开，不写点击顺序。

从本地机房走公网终结点时，要把出口 IP 写进防火墙。该页认为这适合开发测试，生产环境难管理。Private Link 可以配合 ExpressRoute 专用对等或 VPN，然后关掉公网，不再用基于 IP 的防火墙。专用终结点上还可以用网络安全组限制谁能访问这个私有 IP。这是终结点网卡上的 NSG，不是 Flexible Server 公网防火墙上的规则。

同时删除服务器和专用终结点可能遇到 Internal Server error。该页建议先删专用终结点，停一下，再删服务器。

### TLS：默认强制 1.2，证书校验不要钉死中间证书

[TLS 概述](https://learn.microsoft.com/en-us/azure/mysql/security/security-tls)（ms.date：2026-07-17）写：Flexible Server 默认用 TLS 1.2 接受加密连接，并默认拒绝 TLS 1.0 和 1.1。默认参数是 `require_secure_transport = ON` 且 `tls_version = TLS 1.2`。TLS 1.3 是建议配置，只支持 8.0 及以上。传统应用可以把 `require_secure_transport` 设为 OFF，该页把「完全关闭 TLS」标成支持但不建议。TLS 1.0 或 1.1 的组合写成不再可用。该页还写：2025 年 8 月 31 日起，仍在使用 TLS 1.0 或 1.1 的服务器开始被强制升级，依赖这两个版本的连接之后任何时候都可能失败。

不支持的两项：TLS 双向认证（用客户端证书做 mTLS），以及自定义服务器证书。密码套件不能改；`tls_version` 为 TLS 1.2 或 1.3 时，默认强制 FIPS 密码套件。

根 CA 当前是 DigiCert Global Root G2 和 Microsoft RSA Root CA 2017。全球文档里的 China regions 一句写：目前还包括 DigiCert Global Root CA，2026 年春节之后改为 DigiCert Global Root G2。这是 learn.microsoft.com 上的句子，不是世纪互联产品页。中间 CA 和服务器证书会例行轮换，而且不提前公告。该页明确不支持两件事：把中间 CA 放进信任库，以及把单张服务器证书钉死。这样做时，微软更换中间 CA 或轮换服务器证书，应用会在没有预告的情况下连不上。根 CA 的更换会提前通知。建议的做法是客户端做完整校验，信任库里保留上述根 CA。

[用 TLS 连接](https://learn.microsoft.com/en-us/azure/mysql/security/security-tls-how-to-connect)（ms.date：2026-07-17）写：下载 DigiCert Global Root G2 和 Microsoft RSA Root Certificate Authority 2017，连接前把两张证书合在一起；合并步骤指向「如何更新客户端根证书存储」，那一页这次没有打开。同一页的命令行示例只下载了 `https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem`，并用 `--ssl-mode=REQUIRED --ssl-ca=...`。示例下面的注记又写：完整校验（`sslmode=VERIFY_IDENTITY`）时，连接串要使用 `<servername>.mysql.database.azure.com`。示例用的是 REQUIRED，完整校验那一句用的是 VERIFY_IDENTITY。两句都在这一页上，不要只抄其中一条。未加密连接会得到 ERROR 3159，前提是服务器仍要求安全传输。该页还写 Government、Public 和 Mooncake 都要下载 DigiCert Global Root G2。Mooncake 出现在这句里，不表示本文打开了世纪互联的产品文档。

`require_secure_transport` 设为 OFF 时，如果客户端仍然发起加密连接，该页写服务器会接受。关掉强制，不是禁止加密。

## Google Cloud SQL for MySQL

文档在 docs.cloud.google.com。下面只写 MySQL。

### 公网 IP 要启用，授权网络另配

[配置公网 IP](https://docs.cloud.google.com/sql/docs/mysql/configure-ip)（Last updated 2026-11-27 UTC）写：可以给实例配置公网 IPv4，并用授权地址限制来源。不能把私有网络（例子是 `10.x.x.x`）写成授权网络。MySQL 实例不支持 IPv6。IPv4 会自动分配一个静态地址。实例处于关闭（deactivated）时，这个 IP 地址会产生一笔 small charge。定价页这次没有打开，不写金额，也不把它说成「一定免费」或「一定按某个单价」。

使用公网 IP 接受连接时，该页要求同时配置 SSL。私有 IP 的配法在另一页。

启用公网 IP 的控制台路径：Cloud SQL 实例页，点实例名，Connections，Networking，勾选 Public IP，Add network，用 CIDR 填写要允许的地址，Done，Save。`gcloud sql instances patch INSTANCE_NAME --assign-ip` 用来补上 IPv4。授权网络用 `--authorized-networks` 更新时，要带上希望保留的全部地址，因为这一操作写的是新的列表。清空用 `--clear-authorized-networks`。

如果服务器 CA 模式是共享 CA 或客户管理的 CA，启用公网 IP 需要重启。重启可能造成停机。该页写：从授权网络删除一个地址后，来自该地址的已有连接不会断开；要断开这些连接，重启实例。

### 授权网络：公网必填，私网的 RFC 1918 被隐式包含

[授权网络](https://docs.cloud.google.com/sql/docs/mysql/authorize-networks)（Last updated 2026-11-24 UTC）写，下面两种直连必须把客户端地址配成授权网络：

- 客户端直连实例的公网 IP。
- 客户端直连实例的私有 IP，且客户端地址不是 RFC 1918。

控制台同样在 Connections、Networking。勾选 Public IP 后，在 Authorized networks 里新增范围。Use My IP 会填入你访问 Google Cloud 控制台的那台客户端的 IPv4。使用 IPv6 的客户端没有这个按钮。走 VPN 或代理时，Use My IP 不会显示那台机器的真实地址，该页写这是设计如此。办公网如果出口不固定，只点一次 Use My IP，下一次出口变了就会连不上。该页没有写「因此可以填 `0.0.0.0/0`」。

`gcloud` 和 REST 的说明都写：配置授权网络会替换现有列表。少带一个地址，等于把它删掉。

不能再手工加入的范围：

| 范围 | 该页的说明 |
| --- | --- |
| `10.0.0.0/8` | RFC 1918，Cloud SQL 已经自动、隐式包含 |
| `172.16.0.0/12` | 同上 |
| `192.168.0.0/16` | 同上 |

授权网络实现在 Cloud SQL 实例虚拟机上的本地防火墙。这和 VPC 防火墙上的规则不是同一处。公网 IP 页的排障表还写：使用私有 IP 时，要确认 VPC 网络的防火墙允许数据库端口的入站，MySQL 是 3306，并且对等连接状态为 ACTIVE。私有 IP 连不上时，两处都要看：实例上的授权网络，以及 VPC 防火墙。

同一页的控制台示例把 CIDR 写成 `10.10.10.0/24`。限制表又说 `10.0.0.0/8` 不能作为授权网络加入。示例数字和限制表冲突。添加时以限制表为准，不要把 `10.10.10.0/24` 当成一条可以保存的公网授权。

### 私有 IP：控制台里新项目默认是 Private Service Connect

[私有 IP](https://docs.cloud.google.com/sql/docs/mysql/private-ip)（Last updated 2026-11-24 UTC）写：私有 IP 比公网 IP 安全性更好、延迟更低，也可以做跨地域，以及连到外部来源。两种方式可以只用一种，也可以一起用：

- Private Service Connect：可以从多个 VPC 连接，包括跨云和本地 VPC。该页把它推荐为优于 private services access 的方式，因为地址空间、扩展和安全控制更好。对新项目，控制台里的默认私有 IP 连接方式是 Private Service Connect。
- Private services access：较早的方式，基于 VPC Network Peering，只允许来自一个 VPC 的连接；要连多个 VPC 需要额外配置。

用控制台创建实例时，在 Connections 里选择 Private IP 之后，可以选 Private Service Connect（默认）、Private Service Access，或两者。Private Service Connect 的实例看不到客户端 IP。两种方式同时开启时，不能再改 private services access 所关联的 VPC。具体的 API 和 IAM 前提在配置专页，那两页这次没有打开，不写命令。

### SSL：默认不强制，公网 IP 时页面建议强制

[为实例配置 SSL](https://docs.cloud.google.com/sql/docs/mysql/configure-ssl-instance)（Last updated 2026-11-24 UTC）写：实例创建时会自动生成服务器证书，并建议强制所有连接使用 SSL/TLS。SSL 模式有三档：

| 模式 | 行为 |
| --- | --- |
| `ALLOW_UNENCRYPTED_AND_ENCRYPTED` | 默认。加密和非加密都允许。加密连接不校验客户端证书 |
| `ENCRYPTED_ONLY` | 只允许 SSL/TLS。不校验客户端证书 |
| `TRUSTED_CLIENT_CERTIFICATE_REQUIRED` | 只允许加密，并且要有有效的客户端证书。这是双向认证 |

控制台：Connections，Security。三个选项对应 Allow unencrypted network traffic（不建议）、Allow only SSL connections、Require trusted client certificates。`gcloud` 用 `--ssl-mode=`。该页建议用 SSL mode，不再用旧参数 `require-ssl`；如果两处都改，不要让它们互相冲突。

使用公网 IP 而又不强制 SSL 时，非加密连接仍然允许。因此该页强烈建议：走公网 IP 就强制所有连接使用 SSL。

Cloud SQL Auth Proxy 或 Cloud SQL Connectors 的连接会自动做 SSL/TLS，并且无论 SSL 模式如何，都会校验客户端和服务器身份。代理的安装页这次没有打开，不写启动参数。能用代理或连接器时，不必为了让笔记本直连而把授权网络放开。

MySQL 8.0 及更高版本：把 SSL 模式改成 `TRUSTED_CLIENT_CERTIFICATE_REQUIRED`，或从这一档改走，会重启实例。8.0 及更高版本的其他 SSL 模式变更，以及更早版本的全部 SSL 模式变更，不需要重启。更换 SSL/TLS 证书也可能要重启。需要重启时由 Cloud SQL 自动做，重启可能造成停机。

服务器证书的有效期看 CA 模式：每实例 CA（per-instance CA）是 10 年；共享 CA 或客户管理的 CA 是 1 年。客户管理的 CA 如果自己把有效期设得更短，服务器证书可能短于 1 年。过期后，配置了校验 CA 或校验主机名的客户端无法再建立安全连接。可以打开自动轮换，或在过期前手动轮换。通知时间是到期前 90、30、10、2 和 1 天。证书状态在 Connections 的 Security 页：Upcoming、Active、Previous。只要服务器证书仍有效，该页写不必主动管理它。客户端证书要另建并下载到运行 mysql 客户端的机器上，创建客户端证书的逐步页这次没有整页展开。

## 检查清单

每台还在用的数据库做一遍。菜单以你登录的站点为准。

1. 应用如果和数据库在同一张专有网络、同一个 VPC 或同一对等网络里，连接串用的是内网地址、私有 IP 或专用终结点，而不是公网地址。阿里云还要核对地域、网络类型和 VPC ID。腾讯云中国站核对是不是同一主账号、同一地域、同一 VPC。
2. 不需要公网的实例，公网是关的。阿里云没有外网地址。腾讯云外网地址处不是开启状态，自动创建的 CLB 已随关闭删除。AWS 的 Public access 是不公开，并且实例在私有子网。Azure 如果创建时选了虚拟网络集成，确认没有公网终结点；如果创建时是公网接入、现在只想走专用终结点，确认公网访问已经按 Private Link 那一页关掉。Cloud SQL 不需要公网时，Public IP 未启用。
3. 仍需公网时，来源不是 `0.0.0.0/0` 或 `::/0`。阿里云所有白名单分组里都没有 `0.0.0.0/0`，开通对话框当时如果选过「是」，已经改回具体 IP。腾讯云数据库安全组的入站来源是指定 IP、指定网段或应用安全组，而不是「放通全部端口」。AWS 数据库安全组没有来自 `0.0.0.0/0` 或 `::/0` 的数据库端口。Azure 没有勾选「允许所有 Azure 服务」，除非确实没有固定出口并且账号权限已经收紧。Cloud SQL 的授权网络是具体的公网 IPv4 或网段。
4. 来源和真实出口一致。办公网或家宽 IP 会变时，阿里云和 Azure 都写了不要依赖一个会变的单地址硬扛，也不要因此改成全网。Google Cloud 的 Use My IP 在代理或 VPN 后面不是机器的真实地址。腾讯云还要看数据库安全组入站，以及客户端那一侧的出站是不是把数据库地址挡住了。
5. 云服务器网卡上的安全组，和数据库自己的白名单或防火墙，两处都看过。只在 ECS、CVM 或 EC2 上放行 3306，不算数据库已经授权。
6. 传输加密和来源是两件事。走公网的连接，按该云打开的页面配置校验：阿里云外网链路若已开 SSL，客户端用 `VERIFY_CA` 或 `VERIFY_IDENTITY` 并带上下载的 CA；需要拒绝非加密时再开强制加密，并确认版本符合。腾讯云若已开 SSL，用当前这把 CA，因为每次开关都会换证。AWS 核对 `require_secure_transport` 是不是你期望的默认（9.7 与 8.4 及更低不同），校验服务器时用区域包或 `global-bundle.pem` 里的根 CA。Azure 保持默认的 TLS 1.2 强制，信任库放根 CA，不钉中间证书。Cloud SQL 走公网 IP 时，SSL 模式不是默认的「加密和非加密都允许」。
7. 收紧之后，旧会话处理过。阿里云中国站要手动断开旧连接，白名单大约 1 分钟后才对新连接生效。Cloud SQL 删授权地址不断开旧连接，要断开就得接受一次重启。腾讯云、AWS 安全组和 Azure 防火墙，这次没有读到「会自动踢掉旧会话」，变更后用新连接做一次验证，不要只看保存成功。
8. 国际站、AWS 中国区和世纪互联再打开对应站点的当前页。本文没有用中国站的 1 分钟、10 个安全组或短信提醒去覆盖阿里云国际站，也没有用 docs.aws.amazon.com 代替 docs.amazonaws.cn。

## 常见坑

- 把 ECS、CVM、EC2 或虚拟机网卡上的安全组当成数据库白名单。阿里云要在 RDS 的白名单里加 IP，或在 RDS 上关联 ECS 安全组。腾讯云要在 MySQL 实例的安全组页绑定，并且放通的是内网端口。AWS 要改关联到数据库实例的那个 VPC 安全组。Azure 公网接入改的是服务器防火墙；虚拟机子网的 NSG 不在那条公网路径上。这最后一句是根据「服务器不在你的虚拟网络里、流量走公共互联网」作的读法，不是防火墙页上的原句。
- 只开通了公网地址，白名单或安全组仍是默认拒绝。阿里云 `default` 里只有 `127.0.0.1` 时，外网地址存在也连不上。腾讯云外网映射的是内网端口，安全组没放通 3306 时外网端口没有用。AWS 公开访问但安全组没有入站规则，仍然拒绝。Azure 默认没有任何防火墙规则。Cloud SQL 只勾了 Public IP、没有授权网络时，公网客户端不在允许范围内。
- 把 `0.0.0.0` 当成 `0.0.0.0/0`。阿里云写 `0.0.0.0` 不是有效 CIDR。真正的全网放行是 `0.0.0.0/0`，并且只建议测试，测完要删。已经写成全网之后，阿里云不能再排除某一个 IP。
- 办公网出口写进白名单后，第二天换了 IP。阿里云写公网 IP 不固定，查询网站也可能不准。Azure 写动态地址应向 ISP 要地址段或改静态 IP，并且门户里的「当前客户端 IP」可能不是真实出口。Cloud SQL 的 Use My IP 在 VPN 或代理后不是机器本身的地址，IPv6 客户端不能用这个按钮。腾讯云这次打开的页面没有写「办公网 IP 会变」这句；来源仍要按安全组或账号主机位核对。
- 在 VPC 里的应用填写了公网地址，却以为已经走内网。AWS 的官方行为相反：同一条端点在 VPC 内解析到私有 IP，在 VPC 外解析到公有 IP，所以「用了端点就一定出公网」不是 AWS 这一页的说法。阿里云内外网是两个地址，应选用内网地址；外网域名在 VPC 内解析到哪里，外网地址页没有写。Azure 公网接入的流量走公共互联网，服务器不在你的 VNet 里。Cloud SQL 要连私有 IP，就不要把公网 IP 填进连接串。
- 腾讯云外网端口和安全组端口搞反。外网端口不能改，安全组要放通的是内网 3306（或你改过的内网端口）。健康检查网段 `100.64.0.0/10` 是 CLB 探测来源，不是业务白名单。
- 收紧白名单以后，旧连接还在跑，误以为没有生效。阿里云中国站写旧连接不断开。Cloud SQL 写删除授权地址不断开，除非重启。重启在阿里云开闭 SSL、腾讯云开闭 SSL、Cloud SQL 切换到要求客户端证书时，才是文档写明会中断连接的操作。
- 把某一云的证书有效期套到另一云。阿里云云端证书 365 天。腾讯云 CA 压缩包写 20 年，但每次开或关 SSL 都会生成新证书。AWS 服务器证书在支持不重启轮换的版本上是 1 年，否则 3 年，并且不要把中间 CA 放进信任库。Azure 不公告中间 CA 轮换，钉死中间证书或单张服务器证书会突然连不上。Cloud SQL 每实例 CA 是 10 年，共享 CA 或客户管理 CA 是 1 年，客户管理的 CA 可能更短。
- 打开了 SSL 就以为已经强制加密。阿里云要另开强制加密，并且 8.0、5.7 需要内核小版本大于等于 20241130。腾讯云这次打开的 SSL 页没有写服务器会拒绝非加密连接。AWS 除 MySQL 9.7 外，`require_secure_transport` 默认关闭。Cloud SQL 默认仍接受非加密。只有 Azure MySQL Flexible Server 在这次打开的页面上把强制 TLS 1.2 写成默认。
- 阿里云国际站、腾讯云国际站、AWS 中国区、世纪互联各用各的文档。中国站白名单「约 1 分钟、旧连接不断」没有在这次打开的阿里云国际站白名单页上出现。腾讯云国际站 SSL 页把 Java 证书写成 jsk，中国站写成 jks。

## 参考来源

规则可能变更。下面是本文核对过的官方页面。页上能看到的更新日期已注明；没有看到的写「页上未见更新日期」。资料核对日期：2026-11-30。

阿里云中国站（RDS MySQL）：

- [申请或释放外网地址](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/apply-for-or-release-a-public-endpoint-for-an-apsaradb-rds-for-mysql-instance)（页上未见具体更新日期）
- [设置 IP 白名单](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/configure-an-ip-address-whitelist-for-an-apsaradb-rds-for-mysql-instance)（页上未见具体更新日期）
- [白名单常见案例和问题](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/whitelist-common-cases-and-issues)（页上未见具体更新日期）
- [设置安全组](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/set-security-group)（页上未见具体更新日期）
- [使用云端证书快速开启 SSL 链路加密](https://help.aliyun.com/zh/rds/apsaradb-rds-for-mysql/configure-a-cloud-certificate-to-enable-ssl-encryption)（页上未见具体更新日期）

没有打开：自定义证书页、数据库代理 SSL、外网无法连接的排查专页、RDS PostgreSQL / SQL Server / MariaDB 的外网地址页、国际站「设置安全组」和白名单常见案例。使用限制页上的「50 个分组」没有写入正文，因为那一页没有打开；1000 这条来自白名单页正文。

阿里云国际站：

- [Request or release a public endpoint](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-mysql/apply-for-or-release-a-public-endpoint-for-an-apsaradb-rds-for-mysql-instance)（Last Updated: Aug 26, 2026）
- [Configure an IP address whitelist](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-mysql/configure-an-ip-address-whitelist-for-an-apsaradb-rds-for-mysql-instance)（Last Updated: Oct 19, 2026）
- [Configure the SSL encryption feature](https://www.alibabacloud.com/help/en/rds/apsaradb-rds-for-mysql/configure-a-cloud-certificate-to-enable-ssl-encryption)（Last Updated: Oct 13, 2026）

腾讯云中国站：

- [开启外网连接地址](https://cloud.tencent.com/document/product/236/102016)（最近更新时间：2026-03-23 17:00:52）
- [外网连接](https://cloud.tencent.com/document/product/236/102006)（页上未见更新日期）
- [管理云数据库安全组](https://cloud.tencent.com/document/product/236/9537)（页上未见更新日期）
- [设置 SSL 加密](https://cloud.tencent.com/document/product/236/76511)（最近更新时间：2026-10-10 15:25:31）
- [数据通信安全](https://cloud.tencent.com/document/product/236/42036)（最近更新时间：2024-10-17 22:03:12）

没有打开：通过 CLB 自行开启外网服务的步骤页、修改账号授权主机地址的步骤页。开启页和连接页对「雅加达、利雅得是否列出」不一致，正文已标出。

腾讯云国际站：

- [Enabling Public Network Address](https://www.tencentcloud.com/document/product/236/58097)（Last updated: 2026-03-23 17:33:18）
- [Setting SSL Encryption](https://www.tencentcloud.com/document/product/236/48452)（Last updated: 2026-10-12 10:04:53）

没有打开国际站的安全组逐步页和通过外网地址连接的专页。

AWS（docs.aws.amazon.com，没有打开 docs.amazonaws.cn）：

- [Working with a DB instance in a VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)（页上未见更新日期）
- [Settings for DB instances（修改）](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ModifyInstance.Settings.html)（页上未见更新日期）
- [CreateDBInstance](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CreateDBInstance.html)（页上未见更新日期）
- [ModifyDBInstance](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_ModifyDBInstance.html)（页上未见更新日期）
- [Controlling access with security groups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.RDSSecurityGroups.html)（页上未见更新日期）
- [Connecting to your MySQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html)（页上未见更新日期）
- [Using SSL/TLS to encrypt a connection](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)（页上未见更新日期）
- [Requiring SSL/TLS for all connections to a MySQL DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/mysql-ssl-connections.require-ssl.html)（页上未见更新日期）
- [Remediating exposures for Amazon RDS](https://docs.aws.amazon.com/securityhub/latest/userguide/exposure-rds.html)（页上未见更新日期）

没有打开：Aurora 连接步骤、MySQL 客户端 `--ssl-mode` 逐步页（打开后没有载入正文）、RDS Proxy 的 TLS 专页、安全组配额页、Site-to-Site VPN 和 Direct Connect 的配置页、RDS 定价页。

Microsoft Azure（learn.microsoft.com，没有打开世纪互联文档）：

- [网络概述](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking)（ms.date：2026-01-05）
- [公网接入概述](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-public)（ms.date：2026-01-05）
- [在门户中管理防火墙规则](https://learn.microsoft.com/en-us/azure/mysql/security/security-how-to-manage-firewall-portal)（ms.date：2026-07-17）
- [Private Link](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-networking-private-link)（ms.date：2025-07-21）
- [TLS 概述](https://learn.microsoft.com/en-us/azure/mysql/security/security-tls)（ms.date：2026-07-17）
- [用 TLS 连接](https://learn.microsoft.com/en-us/azure/mysql/security/security-tls-how-to-connect)（ms.date：2026-07-17）

没有打开：Deny Public Network Access 的门户逐步页、合并两张根证书的客户端存储页、PostgreSQL Flexible Server 的网络和 TLS 页。网络概述里的自定义端口范围按页面原文无法当成可用区间，正文已说明。

Google Cloud（docs.cloud.google.com，Cloud SQL for MySQL）：

- [配置公网 IP](https://docs.cloud.google.com/sql/docs/mysql/configure-ip)（Last updated 2026-11-27 UTC）
- [授权网络](https://docs.cloud.google.com/sql/docs/mysql/authorize-networks)（Last updated 2026-11-24 UTC）
- [私有 IP](https://docs.cloud.google.com/sql/docs/mysql/private-ip)（Last updated 2026-11-24 UTC）
- [为实例配置 SSL](https://docs.cloud.google.com/sql/docs/mysql/configure-ssl-instance)（Last updated 2026-11-24 UTC）

没有打开：Private Service Connect 和 private services access 的配置专页、创建客户端证书的逐步页、Cloud SQL Auth Proxy 安装页、Cloud SQL 定价页。公网 IP 在实例关闭时的 small charge 没有写成金额。

如需为阿里云、腾讯云、AWS、谷歌云开户或使用 USDT 充值，可访问自助站 <https://www.cloudcup.online>。海宝云官网：<https://www.haibaocloud.com>。Telegram：@cloudcup。充值币种、网络和最低金额以各站点当前说明为准。
