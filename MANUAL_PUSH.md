# 🦞 手动推送指南（3 个简单步骤）

## 情况说明

GitHub 需要身份验证才能推送代码。最简单的方式是**手动复制粘贴命令**。

---

## 步骤 1：打开终端

在 WSL2 (Ubuntu) 中打开终端，执行：

```bash
cd ~/cyber-fortune-teller-skill
```

---

## 步骤 2：复制粘贴以下命令

**完整命令（一次性复制所有）：**

```bash
cd ~/cyber-fortune-teller-skill
git remote add origin https://github.com/Homermen/cyber-fortune-teller-skill.git
git branch -M main
git push -u origin main
```

---

## 步骤 3：输入 GitHub 凭证

执行推送命令后，系统会提示输入 GitHub 用户名和密码：

```
Username for 'https://github.com': 
```

**输入：**
- **Username:** `Homermen`（你的 GitHub 用户名）
- **Password:** 你的 **GitHub Personal Access Token**（不是登录密码！）

---

## 🔑 如何获取 Personal Access Token

如果你没有 Token，按以下步骤创建：

### 1. 访问 Token 创建页面
```
https://github.com/settings/tokens
```

### 2. 点击 "Generate new token (classic)"

### 3. 填写信息
- **Note:** `cyber-fortune-teller-skill push`
- **Expiration:** `No expiration`（或选择 90 天）
- **Select scopes:** 勾选 `repo`（全选）

### 4. 点击 "Generate token"

### 5. **复制 Token**（只显示一次！）

Token 格式类似：`ghp_xxxxxxxxxxxxxxxxxxxx`

---

## 重新执行推送

拿到 Token 后，再次执行：

```bash
cd ~/cyber-fortune-teller-skill
git push -u origin main
```

输入：
- Username: `Homermen`
- Password: 粘贴你的 Token（不会显示字符，正常）

---

## ✅ 推送成功后

你会看到类似输出：
```
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Writing objects: 100% (6/6), 15.45 KiB | 1.72 MiB/s, done.
...
```

然后访问仓库查看：
```
https://github.com/Homermen/cyber-fortune-teller-skill
```

---

## 🦞 遇到问题？

如果还是不行，可以：

### 方法 A：使用 GitHub Desktop
1. 下载 https://desktop.github.com/
2. 登录 GitHub
3. File → Add Local Repository → 选择 `~/cyber-fortune-teller-skill`
4. 点击 Push

### 方法 B：使用 VS Code
1. 用 VS Code 打开 `~/cyber-fortune-teller-skill` 文件夹
2. 点击左侧 Git 图标
3. 点击 "Publish to GitHub"

---

**加油老大！就差最后一步了！** 🦞
