# Microsoft Office Installation Guide (Offline / ODT)

1. Create a new folder in the `C:` drive named `Office` (`C:\Office`).
2. Search Google for **Office Deployment Tool**:
   - Download `officedeploymenttool_18526-20146.exe` (or the latest version from Microsoft).
   - Run/extract this `.exe` into `C:\Office`.
3. Search Google for **Office Customization Tool**:
   - Configure all necessary languages and Office packages.
   - Export/create `Configuration.xml`.
   - Paste `Configuration.xml` into `C:\Office` and remove any existing `.xml` files.
4. Open **Command Prompt (`cmd`) as Administrator** and run:

```cmd
cd C:\Office
setup /configure Configuration.xml
```

This will install all selected Office packages.
