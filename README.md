# Echo Desktop - 微信聊天记录解密和查看工具

基于 Tauri + React 的微信聊天记录解密、查看和导出工具。

![Tech Stack](https://img.shields.io/badge/Frontend-React_+_TypeScript-blue)
![Desktop](https://img.shields.io/badge/Desktop-Tauri_+_Rust-orange)
![Database](https://img.shields.io/badge/Database-SQLite-green)

---

## ✨ 核心功能

### 🔐 微信数据库解密
- 自动查找微信进程
- 内存扫描提取密钥
- 批量解密数据库（支持 MSG0-MSG99+）
- Lock 文件机制（避免重复解密）

### � 数据库管理
- 智能合并分片数据库
- 自动创建查询索引（200-300 倍性能提升）
- 增量更新机制（自动检测变化）
- 支持无限数量的 MSG 数据库

### 💬 聊天记录查看
- 完整联系人列表（个人 + 群聊）
- 聊天模式和表格模式切换
- 智能查询路由（自动选择最优策略）
- 内存缓存（第二次访问 <1ms）

### 📤 数据导出
- 支持 JSONL 格式导出
- 按联系人分组导出
- 自动分片（每 1000 条一个文件）
- 支持时间范围筛选

---

## 🚀 快速开始

### 环境要求

- Windows 10/11
- Node.js 18+
- pnpm 8+
- Rust 1.77+

### 安装依赖

```bash
pnpm install
```

### 开发模式

```bash
pnpm tauri dev
```

### 构建生产版本

```bash
pnpm tauri build
```

---

## � 使用流程

### 1. 查找微信进程
确保微信正在运行，点击"查找微信进程"

### 2. 扫描内存获取密钥
点击"扫描内存"，自动提取数据库密钥

### 3. 批量解密数据库
点击"批量解密"，解密所有微信数据库

### 4. 合并数据库（推荐）
点击"合并数据库"，获取完整联系人列表和更快的查询速度

### 5. 查看聊天记录
选择联系人，查看完整聊天历史

### 6. 导出数据（可选）
配置导出选项，生成 JSONL 数据集

详细使用说明请查看 [用户指南](docs/USER_GUIDE.md)

---

## 📁 项目结构

```
echo/
├── src/                          # React 前端源码
│   ├── components/               # UI 组件
│   │   ├── chat/                 # 聊天相关组件
│   │   ├── common/               # 通用组件
│   │   ├── demo/                 # Demo 步骤组件
│   │   ├── persona/              # 人格配置组件
│   │   └── views/                # 页面视图
│   ├── stores/                   # Zustand 状态管理
│   ├── hooks/                    # 自定义 Hooks
│   └── utils/                    # 工具函数
├── src-tauri/                    # Tauri Rust 后端
│   ├── src/
│   │   ├── commands.rs           # Tauri 命令
│   │   ├── process.rs            # 进程管理
│   │   ├── memory.rs             # 内存扫描
│   │   └── db/                   # 数据库模块
│   │       ├── decryption.rs     # 数据库解密
│   │       ├── merge.rs          # 数据库合并
│   │       ├── query.rs          # 数据库查询
│   │       ├── manager.rs        # 查询策略
│   │       ├── smart_query.rs    # 智能查询
│   │       └── incremental.rs    # 增量更新
│   ├── Cargo.toml                # Rust 依赖
│   └── tauri.conf.json           # Tauri 配置
├── docs/                         # 项目文档
├── public/                       # 静态资源
├── package.json                  # Node 依赖
├── vite.config.ts                # Vite 配置
└── tailwind.config.js            # Tailwind 配置
```

---

## 🛠️ 技术栈

### 前端
- **框架**: React 18 + TypeScript
- **构建**: Vite 5
- **样式**: TailwindCSS 3
- **状态管理**: Zustand 5（支持持久化）
- **UI 组件**: 自定义组件库

### 后端
- **框架**: Tauri 2.0
- **语言**: Rust
- **数据库**: SQLite（微信数据库）
- **加密**: AES-256-CBC + HMAC-SHA1
- **内存操作**: Windows API（ReadProcessMemory）

### 核心技术
- **数据库解密**: 基于 SQLCipher 兼容算法
- **内存扫描**: 模式匹配 + 偏移量定位
- **查询优化**: 索引 + 缓存 + 智能路由
- **增量更新**: 双重检测（时间 + 大小）

---

## 📊 性能指标

| 功能 | 性能 |
|-----|------|
| 数据库解密 | ~2-5 秒/个 |
| 数据库合并 | ~30-60 秒（首次） |
| 查询消息（有索引） | ~15ms |
| 查询消息（有缓存） | <1ms ⚡ |
| 增量更新检测 | ~100ms |
| 内存扫描 | ~5-10 秒 |

---

## 📚 文档

### 用户文档
- [用户指南](docs/USER_GUIDE.md) - 完整使用流程
- [故障排查](docs/TROUBLESHOOTING.md) - 常见问题解决

### 技术文档
- [技术指南](docs/TECHNICAL_GUIDE.md) - 数据库、查询、性能、状态管理
- [增量更新](docs/INCREMENTAL_UPDATE.md) - 自动更新机制
- [编译优化](docs/BUILD_OPTIMIZATION_SUMMARY.md) - 消除编译警告

### 其他文档
- [更新日志](docs/CHANGELOG.md) - 版本历史
- [文档中心](docs/README.md) - 完整文档导航

---

## 🎯 核心特性

### 智能查询路由
系统自动选择最优查询策略：
- 合并数据库优先（最快 + 最完整）
- 最新分片降级（只查最新）
- 时间范围选择（按需查询）
- 全局搜索（查询所有）

### 增量更新
自动检测微信数据库变化：
- 双重检测（修改时间 + 文件大小）
- 三种触发（启动 + 空闲 + 定时）
- 真正增量（只处理变化的数据库）
- 用户无感知（后台静默执行）

### 性能优化
- 数据库索引（200-300 倍提升）
- 内存缓存（第二次访问 <1ms）
- Lock 文件机制（避免重复操作）
- 智能查询路由（自动选择最优策略）

### 状态持久化
- 全局状态管理（Zustand）
- 自动保存到 localStorage
- 切换页面不丢失
- 刷新页面自动恢复

---

## � 安全性

- ✅ 所有数据本地存储，不上传服务器
- ✅ 密钥仅在内存中使用，不保存到磁盘
- ✅ 遵循 Windows 文件权限规则
- ✅ 完全离线运行（除头像加载）

---

## 🐛 故障排查

### 找不到微信进程
- 确保微信正在运行
- 不要最小化到托盘

### 扫描内存失败
- 以管理员身份运行
- 关闭杀毒软件后重试

### 解密失败
- 检查密钥是否正确
- 确保微信版本支持

### 查询很慢
- 点击"合并数据库"
- 系统会自动创建索引

更多问题请查看 [故障排查指南](docs/TROUBLESHOOTING.md)

---

## 📈 开发状态

### ✅ 已完成
- 微信进程查找和内存扫描
- 数据库解密和批量处理
- 数据库合并和索引优化
- 智能查询路由和缓存
- 增量更新机制
- 聊天记录查看和导出
- 状态持久化
- 编译优化（0 警告）
- 文档整理（86% 精简）

### 🚧 进行中
- UI/UX 优化
- 更多导出格式
- 性能监控

### 📋 计划中
- 消息搜索增强
- 数据统计分析
- 多账号支持

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📄 许可证

MIT License

---

## 🙏 致谢

本项目参考了 [PyWxDump](https://github.com/xaoyaoo/PyWxDump) 的微信数据库解密实现。

---

**最后更新**: 2026-01-16  
**版本**: v2.0.0
