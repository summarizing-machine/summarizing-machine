# Summarizing-Machine
A machine that summarizes thoughts and ideas.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Can you summarize it, machine?" \
  | uvx summarizing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install summarizing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
summarizing-machine -a multilogue.txt
```
Or:
```bash
summarizing-machine multilogue.txt > response.txt
```
Or:
```bash
summarizing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import summarizing_machine
```
