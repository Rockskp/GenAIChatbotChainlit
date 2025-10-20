echo "# GenAIChatbotChainlit" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Rockskp/GenAIChatbotChainlit.git
git push -u origin main


# Chatbot-Implementation-using-Chainlit


## How to run?

1. Create a virtual environment

```bash
conda create -n llmapp python=3.10 -y

```

2. Activate the environment

```bash
conda activate llmapp

```


3. Install the required packages

```bash
pip install -r requirements.txt
```


## chainlit commands

```bash
chainlit init
```


```bash
chainlit run app.py
```
