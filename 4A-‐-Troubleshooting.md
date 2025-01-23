# 1. Script Fails to Download

**Issue:** The script fails to download from the provided URL.

**Solution:**

- Ensure you have an active internet connection.
- Verify the URL is correct and accessible.
- Use the `curl` command with the `-v` option to get more details about the failure.

# 2. Permission Denied Errors

**Issue:** Permission denied errors when running the script.

**Solution:**

- Ensure you have the necessary permissions to execute the script.
- Use `chmod +x script_name.sh` to make the script executable.
- Run the script with `sudo` if it requires elevated privileges.

# 3. Missing Dependencies

**Issue:** The script skips installation of packages due to missing dependencies.

**Solution:**

- Check the script's documentation for a list of required dependencies.
- Install missing dependencies using `zypper install package_name`.

# 4. Custom Wallpapers Not Installed

**Issue:** Custom wallpapers are not installed in `/usr/share/wallpapers`.

**Solution:**

- Ensure the `./custom-wallpapers` directory exists in the same working directory as the script/terminal.
- Verify the wallpapers are in the correct format and have the necessary permissions.

# 5. Sound Theme Not Applied

**Issue:** The MacOcean sound theme is not applied.

**Solution:**

- Ensure the sound theme files are correctly downloaded and placed in the appropriate directory.
- Verify the sound theme is selected in the KDE Plasma settings.

# 6. `login_tasks.sh` Not Executed at Startup

**Issue:** The `login_tasks.sh` script is not executed at startup.

**Solution:**

- Ensure the `login_tasks.sh` script is placed in the `~/.scripts` directory.
- Add the script to the Auto Start section in Plasma settings.

# 7. General Script Errors

**Issue:** The script encounters general errors during execution.

**Solution:**

- Check the log file (`/tmp/DAK404-OpenSUSE-Setup.log`) for detailed error messages.
- Review the script for any syntax errors or incorrect commands.
- Ensure all required files and directories are present and accessible.