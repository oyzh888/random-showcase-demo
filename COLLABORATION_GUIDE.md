# 与Master Bot协作使用Codex指南

## 当前状态

✅ **Tmux Session已创建**
- Socket: `/tmp/openclaw-coding.sock`
- Session名: `web-app-coding`
- 项目: `/tmp/web-app-test`
- Codex: 已启动并等待

---

## 🎮 你的操作方式

### 进入监控

```bash
# 推荐：完全接管
tmux -S /tmp/openclaw-coding.sock attach -t web-app-coding

# 退出（不关闭session）
Ctrl+b d
```

### 在Session中你可以：

1. **直接输入命令**
   - 就像平时用Codex一样
   - 我能看到你输入的内容

2. **滚动查看历史**
   - `Ctrl+b [` 进入滚动模式
   - 上下键翻页
   - `q` 退出滚动模式

3. **随时接管**
   - 看到我发送的命令
   - 不满意就直接接管
   - 继续手动操作

---

## 🤖 我的操作方式

### 我会这样发送命令：

```bash
# 方式1：发送完整任务
tmux send-keys -t web-app-coding -l -- "创建一个待办事项应用，使用HTML+CSS+JS"
sleep 0.1
tmux send-keys -t web-app-coding Enter

# 方式2：读取Codex输出
tmux capture-pane -p -t web-app-coding -S -100

# 方式3：检查是否完成
# 看是否回到prompt (›)
```

---

## 📋 协作流程示例

### 场景1: 我主导

```
[我] 发送任务："创建index.html"
[你] 在tmux中实时看到Codex开始工作
[我] 读取输出，报告进度
[你] 如果不满意，按键接管
```

### 场景2: 你主导

```
[你] attach进入session
[你] 手动输入任务
[我] 检测到输出变化
[我] 等待你完成
[我] 读取结果总结
```

### 场景3: 混合协作

```
[我] 发送初始任务
[Codex] 开始工作
[你] 看到中途有问题
[你] 直接接管修正
[我] 继续监控
[我] Codex完成后报告
```

---

## 💬 和我沟通的方式

告诉我：

- **"发送任务：XXX"** - 我会发送给Codex
- **"我要接管"** - 我等待你操作
- **"检查状态"** - 我读取当前输出
- **"Codex完成了吗"** - 我检查是否回到prompt
- **"显示最新输出"** - 我capture-pane给你看

---

## 🎯 示例任务

我们可以让Codex创建：

1. **简单待办应用**
   - HTML界面
   - 添加/删除任务
   - 本地存储

2. **计算器网页**
   - 响应式设计
   - 基本运算

3. **随机报价生成器**
   - API调用
   - 动态展示

---

## 🔧 Tmux快捷键速查

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+b d` | 退出（session继续） |
| `Ctrl+b [` | 滚动模式 |
| `Ctrl+b ?` | 帮助 |
| `Ctrl+b c` | 新窗口 |
| `Ctrl+b ,` | 重命名窗口 |

---

## 🚀 现在开始！

1. 运行连接命令
2. 告诉我你看到了什么
3. 我发送第一个任务
4. 一起看Codex工作！

准备好了吗？🎉
