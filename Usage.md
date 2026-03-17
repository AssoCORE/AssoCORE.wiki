
### 🚀 Quick Start: One-Command Deployment

Deploy the entire AssoCORE platform with a single command:

```bash
./k8s/deploy-all.sh
```

The script will:
- ✅ Guide you through cluster setup (k3d or k3s)
- ✅ Prompt for configuration (with secure password generation)
- ✅ Deploy all services automatically
- ✅ Show access URLs and credentials

**Time:** ~5-10 minutes  
**Difficulty:** Beginner-friendly

**📖 [Complete One-Command Deployment Guide](https://github.com/AssoCORE/AssoCORE/blob/main/docs/ONE_COMMAND_DEPLOYMENT.md)**

---

### Manual Deployment

For step-by-step control:

1. **Setup Kubernetes cluster:**
   ```bash
   ./k8s/install-k3d.sh  # Or install k3s
   ```

2. **Configure environment:**
   ```bash
   cp k8s/.env.example k8s/.env
   # Edit k8s/.env with your credentials
   ```

3. **Deploy:**
   ```bash
   kubectl apply -f k8s/00-namespace/
   ./k8s/01-secrets/create-app-secrets.sh
   ./k8s/deploy-core-services.sh
   ./k8s/deploy-apps.sh
   ```

**📖 [Complete Testing Guide](https://github.com/AssoCORE/AssoCORE/blob/main/docs/src/content/docs/guides/how-to/testing-deployment.mdx)**

Please check [TroubleShooting](https://github.com/AssoCORE/AssoCORE/wiki/Troubleshooting-&-FAQ) if you have an unexpected error.

---

### Cleanup

Remove all AssoCORE resources:

```bash
./k8s/cleanup.sh
```

Or force cleanup without prompts:

```bash
./k8s/cleanup.sh --force
```