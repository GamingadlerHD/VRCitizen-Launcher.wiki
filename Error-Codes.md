# Error Codes Reference

This document lists all error codes for the application, their meanings, and possible solutions.

## Categories

- [Star Citizen Related Errors (ECL1000-1099)](#star-citizen-related-errors-ecl1000-1099)
- [Configuration Errors (ECL1100-1199)](#configuration-errors-ecl1100-1199)
- [File Operation Errors (ECL1200-1299)](#file-operation-errors-ecl1200-1299)
- [System Operation Errors (ECL1300-1399)](#system-operation-errors-ecl1300-1399)
- [UI/Browser Errors (ECL1400-1499)](#uibrowser-errors-ecl1400-1499)
- [Template Errors (ECL1500-1599)](#template-errors-ecl1500-1599)
- [XML Related Errors (ECL1600-1699)](#xml-related-errors-ecl1600-1699)
- [INI File Errors (ECL1700-1799)](#ini-file-errors-ecl1700-1799)

---

## Star Citizen Related Errors (ECL1000-1099)

### ECL1000: Star Citizen user folder not found
**Explanation**: The LIVE folder for Star Citizen was not found. Either the wrong folder was selected or the game hasn't been run yet.  
**Fix**: 
- Make sure to select the correct "LIVE" folder
- Run Star Citizen at least once to generate the folder structure

### ECL1001: Star Citizen folder not found
**Explanation**: The path entered for Star Citizen is incorrect.  
**Fix**: 
- Verify the path entered in the Star Citizen path entry
- Ensure the path points to the root Star Citizen installation directory

### ECL1002: VorpX executable not found
**Explanation**: The VorpX control executable was not found at the specified path.  
**Fix**:
- Check the path entered in the VorpX control entry
- Make sure to select "vorpcontroll.exe" specifically

### ECL1003: Star Citizen executable not found
**Explanation**: The Star Citizen executable is missing from the LIVE folder.  
**Fix**:
- Verify game files through the Star Citizen launcher
- Check that the path is correct

### ECL1004: Attributes file not found
**Explanation**: Similar to ECL1000 - the user folder or necessary files are missing.  
**Fix**: Same as ECL1000

### ECL1005: Administrator privileges required but not available
**Explanation**: The operation requires admin rights which weren't granted.  
**Fix**: 
- Run the application as Administrator
- Check your user account control settings

### ECL1006: Error during launch sequence
**Explanation**: An unspecified error occurred during launch.  
**Fix**: 
- Visit the Discord support channel for more specific help
- Check application logs for more details

### ECL1007: Critical error in launch operation
**Explanation**: A severe error occurred during launch.  
**Fix**: 
- Visit the Discord support channel
- Check if all prerequisites are installed

### ECL1008: Error during VR mode cleanup
**Explanation**: Issues occurred while cleaning up VR mode resources.  
**Fix**: 
- Visit Discord for support
- Try restarting your system

### ECL1009: Failed to add/remove DXGI hook
**Explanation**: Issues with the DXGI component.  
**Fix**: 
- Verify DXGI is available
- Check if your graphics drivers are up to date

---

## Configuration Errors (ECL1100-1199)

### ECL1100: Failed to load configuration
**Explanation**: The configuration file couldn't be loaded.  
**Fix**: 
- Check file permissions
- Verify config.json exists in the correct location

### ECL1101: Failed to save configuration
**Explanation**: The application couldn't save configuration changes.  
**Fix**: 
- Check application permissions
- Verify disk space is available

### ECL1102: Failed to update configuration
**Explanation**: Configuration updates failed.  
**Fix**: 
- Check both application and file permissions
- Verify the file isn't locked by another process

### ECL1150: Warning: Language file not found
**Explanation**: A requested language file is missing.  
**Fix**: 
- Redownload launcher files
- Verify the language code is correct

---

## File Operation Errors (ECL1200-1299)

### ECL1201: Error reading file
**Explanation**: Generic file reading error.  
**Fix**: 
- Check file path and permissions
- Verify file isn't corrupted

### ECL1202: Templates folder not found
**Explanation**: The templates directory is missing.  
**Fix**: 
- Redownload the launcher
- Verify installation integrity

### ECL1203: Template not found for preset lookup
**Explanation**: A specific template is missing.  
**Fix**: 
- Redownload launcher
- Check if config.json is corrupted

---

## System Operation Errors (ECL1300-1399)

### ECL1300: Failed to create backup of file
**Fix**: Check file permissions and disk space

### ECL1301: Failed to replace file
**Fix**: Verify file isn't in use and permissions are correct

### ECL1302: Failed to modify hosts file
**Fix**: Run as Administrator and check hosts file permissions

### ECL1303: Failed to launch process
**Fix**: Check if the target executable exists and is accessible

### ECL1304: Error while killing processes
**Fix**: Verify you have sufficient privileges

---

## UI/Browser Errors (ECL1400-1499)

### ECL1400: Failed to open URL
**Fix**: Check internet connection and default browser settings

### ECL1401: Error opening file browser
**Fix**: Verify system file browser is functioning

### ECL1402: Error opening folder browser
**Fix**: Check system permissions and folder existence

---

## Template Errors (ECL1500-1599)

### ECL1500: Template processing failed
**Fix**: Redownload the launcher to get fresh template files

---

## XML Related Errors (ECL1600-1699)

### ECL1600: Error updating XML file
**Fix**: Check XML file structure and permissions

### ECL1601: Failed to update XML file
**Fix**: Verify file isn't locked by another process

### ECL1602: Failed to update VR settings from XML
**Fix**: Check XML schema and application permissions

---

## INI File Errors (ECL1700-1799)

### ECL1700: Failed to read INI file
**Fix**: Verify file exists and is accessible

### ECL1701: Failed to update INI file
**Fix**: Check file permissions and disk space

### ECL1702: Failed to add item to INI list
**Fix**: Verify INI file structure is correct