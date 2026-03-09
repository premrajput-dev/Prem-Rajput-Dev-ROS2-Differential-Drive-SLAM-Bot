# GitHub Setup Instructions

Complete guide to uploading the ROS2 SLAM Bot project to GitHub.

## Prerequisites

- GitHub account (create at https://github.com if needed)
- Git installed on your machine
- SSH key setup (recommended) or HTTPS credentials

## Step 1: Create GitHub Repository

1. **Go to GitHub**
   - Visit https://github.com/new
   - Sign in with your account

2. **Create New Repository**
   - **Repository name**: `robot_slam_ws`
   - **Description**: "ROS2 Differential Drive SLAM Bot with LiDAR-based SLAM and autonomous navigation"
   - **Visibility**: Public (or Private)
   - **Initialize repository**: Do NOT initialize with README, .gitignore, or license
   - Click "Create repository"

3. **Note the Repository URL**
   - HTTPS: `https://github.com/yourusername/robot_slam_ws.git`
   - SSH: `git@github.com:yourusername/robot_slam_ws.git`

## Step 2: Push Project to GitHub

### Using SSH (Recommended)

1. **Generate SSH key** (if not already done)
   ```bash
   ssh-keygen -t ed25519 -C "your.email@example.com"
   # Follow prompts, press Enter for defaults
   ```

2. **Add SSH key to GitHub**
   ```bash
   cat ~/.ssh/id_ed25519.pub
   # Copy output and go to: https://github.com/settings/keys
   # Click "New SSH key", paste, and save
   ```

3. **Initialize Git in project**
   ```bash
   cd ~/robot_slam_ws
   git init
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```

4. **Add files and make first commit**
   ```bash
   git add .
   git commit -m "Initial commit: ROS2 SLAM Bot project structure"
   ```

5. **Push to GitHub**
   ```bash
   git branch -M main
   git remote add origin git@github.com:yourusername/robot_slam_ws.git
   git push -u origin main
   ```

### Using HTTPS (Alternative)

1. **Initialize Git**
   ```bash
   cd ~/robot_slam_ws
   git init
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```

2. **Add and commit**
   ```bash
   git add .
   git commit -m "Initial commit: ROS2 SLAM Bot project structure"
   ```

3. **Push to GitHub**
   ```bash
   git branch -M main
   git remote add origin https://github.com/yourusername/robot_slam_ws.git
   git push -u origin main
   # You'll be prompted for GitHub credentials
   ```

## Step 3: Verify on GitHub

1. **Refresh GitHub page**
   - Visit https://github.com/yourusername/robot_slam_ws
   - Verify all files are present

2. **Check key files**
   - [ ] README.md displayed correctly
   - [ ] All src/ packages visible
   - [ ] docs/ folder with guides
   - [ ] LICENSE file present

## Step 4: Setup GitHub Features

### Enable Discussions

1. **Go to Settings**
   - Repository → Settings → Features
   - Check "Discussions"
   - Click "Set up discussions"

### Enable Issues

1. **Go to Settings**
   - Repository → Settings → Features
   - Check "Issues"

### Configure Branch Protection

1. **Go to Settings**
   - Branches → Add rule
   - **Branch name pattern**: `main`
   - Enable:
     - Require pull request reviews (1)
     - Require status checks to pass
     - Require branches to be up to date

### Setup CI/CD

GitHub Actions workflow already included:
- **File**: `.github/workflows/build.yml`
- Automatically builds on push
- Runs tests
- Lints code

## Step 5: Add Badges to README

Update README.md with build status:

```markdown
![Build Status](https://github.com/yourusername/robot_slam_ws/actions/workflows/build.yml/badge.svg)
```

## Step 6: Create Documentation

Update the following files:

### docs/INSTALLATION.md
- ✅ Already created
- Instructions for ROS2 installation

### docs/HARDWARE_SETUP.md
- ✅ Already created
- Hardware assembly guide

### docs/TROUBLESHOOTING.md
- Create with common issues
- Solutions and debugging tips

### docs/FIELD_TESTING.md
- Testing protocols
- Performance metrics

## Step 7: Manage the Repository

### Daily Workflow

```bash
# Create feature branch
git checkout -b feature/your-feature

# Make changes
# ...

# Commit with clear messages
git add .
git commit -m "feat: add feature description"

# Push to GitHub
git push origin feature/your-feature

# Create Pull Request on GitHub
```

### Merge Pull Request

1. **On GitHub**
   - Go to Pull Requests tab
   - Click "Review changes"
   - Approve and merge
   - Delete branch

2. **Locally**
   ```bash
   git checkout main
   git pull origin main
   ```

### Update Local Repository

```bash
# Fetch latest changes
git fetch origin

# Update main branch
git pull origin main

# Sync all branches
git pull --all
```

## Step 8: Release Setup

### Create Release

```bash
# Tag a release
git tag -a v1.0.0 -m "Version 1.0.0 - Initial release"

# Push tag to GitHub
git push origin v1.0.0
```

### On GitHub

1. **Go to Releases**
   - Click "Draft a new release"
   - **Choose a tag**: v1.0.0
   - **Title**: "Version 1.0.0"
   - **Description**: Add release notes
   - Click "Publish release"

## Project File Structure on GitHub

```
robot_slam_ws/
├── .github/
│   └── workflows/
│       └── build.yml          # CI/CD pipeline
├── .gitignore                 # Git ignore rules
├── docs/
│   ├── HARDWARE_SETUP.md      # Hardware assembly
│   ├── INSTALLATION.md        # Software installation
│   ├── SOFTWARE_CONFIGURATION.md
│   ├── TROUBLESHOOTING.md
│   └── FIELD_TESTING.md
├── src/
│   ├── robot_bringup/         # Launch files
│   ├── robot_description/     # URDF models
│   ├── robot_hardware/        # Low-level drivers
│   ├── robot_navigation/      # Nav2 config
│   └── robot_slam/            # SLAM config
├── scripts/                   # Utility scripts
├── tests/                     # Test files
├── CONTRIBUTING.md            # Contribution guidelines
├── LICENSE                    # MIT License
├── README.md                  # Project overview
└── setup.py                   # Python package setup (optional)
```

## Important Files to Keep Updated

1. **README.md**
   - Keep features list current
   - Update quick start as needed

2. **docs/INSTALLATION.md**
   - Update for new dependencies
   - Add new troubleshooting tips

3**CONTRIBUTING.md**
   - Keep coding guidelines current
   - Update code style if changed

4. **.github/workflows/build.yml**
   - Update ROS2 version if upgrading
   - Add new linting rules

## GitHub Best Practices

### Commit Messages
```
feat: add feature description
fix: fix bug description  
docs: update documentation
style: code formatting
refactor: restructure code
test: add tests
chore: maintenance tasks
```

### Pull Request Template

Create `.github/pull_request_template.md`:
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation
- [ ] Other

## Testing
How was this tested?

## Checklist
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] Tests pass locally
```

### Issue Template

Create `.github/ISSUE_TEMPLATE/bug_report.md`:
```markdown
**Describe the bug**
Brief description

**Steps to reproduce**
1. ...
2. ...

**Expected behavior**
What should happen

**Actual behavior**
What actually happened

**Environment**
- OS: 
- ROS2 version:
- Hardware:

**Logs**
```

## Useful GitHub Links

- **Your Repository**: https://github.com/yourusername/robot_slam_ws
- **Issues**: https://github.com/yourusername/robot_slam_ws/issues
- **Pull Requests**: https://github.com/yourusername/robot_slam_ws/pulls
- **Settings**: https://github.com/yourusername/robot_slam_ws/settings
- **Actions/CI**: https://github.com/yourusername/robot_slam_ws/actions
- **Releases**: https://github.com/yourusername/robot_slam_ws/releases

## Cloning Your Repository

Others can now clone your project:

```bash
# HTTPS
git clone https://github.com/yourusername/robot_slam_ws.git

# SSH
git clone git@github.com:yourusername/robot_slam_ws.git

# Then setup
cd robot_slam_ws
rosdep install --from-paths src --ignore-src -y
colcon build
source install/setup.bash
```

## Troubleshooting

### Permission Denied (SSH)

```bash
# Check SSH key
ssh -T git@github.com

# If fails, add key to agent
ssh-add ~/.ssh/id_ed25519
```

### Branch Conflicts

```bash
# Fetch latest
git fetch origin

# Rebase on main
git rebase origin/main

# Force push (careful!)
git push --force-with-lease
```

### Large Files

Keep in `.gitignore`:
- `build/`, `install/`, `log/` (build artifacts)
- `*.bag` (ROS bags can be huge)
- `maps/*.pgm` (saved maps)

## Next Steps

1. ✅ Repository created
2. ✅ Code pushed
3. ✅ CI/CD configured
4. Consider: Add wiki for detailed documentation
5. Consider: Create issue templates for bug reports
6. Share with collaborators!

---

Your project is now on GitHub and ready for collaboration! 🚀

