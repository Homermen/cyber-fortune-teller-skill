# 🦞 赛博神算子 - GitHub 发布指南

## 文件结构

```
cyber-fortune-teller-skill/
├── SKILL.md          # 技能主文件（从~/.hermes/skills/cyber-fortune-teller/复制）
├── README.md         # 项目说明
├── LICENSE           # MIT 许可证
└── .gitignore        # Git 忽略文件
```

## 推送步骤

### 方法 1：使用 gh CLI（推荐）

```bash
cd ~/cyber-fortune-teller-skill

# 1. 初始化 git
git init
git add .
git commit -m "Initial commit: 赛博神算子 v2.1.0"

# 2. 创建 GitHub 仓库并推送
gh repo create cyber-fortune-teller-skill --public --source=. --push
```

### 方法 2：手动推送

```bash
cd ~/cyber-fortune-teller-skill

# 1. 初始化 git
git init
git add .
git commit -m "Initial commit: 赛博神算子 v2.1.0"

# 2. 在 GitHub 上创建空仓库
# 访问 https://github.com/new
# 仓库名：cyber-fortune-teller-skill
# 可见性：Public
# 不要勾选"Add a README"

# 3. 关联远程仓库并推送
git remote add origin https://github.com/你的用户名/cyber-fortune-teller-skill.git
git branch -M main
git push -u origin main
```

## 发布后分享

创建完成后，分享链接：
```
https://github.com/你的用户名/cyber-fortune-teller-skill
```

Hermes 用户可以通过以下方式安装：
```bash
git clone https://github.com/你的用户名/cyber-fortune-teller-skill.git ~/.hermes/skills/cyber-fortune-teller
```

## 收集反馈

鼓励用户通过 GitHub Issues 反馈：
- 验证准确的案例
- 偏差较大的案例
- 优化建议
- 测试案例贡献
