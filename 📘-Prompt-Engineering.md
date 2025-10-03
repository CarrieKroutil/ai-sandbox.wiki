**Prompt Engineering** is the practice of **designing, structuring, and refining prompts** to effectively guide a Large Language Model (LLM) toward generating useful, accurate, and context-aware outputs.

Think of it like writing **unit tests for an AI system**: the clearer the input conditions, the more reliable the result.

---

## 📝 Prompt Example

Here’s a carefully designed prompt:

> **Assume the role of a professional software tester and suggest a list of risks for a Contact Us form using the following constraints:**
> - Focus on the quality characteristics of **accessibility, compliance, and usability**  
> - Number each risk  
> - Provide which quality characteristic the risk relates to  
> - Use no more than 30 words to describe each risk  
>
> **Example format:**  
> 1. Semantic structure – Accessibility – The HTML structure of the form should follow WCAG A standards

---

## ✅ Example Outputs

1. Missing labels – Accessibility – Input fields lack descriptive labels, making navigation difficult for screen reader users.
1. CAPTCHA barrier – Accessibility – CAPTCHA without audio alternative blocks visually impaired users.
1. Privacy statement absent – Compliance – No clear notice about how user data will be stored and used.
1. Insecure transmission – Compliance – Form data is not encrypted, risking exposure of sensitive user information.
1. Complex instructions – Usability – Instructions are lengthy and unclear, discouraging users from completing the form.
1. Poor error feedback – Usability – Vague or missing error messages frustrate users when fields are incorrectly filled.

---

To see a bunch more examples, check out https://github.com/f/awesome-chatgpt-prompts

---

## 💡 Pro Tips for Great Prompt Engineering

| **Tip** | **Why It Matters** |
|---------|---------------------|
| 🎯 **Be specific** | Explicit instructions reduce ambiguity and guide the model more effectively. |
| 📋 **Set clear constraints** | Word limits, format rules, or roles (e.g., “act as a tester”) improve consistency. |
| 🧩 **Provide examples** | Few-shot examples help the model mimic the desired style and structure. |
| 🔄 **Iterate & refine** | Test different phrasings; small tweaks can drastically change output quality. |
| 🧠 **Assign roles** | Asking the model to "act as" an expert helps it generate domain-specific insights. |
| ⚖️ **Balance flexibility & control** | Too rigid → stifles creativity. Too loose → produces noise. Find the right balance. |
| 🧪 **Test edge cases** | Like QA, prompt engineering requires probing unusual scenarios to check robustness. |

---

✅ **Takeaway:** Prompt engineering is about **clarity, constraints, and iteration**. With practice, prompts can be crafted to consistently produce high-quality, testable outputs.
