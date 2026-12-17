# Inventing-Machine
A machine that invents.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Can you invent something here, machine?" \
  | uvx inventing-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install inventing-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
inventing-machine -a multilogue.txt
```
Or:
```bash
inventing-machine multilogue.txt > response.txt
```
Or:
```bash
inventing-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import inventing_machine
```
