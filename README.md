uv venv
git init
echo ".venv" > .gitignore
uv pip compile pyproject.toml
uv pip compile pyproject.toml > requirements.txt
echo "python=3.11.11" > runtime.txt
git status
git add .
git commit -m "Ready for production"

