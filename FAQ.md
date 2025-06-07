# 🛠️ Cursor i18n FAQ - Troubleshooting Guide

## 🚨 Common Issues

### ❓ Cursor is not displaying in my language after applying the patch

**Symptoms:** Cursor interface remains in English after running `cursor-i18n apply`

**Solutions:**
1. **Complete restart required** - Ensure Cursor is completely closed:
   - Close all Cursor windows
   - **Windows:** Check Task Manager for any remaining `Cursor.exe` processes
   - **macOS:** Check Activity Monitor for Cursor processes or use `pkill -f Cursor`
   - End all Cursor-related processes if found
   - Restart Cursor

2. **Verify patch application:**
   - Check console output for success messages
   - Look for confirmation that translation files were applied
   - Ensure no error messages appeared during patching

3. **Language detection issues:**
   ```bash
   # Try manual language specification
   cursor-i18n apply --lang ko-kr
   
   # Check supported languages
   cursor-i18n list
   ```

---

### 💥 Cursor won't start after applying the patch

**Symptoms:** Cursor fails to launch or crashes immediately after patching

**Solutions:**
1. **Quick fix - Revert and reapply:**
   ```bash
   cursor-i18n revert && cursor-i18n apply
   ```
   Then restart Cursor completely.

2. **If the issue persists:**
   - Run revert command to restore original files:
     ```bash
     cursor-i18n revert
     ```
   - Check if Cursor starts normally after revert
   - If manual backup restoration is needed, navigate to Cursor installation directory and restore `.backup` files

3. **Clean reinstall approach:**
   ```bash
   # Ensure clean state
   cursor-i18n revert
   
   # Clear any cached data (optional)
   # Close Cursor completely
   
   # Reapply patch
   cursor-i18n apply --lang [your-language]
   ```

---

### 🔄 Patch stops working after Cursor update

**Symptoms:** Language reverts to English after Cursor updates

**Solution:**
Cursor updates overwrite modified files. Simply reapply the patch:
```bash
cursor-i18n@latest apply
```

**Pro tip:** Bookmark this command for quick reapplication after updates!

---

### 🚫 Permission denied or access errors

**Symptoms:** Error messages about file permissions or access denied

**Solutions:**

#### 🪟 **Windows:**
1. **Run as administrator:**
   - Right-click Command Prompt/Terminal
   - Select "Run as administrator"
   - Try the command again

2. **Check Cursor installation location:**
   - Ensure Cursor is installed in a standard location
   - Portable installations may require different handling

#### 🍎 **macOS:**

**🎯 FIRST TRY (Recommended & Safer):**
1. **Open Cursor and use its built-in terminal:**
   - Open Cursor application
   - Open the integrated terminal (`View → Terminal` or `` Ctrl+` ``)
   - Run the command directly in Cursor's terminal:
   ```bash
   # Use any package manager available
   npx cursor-i18n@latest apply --lang [your-language]
   # OR
   bunx cursor-i18n@latest apply --lang [your-language]
   # OR  
   pnpx cursor-i18n@latest apply --lang [your-language]
   ```
2. **Restart Cursor completely** (close all windows and reopen)

**🔧 IF CURSOR TERMINAL DOESN'T WORK:**
1. **Grant external terminal accessibility permissions (TEMPORARILY):**
   - Open **System Settings** (or **System Preferences** on older macOS)
   - Navigate to **Privacy & Security** → **Accessibility**
   - Click the **🔒 lock icon** and enter your password
   - Find your terminal app (Terminal, iTerm2, etc.) in the list
   - **Enable the checkbox** next to your terminal
   - If your terminal isn't listed, click **"+"** to add it manually

2. **Run command and immediately secure:**
   ```bash
   # Run your cursor-i18n command
   cursor-i18n apply --lang [your-language]
   
   # Then IMMEDIATELY disable accessibility permissions:
   # System Settings → Privacy & Security → Accessibility → Disable your terminal
   ```

3. **Alternative permission fix:**
   ```bash
   # Try with sudo if accessibility permissions don't work
   sudo cursor-i18n apply --lang [your-language]
   ```

3. **Check file permissions:**
   ```bash
   # Verify you have write access to Cursor directory
   ls -la /Applications/Cursor.app/Contents/Resources/
   ```

---

### 🌐 Language not fully translated

**Symptoms:** Some parts of the interface remain in English

**Explanation:**
- Translation coverage may vary by language
- Some dynamic content might not be translatable
- New Cursor features may not be translated yet

**Solutions:**
- Check if you're using the latest version: `cursor-i18n@latest`
- Report missing translations as GitHub issues
- Consider contributing translations for your language

---

## 🍎 macOS-Specific Issues

### 🎯 **Smart Troubleshooting Workflow**

**Step 1: Try Cursor's Built-in Terminal (SAFEST)**
```bash
# Open Cursor → View → Terminal (or Ctrl+`)
# Then run:
npx cursor-i18n@latest apply --lang ko-kr
# OR
bunx cursor-i18n@latest apply --lang ko-kr
```
**Then restart Cursor completely**

**Step 2: External Terminal (Only if Step 1 fails)**

### 🔐 **Security & Privacy Roadblocks**

**Problem:** External terminal blocked by macOS when accessing app bundles

**🛡️ SECURE Solution (Only if Cursor terminal failed):**
1. **System Settings → Privacy & Security → Accessibility**
2. **Unlock with your password** 🔓
3. **Add your external terminal** (Terminal.app, iTerm2, etc.)
4. **Enable the toggle** ✅
5. **Run your cursor-i18n command**
6. **🚨 IMMEDIATELY disable the toggle** after completion
7. **Lock settings** 🔒

**⚠️ Why disable after use?**
Accessibility permissions grant broad system access that could be exploited if your terminal is compromised. Only enable when needed!

### 📁 **App Bundle Permissions**

**Problem:** Cannot modify files inside `/Applications/Cursor.app/`

**Quick fixes:**
```bash
# Option 1: Use sudo (temporary fix)
sudo cursor-i18n apply

# Option 2: Change ownership (permanent fix)
sudo chown -R $(whoami) /Applications/Cursor.app/Contents/Resources/app/

# Option 3: Run from terminal with full disk access
# System Settings → Privacy & Security → Full Disk Access → Add Terminal
```

### 🛡️ **Gatekeeper Issues**

**Problem:** macOS blocking execution due to security policies

**Solution:**
```bash
# Remove quarantine attribute if needed
xattr -dr com.apple.quarantine /Applications/Cursor.app
```

---

## 🆘 General Troubleshooting Steps

When encountering any issue:

### 1️⃣ **First Response**
```bash
# Always try reverting first
cursor-i18n revert

# Then reapply
cursor-i18n apply
```

### 2️⃣ **Check Console Output**
- Look for error messages in the terminal
- Note any file paths or permission errors
- Check for network connectivity issues (if downloading latest version)

### 3️⃣ **Verify Installation**
```bash
# Check if cursor-i18n is properly installed
cursor-i18n --version

# List available commands
cursor-i18n --help
```

### 4️⃣ **Platform-Specific Checks**

#### **Windows:**
- Check Windows Defender/antivirus isn't blocking file modifications
- Verify Cursor installation directory permissions

#### **macOS:**
- Confirm terminal has necessary permissions (Accessibility + Full Disk Access)
- Check Console.app for any system-level errors
- Verify Cursor.app isn't in quarantine

### 5️⃣ **Report Issues**
If problems persist, create a GitHub issue with:
- **OS Version:** Windows 10/11 build number or macOS version (e.g., macOS 14.0 Sonoma)
- **Cursor Version:** Help → About in Cursor
- **Terminal Used:** Command Prompt, PowerShell, Terminal.app, iTerm2, etc.
- **Command Used:** Exact command that failed
- **Error Output:** Full console output
- **Steps to Reproduce:** What you were trying to do

---

## 💡 Pro Tips

**🔧 Best Practices:**
- Always close Cursor completely before applying/reverting patches
- **Windows:** Run commands from an administrator terminal if you encounter permission issues
- **macOS:** Try Cursor's built-in terminal first, only use external terminal with temporary Accessibility permissions if needed
- Keep a note of your preferred language code for quick reapplication

**⚡ Quick Commands:**
```bash
# One-liner for Korean users
cursor-i18n apply --lang ko-kr

# Quick revert if something goes wrong
cursor-i18n revert

# Check what languages are available
cursor-i18n list

# macOS: Try in Cursor terminal first (safest)
npx cursor-i18n@latest apply --lang ko-kr

# macOS: External terminal with sudo (if needed)
sudo cursor-i18n apply --lang ko-kr
```

**📋 Before Reporting Issues:**
1. Try the general troubleshooting steps above
2. Check platform-specific solutions (Windows/macOS)
3. Verify your terminal has the necessary permissions
4. Check if your issue matches existing GitHub issues
5. Include system information and exact error messages

---

## 🔗 Need More Help?

- 📖 **Documentation:** [Main README](https://github.com/somersby10ml/cursor-i18n#readme)
- 💬 **Discussions:** [GitHub Discussions](https://github.com/somersby10ml/cursor-i18n/discussions)
- 🐛 **Bug Reports:** [GitHub Issues](https://github.com/somersby10ml/cursor-i18n/issues/new)
- 🌟 **Feature Requests:** [GitHub Issues](https://github.com/somersby10ml/cursor-i18n/issues/new?template=feature_request.md)

---

**🎯 TL;DR for macOS Users:**
**First:** Try `npx cursor-i18n@latest apply` in Cursor's built-in terminal, then restart Cursor. **If that fails:** Use external terminal with temporary Accessibility permissions, then **immediately disable** for security! 🔒🚀