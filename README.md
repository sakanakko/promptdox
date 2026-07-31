# PromptDox™

[![Specification: v1.1](https://img.shields.io/badge/spec-v1.1-blue.svg)](docs/spec-en.md)
[![License: MIT](https://img.shields.io/github/license/sakanakko/promptdox)](LICENSE)

A Doxygen-inspired structured prompt format for GPT agents.  
Write what you want the AI to do—clearly, repeatably, and automatically.

📘 [English specification v1.1](docs/spec-en.md) · [日本語仕様書 v1.1](docs/spec-v1.1.md)

---

## ✨ What is PromptDox?

**PromptDox™** is a lightweight, GPT-friendly format for describing AI tasks using annotated comments.  
It lets you write instructions like source code documentation—and the AI understands and executes them.

> ✅ Easy to write  
> ✅ Supports multiple tasks  
> ✅ Human-readable, machine-actionable  

---

## 📐 Example PromptDox (Multi-task)

```cpp
/**
 * @promptdox_list
 * @version 1.1
 * @auto_execute true
 */

/**
 * @task background_spring
 * @brief Spring fashion POP background
 * @details
 * - Size: 640x640
 * - Watercolor style with soft lace
 * - PNG, transparent, seamless
 * @output image
 */

/**
 * @task logo_frame
 * @brief Border image for a photo frame
 * @details
 * - Size: 800x1600
 * - Border only, center left blank
 * - Spring-themed decorations
 * @output image
 */
```

---

## 🚀 How to Use

1. Write tasks in PromptDox format.
2. Paste them into your GPT session.
3. Let GPT process and complete each task.

---

## 🧠 Why PromptDox?

- No special syntax to learn
- Perfect for designers, developers, and AI beginners
- Works well with modern GPT-style AI agents

---

## 🧪 Minimal Usage Example

Copy this block into your GPT session:

```cpp
/**
 * @promptdox_list
 * @version 1.1
 * @auto_execute true
 */

/**
 * @task product_tagline
 * @brief Create three short taglines for a denim product
 * @details
 * - Tone: simple, practical, retail-ready
 * - Audience: everyday shoppers
 * - Avoid: luxury wording or technical jargon
 * @output text
 */
```

Expected result:

```text
The AI should return three short, practical tagline options for the denim product.
```

---

## 📂 Files

| File | Description |
|---|---|
| `docs/spec-v1.1.md` | Full Japanese specification |
| `docs/spec-en.md` | Full English specification |
| `README.md` | English project overview |
| `LICENSE` | MIT License |

---

## 👤 Author

PromptDox™  
Created by [sakanakko]  
Licensed under MIT

---

## 🚩 License

MIT License

See the repository license file for details.
