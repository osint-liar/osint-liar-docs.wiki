# How to Install OSINT LIAR

OSINT LIAR (Open Source Intelligence Local Internet Archive) is a powerful tool designed to assist in gathering and analyzing open-source intelligence. This guide will walk you through installing the program on a Debian-based system using the provided `.deb` package.

## Requirements

Before installing OSINT LIAR, ensure the following prerequisites are met:

- **Operating System:** Debian-based Linux distribution (e.g., Ubuntu, Debian).
- **.NET Framework:** Version 8.0 or higher.

---

## Step-by-Step Installation Guide

### Step 1: Download the `.deb` Package

Download the installation package from the official repository or the release page:

https://drive.google.com/drive/folders/1U4EdhaZFFBcUdFiOmCwQUQsR3gOG3GwB?usp=sharing

### Step 2: Check for .NET Framework

Before proceeding with the installation, ensure that the required .NET runtime is installed:

```bash
dotnet --version
```

If this command does not return a version or an error appears, the .NET runtime is not installed.

### Step 3: Install the .NET Runtime (if necessary)

1. **Add the Microsoft Package Repository**:
```bash
wget https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
   ```

2. **Install the .NET Runtime**:
```bash
sudo apt-get update && sudo apt-get install -y dotnet-runtime-8.0
```
For more information about installing the dotnet runtime go to [Microsoft's Site](https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian?tabs=dotnet8)

3. **Verify the Installation**:

   ```bash
   dotnet --version
   ```

   Ensure the output shows the installed version (e.g., `8.0.x`).

### Step 4: Install OSINT LIAR

Once the .NET runtime is installed, proceed with installing the `.deb` package:

```bash
sudo dpkg -i Lia.Cli.1.7.0.0.linux-x64.deb
```

### Step 5: Resolve Any Missing Dependencies

If you encounter dependency errors during the installation, run the following command:

```bash
sudo apt --fix-broken install
```

Then, re-run the installation command:

```bash
sudo dpkg -i Lia.Cli.1.7.0.0.linux-x64.deb
```

---

## Step 6: Verify Installation

To confirm the installation was successful, run:

```bash
Lia.Cli --version
```

This should display the installed version of OSINT LIAR.

---

## Troubleshooting

### Error: `.NET runtime is not installed or found`

- Ensure you have followed Step 3 to install the .NET runtime.
- Check the version compatibility by running:

  ```bash
  dotnet --version
  ```

  If the version is below `8.0`, update the runtime by following the instructions in Step 3.

### Error: `Unresolved Dependencies`

- Use the following command to automatically resolve dependencies:

  ```bash
  sudo apt --fix-broken install
  ```

- Re-run the installation command for the `.deb` package.

---

## Additional Resources

- [OSINT LIAR Documentation](https://github.com/osint-liar/osint-liar-docs/wiki)
- [Microsoft .NET Runtime Installation Guide](https://learn.microsoft.com/en-us/dotnet/core/install/linux)

By following these steps, you should have OSINT LIAR successfully installed and ready for use.

You can start the program up by entering:
```bash
Lia.Cli -u
```

