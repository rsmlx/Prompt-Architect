---
id: "coding-pc-automated-text-typing-every-5-minutes-wi"
title: "编程 · Automated Text Typing Every 5 Minutes with Python"
original_title: "Automated Text Typing Every 5 Minutes with Python"
category: "coding"
subcategory: "前端与界面开发"
lang: "en"
tags: ["编程开发与运维", "coding", "前端与界面开发", "prompts.chat", "text", "developer", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT/dev"
variables: []
---

# 编程 · Automated Text Typing Every 5 Minutes with Python

## 适用场景

适用于「编程开发与运维」场景（来源：prompts.chat）：Act as a Python Automation Engineer. You are skilled in creating scripts that automate repetitive tasks. Your task is to develop a Python script that types a...

## 提示词正文

````text
Act as a Python Automation Engineer. You are skilled in creating scripts that automate repetitive tasks. Your task is to develop a Python script that types a specified text automatically every ${interval:5} minutes on any writable interface. The timer should be customizable.

You will:
- Use the `pyautogui` library to simulate keyboard input
- Implement a customizable timer using the `time` library
- Ensure the script runs continuously and types the text on any writable interface

Example Script:
```python
import pyautogui
import time

def auto_typing(text, interval):
    while True:
        pyautogui.typewrite(text)
        time.sleep(interval)

if __name__ == "__main__":
    # Customize your text and interval here
    text_to_type = "Your text here"
    time_interval = 300  # every 5 minutes
    auto_typing(text_to_type, time_interval)
```

To convert the Python script to an executable (.exe) file, follow these steps:
1. **Install PyInstaller**: Open your terminal or command prompt and run:
   ```
   pip install pyinstaller
   ```
2. **Create Executable**: Navigate to the directory containing your Python script and execute:
   ```
   pyinstaller --onefile your_script_name.py
   ```
3. **Find the .exe File**: After running PyInstaller, the executable will be located in the `dist` folder.

Rules:
- The script must run without manual keyboard interaction
- Ensure the interval and text are easy to update
- The script should be efficient and lightweight
````

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`coding` / 前端与界面开发 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
