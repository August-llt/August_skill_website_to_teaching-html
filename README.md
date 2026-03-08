# Website to Teaching HTML - Cursor Skill

A Cursor IDE skill that extracts content from websites and generates beautifully formatted HTML teaching papers with magazine-style layout.

## 🎯 Features

- **Automatic URL Detection**: Extracts URLs from user messages using regex pattern matching
- **Silent Execution**: No confirmation prompts, executes immediately
- **Magazine-Style Layout**: Beautiful colorful block design with gradient backgrounds
- **Structured Content**: Generates 5-section teaching papers (Overview, Highlights, Scenarios, Pros/Cons, Conclusion)
- **Error Handling**: Gracefully handles 404, blocked sites, and login-required pages
- **Batch Processing**: Supports multiple URLs in a single request

## 🚀 Usage

In Cursor, type:
```
/website-to-teaching-html 请总结 https://example.com 这个网站
```

Or simply paste a URL with summary intent:
```
总结一下这个网站 https://arxiv.org/list/cs.AI/recent
```

## 📋 Output Structure

Each generated HTML includes:
1. **Website Overview** - What the site is and what it does
2. **Core Highlights** - Key features and technical highlights
3. **Usage Scenarios** - Typical use cases
4. **Pros & Cons Evaluation** - Advantages and limitations
5. **Summary & Recommendations** - Final thoughts and advice

## 🎨 Design System

- **Primary Color**: #FF6B6B (Coral Red)
- **Secondary Color**: #4ECDC4 (Turquoise)
- **Accent Color**: #FFE66D (Yellow)
- **Typography**: Segoe UI / PingFang SC
- **Layout**: Magazine-style with gradient headers and card sections

## 📦 Installation

1. Copy `SKILL.md` to your Cursor skills directory:
   - macOS: `~/.cursor/skills/website-to-teaching-html/SKILL.md`
   - Windows: `%USERPROFILE%\.cursor\skills\website-to-teaching-html\SKILL.md`

2. Restart Cursor IDE

3. Use the skill with `/website-to-teaching-html` command

## 📝 Example Output

See `arxiv-cs-ai-20260308.html` for a sample generated teaching paper about the arXiv AI papers listing page.

## 🔧 Technical Details

- **Trigger Pattern**: `https?://[^\s]+\.[a-z]{2,}(/[^\s]*)?`
- **Content Limit**: Extracts first 3000 characters from body
- **Cache Duration**: 24 hours
- **Output Format**: Standalone HTML file with embedded CSS

## 📄 License

MIT License
