# Chatgpt·一心

一个美观的Android聊天应用，支持自定义人设和API配置

## ✨ 功能特点

- 💬 连续对话 - 支持上下文的多轮对话
- 🎭 自定义人设 - 设定AI的性格和回答风格
- 🔧 灵活配置 - 自定义API地址、Key和模型
- 🎨 美观界面 - 深色主题，圆润对话框
- 🔒 隐私保护 - 所有配置本地存储

## 📱 界面预览

- 主界面：气泡式对话，悬浮发送按钮
- 设置界面：人设输入、API配置

## 🚀 使用方法

### 1. 安装运行

- 使用Android Studio打开项目
- 连接Android设备或启动模拟器
- 点击运行按钮

### 2. 配置API

1. 点击右上角菜单进入设置
2. 填入你的API地址（例如：https://api.openai.com/v1/chat/completions）
3. 填入API Key
4. 选择或填入模型名称

### 3. 设定人设（可选）

在设置界面的"人设"输入框中，描述你想要的AI性格：

```
你是一个可爱的助手，喜欢用表情符号，回答时活泼有趣
```

## 📁 项目结构

```
app/
├── src/main/
│   ├── java/com/gptchat/app/
│   │   ├── MainActivity.kt        # 主界面
│   │   ├── SettingsActivity.kt    # 设置界面
│   │   ├── ChatApiService.kt      # API服务
│   │   ├── MessageAdapter.kt      # 消息适配器
│   │   └── Message.kt             # 消息模型
│   └── res/
│       ├── layout/                # 布局文件
│       ├── drawable/              # 图片和样式
│       └── values/                # 字符串和颜色
```

## 🛠️ 技术栈

- **语言**：Java
- **最低SDK**：Android 5.0 (API 21)
- **网络请求**：OkHttp
- **JSON解析**：Gson
- **UI框架**：Material Components

## 📝 注意事项

- 需要有效的API Key才能使用
- 请确保API地址格式正确
- 人设描述会作为system prompt发送

## 🤝 贡献

欢迎提交Issue和Pull Request！

## 📄 许可证

MIT License

---

Made with ❤️
