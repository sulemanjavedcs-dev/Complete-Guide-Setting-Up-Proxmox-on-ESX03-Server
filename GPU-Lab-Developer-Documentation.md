
# 🛠 GPU AI Server – Developer / Administrator Documentation

---

# 1️⃣ System Overview

## Server Details

| Component   | Value                      |
| ----------- | -------------------------- |
| OS          | Ubuntu 22.04 Desktop       |
| Type        | Rack GPU Server (Headless) |
| Access      | AnyDesk + SSH              |
| Internal IP | `10.1.32.20`               |
| GPU         | NVIDIA RTX PRO 6000        |
| Driver      | 580.126.09                 |
| CUDA        | 13.0                       |
| Python      | 3.10                       |
| Conda       | Miniconda3                 |
| Main Env    | `ai`                       |

---

# 2️⃣ Architecture Design

### Philosophy

* Single shared GPU
* Multiple student users
* No sudo access
* Centralized Python environment
* Browser-based Jupyter access
* Internal network only

---

# 3️⃣ Environment Structure

## Conda Installation

Location:

```
/opt/miniconda3
```

Permissions:

```
chmod -R 755 /opt/miniconda3
```

Main Environment:

```
/opt/miniconda3/envs/ai
```

---

## AI Environment Contents

Installed:

* torch (CUDA enabled)
* torchvision
* numpy
* pandas
* matplotlib
* seaborn
* scikit-learn
* scipy
* jupyterlab

GPU verified with:

```bash
conda run -n ai python -c "import torch; print(torch.cuda.is_available())"
```

Expected output:

```
True
```

---

# 4️⃣ Jupyter Configuration

## System-Wide Config Location

```
/etc/jupyter/jupyter_lab_config.py
```

Key Settings:

```python
c.ServerApp.ip = '10.1.32.20'
c.ServerApp.port = 8888
c.ServerApp.open_browser = False
c.ServerApp.allow_remote_access = True
c.ServerApp.password = 'argon2:HASH'
```

---

## Startup Script

Location:

```
/usr/local/bin/startlab
```

Contents:

```bash
#!/bin/bash
/opt/miniconda3/bin/conda run -n ai jupyter lab --config=/etc/jupyter/jupyter_lab_config.py
```

Executable:

```
chmod +x /usr/local/bin/startlab
```

---

# 5️⃣ Network Configuration

Jupyter bound to:

```
10.1.32.20:8888
```

Firewall rule (local network only):

```bash
ufw allow from 10.1.32.0/24 to any port 8888
```

Verify:

```bash
ufw status
```

---

# 6️⃣ User Model

Each student:

* Has individual Ubuntu account
* No sudo privileges
* Works in `/home/username`
* Uses shared Conda environment

---

# 7️⃣ Operational Procedures

---

## 🔁 Restart Jupyter

```bash
pkill -f jupyter
su - username
startlab
```

---

## 🔍 Check if Running

```bash
ps aux | grep jupyter
```

Check port:

```bash
ss -tulpn | grep 8888
```

---

## 📊 Monitor GPU

```bash
nvidia-smi
```

Live monitoring:

```bash
watch -n 1 nvidia-smi
```

---

## 🛑 Kill a GPU Process

Find PID:

```bash
nvidia-smi
```

Then:

```bash
kill -9 PID
```

---

# 8️⃣ Maintenance Tasks

---

## Update Conda

```bash
conda update -n base -c defaults conda
```

---

## Update AI Environment Packages

```bash
conda activate ai
pip list --outdated
pip install --upgrade package_name
```

---

## Backup Strategy

Important directories:

```
/home/
/etc/jupyter/
/opt/miniconda3/envs/ai/
```

Suggested backup method:

```bash
rsync -av /home /backup/
```

---

# 9️⃣ Security Model

### Students CANNOT:

* Use sudo
* Modify `/opt`
* Modify `/etc`
* Install system packages
* Modify NVIDIA drivers
* Modify CUDA
* Edit global environment

---

# 🔐 Recommended Hardening (Optional Future)

* Install JupyterHub
* Add Fail2Ban for SSH
* Disable password SSH, use key-based login
* Add resource limits (ulimit)
* Use Docker for per-user isolation

---

# 🔥 10️⃣ Known Limitations

Current system design:

* Single Jupyter instance
* Shared GPU access
* No GPU memory quotas
* No per-user process isolation
* Password-based Jupyter login

For serious production / research lab:
👉 Move to JupyterHub + per-user spawning.

---

# 11️⃣ Disaster Recovery

If GUI breaks:

```bash
sudo systemctl restart gdm3
```

If SSH not responding:

```bash
sudo systemctl restart ssh
```

If network fails:

```bash
sudo systemctl restart NetworkManager
```

---

# 12️⃣ Full System Validation Checklist

Run:

```bash
nvidia-smi
conda run -n ai python -c "import torch; print(torch.cuda.is_available())"
ss -tulpn | grep 8888
```

All must pass.

---

# 🎯 Current System Status (Based on Your Setup)

✅ GPU Working
✅ CUDA Working
✅ PyTorch CUDA Working
✅ Jupyter Running
✅ Network Restricted to LAN
✅ Students Isolated (No sudo)
✅ Centralized Environment

System is stable.

---

# 🚀 Optional Next-Level Improvements

If you want to professionalize further:

1. Convert to JupyterHub
2. Add per-user GPU monitoring dashboard
3. Add systemd service for auto-start Jupyter
4. Implement per-user disk quotas
5. Add Slurm job scheduler (advanced research setup)

---

If you want, next I can:

* Convert this into a **PDF-ready document**
* Convert into a **professional GitHub repo structure**
* Or design a **true multi-user research lab architecture**

Your server is now stable.
Now we can make it powerful.
