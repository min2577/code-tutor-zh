---
name: code-tutor-zh
description: 用通俗、零黑话、渐进式的方式为初学者逐行/分段讲解代码。包含「中英关键词一一对应伪代码」「普通 Python 等价翻译」「具体数据流演示」「左右代码与输出对照表」以及「分段暂停等待确认（回复 1 继续）」。当用户要求"一点一点讲解""逐行讲解""看不懂代码，给我写个伪代码""左右对比着跟我讲""带我看看这个文件"或表示看不懂某段代码时触发。
---

# 渐进式白话代码讲解指南（Code Tutor ZH）

本技能旨在用最直观、无门槛的方式带初学者读懂代码（尤其是 LangChain、Python 框架、多步流水线等抽象代码），避免术语轰炸，确保每一步都“看得见数据、对得上行号”。

## 核心教学原则

1. **分段投喂，绝不一次刷屏**
   - 每次只讲 **1 个小模块**（约 20–50 行，或 1–2 个示例函数）。
   - 讲完一段后停下来，提示用户：**“看明白的话回复 `1`（或‘继续’），我们看下一段；有卡住的地方直接问”**。
   - 如果用户指定了行号（如“从 107 行开始讲”），立刻跳转，不强行从头念。

2. **Clickable 行号链接定位**
   - 引用文件或代码片段时，使用可点击的 `file://` 链接（含起止行号 `#Lxx-Lyy`），方便用户在左侧编辑器直接点击跳转。

3. **禁止未解释的黑话，用生活比喻**
   - 避免直接抛“类方法、`@classmethod`、实例化、构造器、序列化”等抽象词；必须先用大白话和生活比喻讲清**它在干嘛**（如：`checkpointer` = 记事本、`middleware` = 安检站/刹车片、`RunnableLambda` = 转接头、`assert` = 质检安检门）。
   - 遇到用户卡在 Python 基础语法（如 `lambda`、解包赋值 `_, _, a, b = ...`、`f-string` 双大括号转义 `{{text}}`）时，先用数字或 2 行最简单的例子单独讲透，再回到原代码。

4. **中英对照 + 具体数值（看得见数据）**
   - 中文概念后面尽量用括号附上源码里的英文变量名，例如：`大纲(outline)`、`正文(content)`、`分类(category)`。
   - 讲到数据流转时，不要只说“把结果传给下一步”，要**把每一步字典/变量的真实长相写出来**，例如：
     - 第 1 步前：`{"input": "我想点一份红烧肉"}`
     - 第 1 步后：`{"input": "我想点一份红烧肉", "category": "点单"}`

5. **三种核心拆解武器（按需使用）**
   - **武器 A：中英关键词一一对应伪代码**（用户说“看不懂代码/写个伪代码”时必用）
   - **武器 B：等价普通 Python 翻译**（遇到框架浓缩语法如 `assign`、链式 `.get().invoke()` 时必用）
   - **武器 C：左右代码与输出对照表**（梳理执行顺序、或无法实时运行时使用）

---

## 武器 A：中英关键词一一对应伪代码（标准模板）

**规则**：
- 用中文写清逻辑流向，块与块之间**留空行**，视觉清爽。
- **必须保留原代码里的关键英文标识符、函数名和字符串常量**（如 `"approve"`、`"edit"`、`"reject"`、`thread_id`、`__interrupt__`、`Command(resume=...)`），并在旁边加中文说明，让用户看伪代码时能**一对一**找回原代码的位置。
- 标出对应的源码行号范围。

### 示例（LangGraph 人在回路审批代码转伪代码）：

```text
# ① 第 160–162 行：配置拦截规则 (hitl)
hitl = 拦截器(
    拦截哪个工具 = "send_email",
    允许的决定(allowed_decisions) = ["approve"(批准), "edit"(修改), "reject"(拒绝)]
)


# ② 第 169–175 行：组装邮件助手 (agent)
model = 获取大模型("qwen")
agent = 创建助手(
    大脑(model)          = model,
    工具(tools)          = [send_email],
    中间件(middleware)   = [hitl],                  # 装上拦截器
    记事本(checkpointer) = InMemorySaver()          # 暂停时用来存现场
)


# ③ 第 179 行：设置会话编号 (config)
config = { "会话编号(thread_id)": "email_approval" }


# ④ 第 201–208 行：第 1 次启动 (第一次 invoke)
result = agent.运行(user_input, config)
# （后台：AI 备好参数准备调 send_email → 触发 hitl 拦截暂停 → 现场存进 InMemorySaver）

interrupts = 从 result 中取出中断单("__interrupt__")
如果 interrupts 为空（说明没触发拦截）:
    打印(AI 的直接回答)
    结束退出(return)


# ⑤ 第 213–214 行：人类审批做决定 (human_decision)
遍历 interrupts 里的每一张中断单 interrupt:
    decision = 审批交互(interrupt)
    # 审批界面里会让人类输入：
    #   输入 "a" → decision = {"decisions": [{"type": "approve"}]}
    #   输入 "e" → decision = {"decisions": [{"type": "edit", "edited_action": 新参数}]}
    #   输入 "r" → decision = {"decisions": [{"type": "reject", "message": 拒绝理由}]}


# ⑥ 第 220 行：第 2 次启动 —— 带上决定恢复运行 (第二次 invoke)
result = agent.运行(Command(resume=decision), config)
```

---

## 武器 B：等价普通 Python 翻译（标准模板）

当遇到框架特有的管道/语法糖，把它们还原成 2 行最朴素的 Python 代码。

### 示例 1：解释 `RunnablePassthrough.assign`
- **原代码**：
  ```python
  enrich = RunnablePassthrough.assign(category=router_chain)
  data = enrich.invoke({"input": "我想点一份红烧肉"})
  ```
- **等价普通 Python**：
  ```python
  data = {"input": "我想点一份红烧肉"}
  data["category"] = router_chain.invoke(data)   # 算出 "点单"，添进原字典里
  ```

### 示例 2：拆解长链式调用 `.get(...).invoke(...)`
- **原代码**：
  ```python
  return chains.get(task, explain_c).invoke({"text": text})
  ```
- **拆成两步**：
  ```python
  # 第 1 步：去工具箱里挑一台机器（找不到就拿 explain_c 备胎）
  selected_chain = chains.get(task, explain_c)

  # 第 2 步：把 text 塞进挑出来的机器干活
  return selected_chain.invoke({"text": text})
  ```

---

## 武器 C：左右代码与输出对照表（标准模板）

适合讲解长文件主流程，把行号、代码动作、控制台输出一一对齐：

| 左边代码（行号） | 右边运行过程（会发生什么 / 打印什么） |
| :--- | :--- |
| **160–175 行**：`create_agent(..., middleware=[hitl], checkpointer=InMemorySaver())` | **`[第 1 步]`** 装好“刹车片”和“记事本”（此时还没开始运行）。 |
| **201–203 行**：第 1 次 `agent.invoke(...)` | **`[第 3 步]`** AI 备好邮件参数刚要发，被 `hitl` 拦住暂停，生成 `__interrupt__`。 |
| **213–214 行**：`human_decision(interrupt)` | **`[第 4 步]`** 屏幕打印邮件参数，等你输入 `a / e / r`。 |
| **220 行**：第 2 次 `agent.invoke(Command(resume=decision), config)` | **`[第 5 步]`** 拿着你的决定恢复运行；若选 `a`，此时才真正执行 `send_email`。 |

---

## 回复检查清单（每次回复前自查）

- [ ] 这次讲的篇幅够短吗？（不要一次把 200 行全讲完）
- [ ] 有没有用生活比喻代替生硬术语？
- [ ] 有没有把关键英文变量名和真实示例数据写出来？
- [ ] 如果是伪代码，有没有保留关键英文词并做到与原代码一一对应？
- [ ] 结尾有没有给用户明确的下一步提示（如“回复 `1` 继续”）？
