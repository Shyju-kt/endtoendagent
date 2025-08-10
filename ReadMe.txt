C:\myprojects\agenticai\endtoendagent
conda create --name endtoendagent python=3.12
conda activate endtoendagent
pip install -r requirements.txt


git :- 
git init
git config --global user.email "shyju@shyju.koppayilthiruvoth@gmail.com"
git branch -M main
git remote add origin https://github.com/shyjukt/endtoendagent.git
git push -u origin main

echo "# Agentic-Chatbot" >> README.md
git init
git add README.md
git config --global user.email "shyju@shyju.koppayilthiruvoth@gmail.com"
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/Shyju-kt/Agentic-Chatbot.git
git push -u origin main

git remote -v
git remote set-url origin origin https://github.com/Shyju-kt/Agentic-Chatbot.git

git remote add origin https://github.com/Shyju-kt/Agentic-Chatbot.git
git branch -M main
git push -u origin main