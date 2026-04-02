Installation
1. Clone the repository
bashgit clone https://github.com/YOUR_USERNAME/routeshare.git
cd routeshare
2. Install Flutter dependencies
bashflutter pub get
3. Set up Firebase (Member 2 will share the config file)
Ask Member 2 for google-services.json (Android) and GoogleService-Info.plist (iOS) and place them in:

Android: android/app/google-services.json
iOS: ios/Runner/GoogleService-Info.plist

4. Run the app
bashflutter run
Verify your setup
bashflutter doctor
All items should show a green checkmark.

Branch Strategy
main          ← Production-ready. Protected. Merge via PR only.
  └── dev     ← Integration branch. All features merge here first.
        ├── feat/frontend   ← Member 1 (Flutter UI)
        ├── feat/backend    ← Member 2 (Firebase)
        └── feat/devops     ← Member 3 (CI/CD, tests)
Workflow for each feature
bash# 1. Always pull latest dev before starting work
git checkout dev
git pull origin dev

# 2. Create or switch to your feature branch
git checkout feat/frontend

# 3. Make your changes, then commit
git add .
git commit -m "feat: add route list screen"

# 4. Push your branch
git push origin feat/frontend

# 5. Open a Pull Request from feat/frontend → dev
# At least one other team member must review before merging
Commit message format
feat: add new feature
fix: fix a bug
style: UI/styling changes (no logic change)
docs: update documentation
test: add or update tests
chore: setup, config, dependencies

Sprint Progress
SprintSubchapterTopicStatus1—Project Setup & Problem Statement✅ Done21Flutter & Firebase Ecosystem✅ Done22Flutter Project Scaffold🔄 In progress23–51Full App Build⏳ Upcoming

Contributing

Never push directly to main or dev
Always create a Pull Request and request a review
Keep your feature branch up to date with dev to avoid conflicts
Write at least a short description in every PR explaining what you changed and why
If you're blocked, open a GitHub Issue so the team knows


License
This project is for educational purposes as part of the Simulated Work program.

Built with Flutter & Firebase — Sprint 2, Mobile Application Development