# Getting Started

1. Creating virtual environments

   ```bash
    python -m venv .venv
   ```

2. Activate the virtual environment

   ```bash
   # PowerShell
   ./.venv/Scripts/Activate.ps1

   # Windows cmd
   .venv\Scripts\activate.bat

   # Unix/MacOS
   source .venv/bin/activate
   ```

3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

4. Run the application

   ```bash
   python executors_and_edges.py
   ```

## Additional Resources

- [Microsoft Agents Framework](https://learn.microsoft.com/agent-framework/overview/agent-framework-overview)
- [What are hosted agents](https://learn.microsoft.com/azure/ai-foundry/agents/concepts/hosted-agents?view=foundry&tabs=cli)
