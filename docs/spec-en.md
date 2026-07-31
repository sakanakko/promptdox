# PromptDox-List: AI Task Instruction Format Specification (v1.1)

## 📘 Overview
**PromptDox-List** is a prompt format based on Doxygen syntax that lets users give multiple tasks to GPTs or AI agents at once. It is beginner-friendly and makes it possible to describe multiple instructions structurally within a single code block.

---

## ✅ Purpose

- Group multiple actions for GPT into a single instruction
- Clearly structure each task's goal, details, and output type
- Execute tasks immediately when `@auto_execute` is enabled

---

## 📐 Basic Syntax

```cpp
/**
 * @promptdox_list
 * @version 1.1
 * @auto_execute true
 */

/**
 * @task task_id_or_name
 * @brief One-line task summary
 * @details
 * - Key requirements
 * - Style, format, etc.
 * @output image / text / code
 */
```

---

## 🧠 GPT Interpretation Flow

1. Detect `@promptdox_list` → enter multi-task mode
2. Process each `@task` block in order
3. Use the appropriate AI mode for the `@output` type (for example, image generation)
4. Execute the tasks immediately when `@auto_execute true` is set
5. Task completion may be tracked internally in logs or memory (future enhancement)

---

## 🧩 Available Tags

| Tag             | Description                                     |
|----------------|-------------------------------------------------|
| `@promptdox_list` | Marks the prompt as a multi-task list          |
| `@version`        | Format version                                 |
| `@auto_execute`   | Controls immediate execution with true/false   |
| `@task`           | Identifier or name for each task               |
| `@brief`          | Short summary of the task                      |
| `@details`        | Detailed task description (list or text)       |
| `@output`         | Output type (image, text, code, etc.)          |

---

## 📝 Example Prompt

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

/**
 * @task headline_text
 * @brief Generate a headline text image
 * @details
 * - Headline: Spring Lace Item Feature
 * - Size: 1536x97
 * - Font: gentle and feminine
 * - PNG, transparent
 * @output image
 */
```

---

## 🔮 Future Tag Extensions

| Tag             | Purpose                                          |
|----------------|--------------------------------------------------|
| `@priority`     | Execution priority (for example, high / medium / low) |
| `@depends_on`   | Dependency on another task (for example, task002 depends_on task001) |
| `@group`        | Task category (for example, image / text / cleanup) |
| `@deadline`     | Optional execution deadline (e.g., 2025-04-10)   |

---

## 👤 Credits

```
PromptDox™ - AI Task Instruction Format
Created by: Community Developers  
Version: 1.1 / April 2025
```

---

## 🌍 Use Cases

- AI workflow management through Notion or GitHub integrations
- Project-based task descriptions and reviews
- Tools that let ChatGPT read specifications and process tasks in batches

---

## 🔁 Beginner-Friendly Template

```
Please write the following tasks in PromptDox-List format.  
Set `@auto_execute true` and output as images.

[Task List]
1. Spring-themed seamless background (640x640)
2. Transparent photo frame (800x1600)
3. Headline image: "Spring Lace Item Feature" (1536x97)
```

---

🧭 PromptDox is a new language for writing a blueprint of your conversation with GPT.
Let's build the world's first instruction-comment language together.
