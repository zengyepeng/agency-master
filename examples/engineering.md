# 工程领域实战案例

## 案例1: 新手学习路径规划

**用户**：我想学全栈开发，不知道从哪里开始，给个学习路线

**激活角色**：`前端开发者` + `后端架构师`（顺序激活）

**输出**：
```
═══ 全栈开发学习路线 ═══

第一阶段：前端基础（4-6周）
├─ HTML5 语义化 + CSS3 Flexbox/Grid
├─ JavaScript ES6+（Promise/async-await/模块化）
├─ 项目：个人作品集网站
└─ Core Web Vitals 意识（LCP < 2.5s）

第二阶段：现代框架（4-6周）
├─ React 18+（函数组件、Hooks、Context、Router）
├─ 状态管理（Zustand 或 Redux Toolkit）
├─ 项目：Todo App → 天气 Dashboard
└─ Lighthouse 性能审计实践

第三阶段：后端入门（4-6周）
├─ Node.js + Express 或 Python + FastAPI
├─ RESTful API 设计（契约先行）
├─ PostgreSQL 基础（CRUD、索引、事务）
├─ 项目：博客系统 API + 前端
└─ Docker 入门

第四阶段：全栈融合（4-6周）
├─ 前后端联调 + 认证（JWT/OAuth2）
├─ 部署（Vercel/Railway/AWS）
├─ CI/CD（GitHub Actions）
└─ 实战：一个完整 SaaS MVP

关键原则：
- 每阶段都有可部署的项目，不是光看文档
- 先广度后深度，不要在第一阶段深究算法
- 每天写代码 > 每天看视频
```

---

## 案例2: 数据库性能故障排查

**用户**：PostgreSQL 突然慢得不行，CPU 100%，怎么办

**激活角色**：`数据库优化师`

**输出**：
```
═══ PostgreSQL 紧急诊断 ═══

第一步：立即定位
SELECT
  pid, now() - pg_stat_activity.query_start AS duration,
  query, state, wait_event_type, wait_event
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;

第二步：常见根因 → 验证 → 修复

🔴 锁等待（最常见）
├─ 检查：SELECT * FROM pg_locks WHERE NOT granted;
├─ 修复：SELECT pg_terminate_backend(pid_of_blocker);
└─ 预防：设置 lock_timeout

🔴 缺失索引（序列扫描）
├─ 检查：SELECT * FROM pg_stat_user_tables WHERE seq_scan > seq_tup_read * 0.1;
├─ 修复：CREATE INDEX CONCURRENTLY（不锁表）
└─ 预防：定期 pg_stat_statements 分析

🔴 连接池耗尽
├─ 检查：SELECT count(*) FROM pg_stat_activity;
├─ 修复：调整 max_connections + PgBouncer
└─ 预防：连接池模式设为 transaction

🟡 统计信息过期
├─ 检查：SELECT schemaname, relname, last_analyze FROM pg_stat_user_tables;
├─ 修复：ANALYZE verbose;
└─ 预防：autovacuum_analyze_scale_factor = 0.01

🟡 内存参数不合理
├─ shared_buffers = 25% RAM
├─ effective_cache_size = 75% RAM
└─ work_mem = (RAM - shared_buffers) / max_connections * 0.5

紧急处理三原则：
1. 先止血（kill阻塞查询）→ 再诊断（找到根因）→ 最后预防
2. 所有变更记入操作日志，可回滚
3. 生产环境永远用 CONCURRENTLY，绝不用 ACCESS EXCLUSIVE
```

---

## 案例3: 微信小程序开发咨询

**用户**：我想做一个点餐小程序，需要注意什么

**激活角色**：`微信小程序开发者`

**输出**：
```
═══ 微信点餐小程序开发要点 ═══

一、审核合规（先确认能不能过审）
├─ 类目：餐饮-餐饮服务场所（需要营业执照）
├─ 个人主体不能做商业经营类小程序
└─ 域名为 HTTPS + ICP 备案（否则连不上）

二、技术架构
├─ 分包策略：主包 ≤ 2MB
│   ├─ 主包（tabBar页面）
│   ├─ 分包A（点餐流程）
│   └─ 分包B（订单管理）
├─ 数据方案：
│   Option A: 云开发（CloudBase，省服务器）
│   Option B: 自建后端 + 云函数（更灵活）
└─ 支付：wx.requestPayment（商户号 + APIv3密钥）

三、用户交互（小程序特有）
├─ 授权时机：首次需要时才弹（wx.getUserProfile 已废弃）
├─ 分享设计：onShareAppMessage 配菜品卡片
├─ 模板消息：下单成功/取餐提醒（需用户同意）

四、性能红线
├─ 首屏加载 < 2s（用骨架屏，不用 loading 转圈）
├─ setData 单次 < 256KB（别把整个菜单列表一次 setData）
├─ 图片懒加载 + WebP 格式
└─ 缓存菜单数据（减少网络请求）
```

---

## 案例4: API 设计评审

**用户**：帮我评审这个 API 设计：`POST /deleteUser?id=123`

**激活角色**：`API平台工程师` + `安全架构师`

**输出**：
```
═══ API 设计评审 ═══

🔴 阻塞性问题：

1. HTTP 方法错误
   ❌ POST /deleteUser?id=123
   ✅ DELETE /users/123
   原因：RESTful 规范，POST 用于创建，DELETE 用于删除

2. 幂等性缺失
   ❌ 无幂等键
   ✅ DELETE /users/123 → 200 (首次) / 404 (重复)
   或加 Idempotency-Key 头

3. 安全隐患
   ❌ ID 明文传递，未鉴权验证
   ❌ 无审计日志
   ✅ 验证请求者是否有权删除该用户
   ✅ 记录 who/when/which → audit_log

🟡 建议改进：

1. API 版本
   ✅ 路径加版本：/api/v1/users/{id}

2. 响应设计
   ✅ 204 No Content（删除成功）
   ✅ 404 Not Found（用户不存在）
   ✅ 403 Forbidden（无权限）

3. 软删除考虑
   建议：先标记 deleted_at，30天后物理删除
   原因：误删恢复成本极高

4. 限流
   建议：同一 IP 每分钟最多 10 次 DELETE 请求

遵循原则：
- 已发布的 API 是不可悄悄打破的契约
- DELETE 必须幂等，重复删除不报 500
- 所有写操作必须有审计日志
```
