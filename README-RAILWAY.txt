LEXUS GLORY VVIP - Railway deployment

1. Push this folder to a private GitHub repository.
2. Railway: New Project -> Deploy from GitHub Repo.
3. Build/install command: pip install -r requirements.txt
4. Start command: python -u app.py
5. Set environment variable ADMIN_PASSWORD to a strong unique password.
6. Ensure Railway PORT is used by the app (app.py reads PORT automatically).

Runtime account/token/device data from the uploaded archive was intentionally reset
before packaging. Do not commit real account passwords, JWTs, tokens, or user data.
