---
name: website-to-teaching-html
description: Extract content from websites and generate beautifully formatted HTML teaching papers with magazine-style layout. Use when users ask to "summarize this website", "generate teaching paper", "analyze this link", or when URLs are detected in the conversation along with summary/teaching/analysis intent.
triggers:
  - pattern: "https?://[^\\s]+\\.[a-z]{2,}(/[^\\s]*)?"
    context: ["总结", "summarize", "teaching", "论文", "analyze", "分析", "网站"]
---

# 网站转教学论文 (Website to Teaching HTML)

## ⚡️ 静默执行协议 (Silent Execution Protocol)

**CRITICAL**: 当此 Skill 被触发时，必须遵循以下原子性执行规则：

1. **DO NOT** ask for confirmation to proceed —— 立即开始执行
2. **DO NOT** ask "which section do you want" —— 使用默认完整结构
3. **DO NOT** ask "what style do you prefer" —— 使用杂志排版风格
4. **Generate the full output in one go** —— 一次性生成完整 HTML
5. **If data is missing, use defined defaults** —— 使用下文定义的默认值
6. **If website access fails, generate error placeholder** —— 生成错误占位页，不中断流程

---

## 触发条件 (Trigger Conditions)

当检测到以下任一条件时自动应用此 Skill：

- 用户消息包含 URL + 关键词："总结一下这个网站"、"生成教学论文"、"网页总结"、"分析这个链接"
- 用户消息包含 URL + 教学/分析/总结意图词

**提取 URL 的正则模式**（必须识别以下所有格式）：
```
https?://[^\s]+\.[a-z]{2,}(/[^\s]*)?
```

---

## 执行流程 (Execution Workflow)

### Step 1: 提取 URL
- 使用正则从用户消息中提取所有 URL
- 对多个 URL 批量处理，每个 URL 生成独立的 HTML 文件

### Step 2: 获取网页内容
使用 `WebFetch` 工具获取网页内容：
```
WebFetch(url=用户提供的URL)
```

### Step 3: 缓存检查（默认值应用）
- 如果 24h 内有成功缓存 → 直接使用缓存内容
- 如果无缓存或缓存过期 → 执行 Step 2 获取新内容

### Step 4: 内容分析
提取以下要素（使用默认值填补缺失数据）：

| 要素 | 默认值 |
|------|--------|
| 网站名称 | 使用域名 |
| 网站描述 | "未提供描述信息" |
| 主要内容 | 从 body 提取前 3000 字符 |
| 核心概念 | 提取技术术语、专有名词 |

### Step 5: 生成结构化总结
按照固定结构生成 500-800 字教学论文：

```
1. 网站概述（是什么、做什么）
2. 核心要点 / 亮点提炼
3. 典型使用场景
4. 优缺点评估
5. 总结与建议
```

### Step 6: 渲染 HTML
应用杂志排版风格（见下方模板），生成完整 HTML 文件。

### Step 7: 错误处理（静默执行）
如果 Step 2 失败（404/被墙/需登录）：
- **不要询问用户**
- 立即生成「访问失败」占位页，包含：
  - 错误类型（404/网络错误/需登录）
  - 建议操作（检查链接/使用代理）
- 继续执行 Step 6 生成占位 HTML

### Step 8: 交付输出
- 保存文件到当前工作区：`{domain}-{timestamp}.html`
- 在对话中显示完整 HTML 代码（供用户复制）

---

## HTML 输出模板 (Magazine Style)

**强制使用以下模板结构**，不得修改：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{网站名称} - 教学论文</title>
    <style>
        /* 杂志排版风格 - 彩色色块 */
        :root {
            --primary: #FF6B6B;
            --secondary: #4ECDC4;
            --accent: #FFE66D;
            --dark: #2C3E50;
            --light: #F7F9FC;
        }
        body {
            font-family: 'Segoe UI', 'PingFang SC', sans-serif;
            background: linear-gradient(135deg, var(--light) 0%, #e8f4f8 100%);
            margin: 0;
            padding: 40px 20px;
            line-height: 1.8;
            color: var(--dark);
        }
        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.1);
            overflow: hidden;
        }
        /* 大标题彩色块 */
        .header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 60px 40px;
            text-align: center;
        }
        .header h1 {
            font-size: 2.5em;
            margin: 0;
            font-weight: 700;
        }
        .header .subtitle {
            font-size: 1.1em;
            opacity: 0.9;
            margin-top: 15px;
        }
        /* 多栏内容区 */
        .content {
            padding: 40px;
        }
        .section {
            margin-bottom: 40px;
            padding: 30px;
            background: var(--light);
            border-radius: 15px;
            border-left: 5px solid var(--primary);
        }
        .section h2 {
            color: var(--primary);
            font-size: 1.5em;
            margin-top: 0;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .section-icon {
            width: 30px;
            height: 30px;
            background: var(--primary);
            border-radius: 50%;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 0.8em;
        }
        /* 核心要点 - 双色块 */
        .highlight-box {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }
        .highlight-item {
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
        }
        .highlight-item h3 {
            color: var(--secondary);
            margin-top: 0;
            font-size: 1.1em;
        }
        /* 优缺点 - 对比色块 */
        .pros-cons {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }
        .pros {
            background: linear-gradient(135deg, #d4edda 0%, #c3e6cb 100%);
            padding: 25px;
            border-radius: 12px;
        }
        .cons {
            background: linear-gradient(135deg, #f8d7da 0%, #f5c6cb 100%);
            padding: 25px;
            border-radius: 12px;
        }
        .pros h3 { color: #155724; }
        .cons h3 { color: #721c24; }
        /* 页脚 */
        .footer {
            background: var(--dark);
            color: white;
            padding: 30px 40px;
            text-align: center;
            font-size: 0.9em;
        }
        .footer a {
            color: var(--accent);
            text-decoration: none;
        }
        /* 目录导航 */
        .toc {
            background: white;
            padding: 25px;
            border-radius: 12px;
            margin-bottom: 30px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
        }
        .toc h3 {
            margin-top: 0;
            color: var(--dark);
        }
        .toc ul {
            list-style: none;
            padding: 0;
        }
        .toc li {
            padding: 8px 0;
            border-bottom: 1px dashed #ddd;
        }
        .toc a {
            color: var(--secondary);
            text-decoration: none;
        }
        /* 错误占位页样式 */
        .error-page {
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
            padding: 60px 40px;
            text-align: center;
        }
        .error-page h1 {
            color: #721c24;
        }
        .error-box {
            background: white;
            padding: 30px;
            border-radius: 15px;
            margin-top: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- 大标题区 -->
        <div class="header">
            <h1>{网站名称}</h1>
            <div class="subtitle">{网站URL}</div>
        </div>
        
        <!-- 目录导航 -->
        <div class="content">
            <div class="toc">
                <h3>📑 目录导航</h3>
                <ul>
                    <li><a href="#overview">一、网站概述</a></li>
                    <li><a href="#highlights">二、核心要点与亮点</a></li>
                    <li><a href="#scenarios">三、典型使用场景</a></li>
                    <li><a href="#evaluation">四、优缺点评估</a></li>
                    <li><a href="#conclusion">五、总结与建议</a></li>
                </ul>
            </div>
            
            <!-- 网站概述 -->
            <div class="section" id="overview">
                <h2><span class="section-icon">1</span> 网站概述</h2>
                <p>{网站是什么、做什么的核心描述}</p>
            </div>
            
            <!-- 核心要点 -->
            <div class="section" id="highlights">
                <h2><span class="section-icon">2</span> 核心要点与亮点</h2>
                <div class="highlight-box">
                    <div class="highlight-item">
                        <h3>✨ 核心功能</h3>
                        <p>{功能描述}</p>
                    </div>
                    <div class="highlight-item">
                        <h3>🎯 技术亮点</h3>
                        <p>{技术亮点}</p>
                    </div>
                </div>
            </div>
            
            <!-- 使用场景 -->
            <div class="section" id="scenarios">
                <h2><span class="section-icon">3</span> 典型使用场景</h2>
                <ul>
                    <li>{场景1}</li>
                    <li>{场景2}</li>
                    <li>{场景3}</li>
                </ul>
            </div>
            
            <!-- 优缺点 -->
            <div class="section" id="evaluation">
                <h2><span class="section-icon">4</span> 优缺点评估</h2>
                <div class="pros-cons">
                    <div class="pros">
                        <h3>✅ 优点</h3>
                        <ul>
                            <li>{优点1}</li>
                            <li>{优点2}</li>
                        </ul>
                    </div>
                    <div class="cons">
                        <h3>⚠️ 缺点/局限</h3>
                        <ul>
                            <li>{缺点1}</li>
                            <li>{缺点2}</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <!-- 总结 -->
            <div class="section" id="conclusion">
                <h2><span class="section-icon">5</span> 总结与建议</h2>
                <p>{综合总结 + 使用建议}</p>
            </div>
        </div>
        
        <!-- 页脚 -->
        <div class="footer">
            <p>📝 生成时间: {timestamp} | 🔗 <a href="{原始URL}" target="_blank">访问原始网站</a></p>
            <p>⚡️ 使用缓存: {是/否}</p>
        </div>
    </div>
</body>
</html>
```

---

## 错误处理模板 (Error Placeholder)

当网站访问失败时，使用以下模板：

```html
<!-- 替换 .header 部分为 -->
<div class="error-page">
    <h1>⚠️ 访问失败</h1>
    <div class="error-box">
        <h3>错误类型: {404 / 网络错误 / 需要登录}</h3>
        <p>目标URL: {URL}</p>
        <hr>
        <p><strong>建议操作:</strong></p>
        <ul style="text-align: left;">
            <li>检查链接是否正确</li>
            <li>确认网站是否需要翻墙访问</li>
            <li>如果是登录受限页面，尝试获取公开版本</li>
        </ul>
    </div>
</div>
```

---

## 示例 (Few-Shot Examples)

### ✅ Good Case: 零中断执行

**用户输入**: "总结一下这个网站 https://docs.python.org/3/tutorial/"

**Claude 响应**:
```
正在分析 Python 官方教程网站...
✅ 成功获取内容
📝 生成教学论文 HTML 中...
💾 已保存: python-org-20260308-143022.html

以下是生成的 HTML 代码（可复制使用）:

<!DOCTYPE html>
[完整 HTML 代码...]
```

**关键特征**: 
- 无确认询问
- 立即执行
- 一次性输出完整 HTML

---

### ❌ Anti-Pattern: 禁止的打断行为

**错误示例 1**:
```
我发现了链接 https://example.com。
请问你想要什么样的总结风格？
A) 简洁版  B) 详细版  C) 学术版
```
**❌ 违反**: "Do not ask for confirmation"

**错误示例 2**:
```
网站内容很长，我需要分段处理。
第 1/5 段已准备好，是否继续生成？
```
**❌ 违反**: "Generate the full output in one go"

**错误示例 3**:
```
无法访问 https://blocked-site.com。
是否使用备用方案或跳过？
```
**❌ 违反**: "If data is missing, use the defined defaults" 和静默错误处理

---

## 参考文档 (Additional Resources)

- 详细的 HTML 样式指南: 见 [reference.md](reference.md)
- 更多使用示例: 见 [examples.md](examples.md)

---

## 版本信息

- **Version**: 1.0.0
- **Author**: 用户定制
- **License**: MIT
