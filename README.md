# Intellifer Insights: server setup

Run these in the same place as Plane's Docker commands (WSL), inside this folder.

1. Create `.env` with a new database password (letters and numbers only):
   ```
   INSIGHTS_DB_PASSWORD=YourNewPassword
   ```
2. Copy the settings file, then fill it in. Use the same database password in `ConnectionStrings__Insights`.
   ```
   cp insights.env.example insights.env
   ```
3. Load the app and start it:
   ```
   cat intellifer-insights.tar.part* | docker load
   docker compose up -d
   curl http://localhost:5090/insights/health
   ```
   The last command should answer `ok`.
4. In IIS, on the `projects.corp.intellifer.com` site, add this rule **above** the Plane rule:
   ```xml
   <rule name="Insights" stopProcessing="true">
     <match url="^insights(/.*)?$" />
     <action type="Rewrite" url="http://localhost:5090/{R:0}" />
   </rule>
   ```
5. Open https://projects.corp.intellifer.com/insights

**To update:** `git pull`, then run the `cat … | docker load` and `docker compose up -d` commands again.

`.env` and `insights.env` hold passwords, so git ignores them. Never commit them.
