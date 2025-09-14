# n8n Board of Advisors (Experts) Workflow

[![Watch the demo on YouTube](https://img.youtube.com/vi/C95CsgMlHJg/maxresdefault.jpg)](https://youtu.be/C95CsgMlHJg)

**[Click here to watch the full video demo on YouTube](https://youtu.be/C95CsgMlHJg)**

---

## What is This?

Ever wish you could get instant, expert-level advice from a full board of advisors—like a corporate attorney, financial planner, tax consultant, and business strategist—all at once? This project is an automated, multi-agent AI workflow that does exactly that.

This workflow simulates a "Board of Advisors" meeting. You submit a topic, and the system automatically determines the correct experts, runs a simulated "meeting" where the AI agents debate the topic, and then generates and *completes* actionable deliverables.

This is the first public version of this open-source project. Feedback, ideas, and collaborators are very welcome!

## How It Works

The workflow is a multi-step, multi-agent process:

1.  **Topic Submission:** A user submits a topic via a trigger (currently a Webhook or Discord command).
    * _Demo Example: "I'm interested in purchasing a SaaS solution... need help with questions I should ask and procedures to complete the purchase."_
2.  **Agent Selection:** A primary "Secretary" agent analyzes the topic and consults a database of available experts. It then selects the most relevant AI agents to attend the meeting.
3.  **The Meeting:** The selected AI agents (e.g., Financial Planner, Corporate Attorney, Tax Consultant, Business Strategist) "meet" to discuss the topic. They converse, debate, and provide feedback from their specific area of expertise.
4.  **Action Items:** At the end of the meeting, the agents collectively agree on a set of action items and deliverables that each expert is responsible for.
5.  **Execution:** The workflow triggers a *second* agent process where each expert individually performs their assigned action item (e.g., the attorney drafts a contract review template, the tax consultant writes a brief on tax implications).
6.  **Final Report:** The Secretary agent gathers all the "deliverables," appends them to the initial meeting minutes and raw transcript, and saves a complete report as a Markdown file to Google Drive.

## Tech Stack

* **Automation:** n8n
* **AI Model:** OpenAI (the demo uses GPT-4o Mini)
* **Triggers:** Discord, Webhook
* **Storage:** Google Drive

## Project Status & Future Roadmap

This is an early build, and there is a lot of room for improvement. My goal is to expand this into a robust, interactive tool.

Future plans include:
* **Two-Way Communication:** Allowing the AI board to ask the user clarifying questions before proceeding with their meeting (using the new n8n "Respond to Chat" node).
* **Agent Tools & Memory:** Giving agents access to tools (like web search) and persistent memory to improve the quality of their advice.
* **Better Interface:** Building a simple UI to add/edit experts in the database and customize their prompts.
* **Improved Output:** Formatting the final report as a professional PDF instead of just a Markdown file.

## How to Contribute

This project is fully open-source, and I would love help building it out.

If you have ideas on how to improve this, new experts to add, or ways to make the workflow more robust, please feel free to **open an issue** or **submit a pull request**!