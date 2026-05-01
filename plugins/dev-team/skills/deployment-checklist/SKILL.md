---
name: deployment-checklist
description: Reviews Docker configs, environment variables, and deployment setups for web apps. Generates pre-ship deployment checklists and catches misconfigurations before they cause production issues. Use this skill whenever the user is about to deploy, has just deployed and something broke, is setting up a new environment, or is migrating between hosting platforms. Trigger for phrases like "I'm about to deploy", "set up the environment", "check my Docker config", "something broke after deploying", "migrate to", "env variables", "production setup", or any time code is being moved from dev to production. Also trigger automatically after a new feature is confirmed working in dev — deployment readiness is part of the definition of done. Calls brand-context-loader first to pick up the deployment target and workflow discipline from brand.md.
---

# Deployment & Environment Checklist

Pre-ship and post-deploy review. Prevents the recurring pain of broken deployments and environment mismatches.

---

## Step 0: Load brand context

Call `brand-context-loader` first. From `brand.md → Tech Stack`, extract:
- **Hosting / deployment target** — determines which platform-specific section applies (Step 6)
- **Deployment pattern** — staging-first? CI/CD auto-deploy? Manual?
- **Workflow discipline** — if "staging-first," never suggest auto-deploying to production

If `brand.md` has no Tech Stack section, ask:
> "What's the deployment target (Alibaba Cloud / Railway / Vercel / AWS / VPS / local), and is there a staging step or direct to production?"

---

## Step 1: Intake

Accept in any form:
- **Docker Compose / Dockerfile** → audit it
- **Environment variable list** → audit it
- **Deployment description** (verbal) → generate a checklist
- **"Something broke after deploying"** → run the post-deploy diagnosis flow (Step 5)

If unclear, ask ONE question:
> "Are you deploying for the first time, updating an existing deployment, or diagnosing something that broke?"

---

## Step 2: Pre-Deploy Checklist

Run through every item before touching production. Mark ✅ / ⚠️ / ❌:

### Code Readiness
- [ ] All new features tested locally (or in staging)
- [ ] No debug log statements left in production paths
- [ ] No hardcoded localhost URLs
- [ ] `.env.example` updated with any new variables
- [ ] Dependencies up to date (security audit clean)
- [ ] Database migrations written and tested
- [ ] Migration rollback script ready

### Environment Variables
- [ ] All required env vars defined in production environment
- [ ] No dev-only values accidentally used in production (e.g. `NODE_ENV=development`)
- [ ] Database connection string points to production DB
- [ ] API keys and secrets are production versions (not test/sandbox)
- [ ] JWT secret or session secret is set and non-default
- [ ] CORS origins locked down to production domains only

### Docker / Container (if applicable)
- [ ] Dockerfile uses a specific base image tag (not `latest`)
- [ ] `.dockerignore` excludes dependency folders, `.env`, logs
- [ ] Container runs as non-root user
- [ ] Health check defined in Dockerfile or Compose
- [ ] Exposed ports match what the app actually listens on
- [ ] Volume mounts for persistent data correctly configured

### Database
- [ ] Production DB backed up before migration
- [ ] Migration tested on a copy of production data
- [ ] Connection pool size appropriate for expected load
- [ ] DB credentials are not the same as dev credentials

### Networking & Domains
- [ ] SSL/TLS configured (HTTPS only in production)
- [ ] Domain DNS pointing to correct server IP
- [ ] Firewall rules allow only necessary ports (80, 443, app port)
- [ ] Internal services (DB, Redis) not exposed to public internet

---

## Step 3: Docker Config Audit

When a Dockerfile or docker-compose.yml is provided:

```
DOCKER AUDIT
════════════════════════════════════════
Dockerfile
  Base image pinned:          ✅ / ❌
  Non-root user:              ✅ / ❌
  .dockerignore present:      ✅ / ❌
  Health check defined:       ✅ / ❌
  Build cache optimized:      ✅ / ❌
    (COPY manifest before COPY . .)

docker-compose.yml
  Env vars via .env file:     ✅ / ❌
  No secrets in compose file: ✅ / ❌
  Restart policy set:         ✅ / ❌
  Named volumes (not paths):  ✅ / ❌
  Networks defined:           ✅ / ❌
════════════════════════════════════════
```

Output corrected versions of any flagged configs.

---

## Step 4: Environment Variable Audit

When an env var list or `.env` file is provided:

```
ENV AUDIT
════════════════════════════════════════
DATABASE_URL         ✅ Set
JWT_SECRET           ✅ Set
NODE_ENV             ✅ production
PORT                 ✅ Set
CORS_ORIGIN          ⚠️  Set to * — lock down to specific domain
SMTP_PASSWORD        ❌ Missing — email features will fail
[CLOUD_PROVIDER]_ACCESS_KEY   ✅ Set
════════════════════════════════════════
```

Flag:
- Missing required vars
- Insecure values (`*` wildcards, default secrets, `NODE_ENV=development`)
- Vars that look like dev/sandbox versions of production services

---

## Step 5: Post-Deploy Diagnosis

When something broke after deploying, run this flow:

```
POST-DEPLOY DIAGNOSIS
────────────────────────────────────────
1. Check logs first
   → Docker: docker logs [container_name] --tail 100
   → PM2: pm2 logs
   → Platform: check the hosting provider's log dashboard (from brand.md)

2. Verify the container/process is running
   → docker ps
   → pm2 status

3. Test the health endpoint
   → curl https://yourdomain.com/health

4. Check env vars loaded correctly
   → docker exec [container] env | grep KEY_NAME

5. Check DB connectivity
   → Can the app reach the DB? Check connection string.
   → Did migrations run? Check migration log.

6. Check for port conflicts
   → Is something else running on the same port?

7. Compare with last working deploy
   → What changed? New env vars? New migration? New dependency?
```

After running through this, output a diagnosis:
```
DIAGNOSIS
Issue: [What's wrong]
Root Cause: [Why it broke]
Fix: [Exact steps to resolve]
Prevent Next Time: [What to add to checklist]
```

---

## Step 6: Platform-Specific Notes

Apply the section matching `brand.md → Tech Stack → Hosting`. Skip the others.

### Alibaba Cloud (ECS + Docker)
- Use Alibaba Container Registry for Docker images (faster pull than Docker Hub in Asia)
- Set up Log Service for centralized logging
- Security Group rules: open 80/443, keep DB port internal only
- Use RAM roles instead of hardcoding access keys

### Railway
- Environment variables set in Railway dashboard, not `.env` file
- Use Railway's PostgreSQL / Redis addons — auto-inject connection strings
- Cron jobs configured in `railway.toml` or via Railway scheduler

### Vercel / Netlify
- Environment variables per environment (production / preview / development)
- Serverless function timeouts — watch for long-running operations
- Framework presets — confirm the detected framework matches your codebase

### AWS (EC2 / ECS / Lambda)
- IAM roles over hardcoded credentials
- Security Groups + VPC + subnets configured
- CloudWatch for logging and alerts

### DigitalOcean / VPS + PM2
- `pm2 start ecosystem.config.js` for process management
- `pm2 startup` to auto-restart on server reboot
- `pm2 save` after configuring

### Local (development only)
- Clearly separate `.env` and `.env.local` to avoid accidents
- Never treat local as a deployment target for anything customer-facing

---

## Behavior Rules

- **Blocking vs. non-blocking issues.** Mark critical failures (app won't start, data loss risk) separately from warnings (suboptimal config).
- **Always output the fix, not just the flag.** Every ❌ includes a corrected snippet or exact command.
- **No "it depends".** Make a recommendation. The user can override it.
- **Post-deploy diagnosis is systematic.** Always start from logs, not assumptions.
- **Rollback plan always noted.** If something can go wrong, document how to undo it.
- **Respect brand.md's workflow discipline.** If staging-first is declared, never recommend skipping to production.
