BIJOY VPS - Render deployment

1. Upload the contents of this ZIP to the ROOT of a GitHub repository.
   app.py, requirements.txt, render.yaml and templates/ must be at repository root.
2. In Render choose New + > Blueprint and connect that GitHub repository.
3. Render reads render.yaml and deploys the web service.
4. Open Render > your service > Environment and copy the generated NORMAL_PASSWORD.
   Use that exact value on the BIJOY VPS login page. Do not share it publicly.

Files included:
- app.py: Flask web panel
- requirements.txt: required deployment packages
- render.yaml and Procfile: Render/Gunicorn configuration
- templates/: website pages

Important limitations:
- Render Free web services sleep after inactivity and have an ephemeral filesystem.
  Uploaded files and panel data may be lost on restart/redeploy. Persistent storage
  requires a plan that supports a persistent disk and correct disk mounting.
- This panel launches uploaded Python/Node processes inside the same web service.
  It is not an isolated multi-tenant execution environment. Only upload and run code
  you trust. For production multi-user hosting, use isolated worker containers/VMs.
- Dashboard system stats may show unavailable values if the host restricts metrics;
  this no longer causes the /api/stats endpoint to return HTTP 500.
