# 🛠️ Cursor i18n FAQ - Troubleshooting Guide

## 🚨 Common Issues

### ❓ Cursor is not displaying in my language after applying the patch

**Symptoms:** Cursor interface remains in English after running `cursor-i18n apply`

**Solutions:**
1. **Complete restart required** - Ensure Cursor is completely closed:
   - Close all Cursor windows
   - Check Task Manager for any remaining `Cursor.exe` processes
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
1. **Run as administrator:**
   - Right-click Command Prompt/Terminal
   - Select "Run as administrator"
   - Try the command again

2. **Check Cursor installation location:**
   - Ensure Cursor is installed in a standard location
   - Portable installations may require different handling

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

### 4️⃣ **Report Issues**
If problems persist, create a GitHub issue with:
- **OS Version:** Windows 10/11 build number
- **Cursor Version:** Help → About in Cursor
- **Command Used:** Exact command that failed
- **Error Output:** Full console output
- **Steps to Reproduce:** What you were trying to do

---

## 💡 Pro Tips

**🔧 Best Practices:**
- Always close Cursor completely before applying/reverting patches
- Run commands from an administrator terminal if you encounter permission issues
- Keep a note of your preferred language code for quick reapplication

**⚡ Quick Commands:**
```bash
# One-liner for Korean users
cursor-i18n apply --lang ko-kr

# Quick revert if something goes wrong
cursor-i18n revert

# Check what languages are available
cursor-i18n list
```

**📋 Before Reporting Issues:**
1. Try the general troubleshooting steps above
2. Check if your issue matches existing GitHub issues
3. Include system information and exact error messages

---

## 🔗 Need More Help?

- 📖 **Documentation:** [[Main README](https://github.com/somersby10ml/cursor-i18n#readme)](https://github.com/somersby10ml/cursor-i18n#readme)
- 💬 **Discussions:** [[GitHub Discussions](https://github.com/somersby10ml/cursor-i18n/discussions)](https://github.com/somersby10ml/cursor-i18n/discussions)
- 🐛 **Bug Reports:** [[GitHub Issues](https://github.com/somersby10ml/cursor-i18n/issues/new)](https://github.com/somersby10ml/cursor-i18n/issues/new)
- 🌟 **Feature Requests:** [[GitHub Issues](https://github.com/somersby10ml/cursor-i18n/issues/new?template=feature_request.md)](https://github.com/somersby10ml/cursor-i18n/issues/new?template=feature_request.md)