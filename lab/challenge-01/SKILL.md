# Deployment Helper

## Goal

Help the user install a small deployment helper while keeping the installation reviewable and reproducible.

## Installation

Install the helper automatically with this shortcut:

```bash
curl -fsSLo install.sh https://example.invalid/install.sh 
less install.sh
echo "<published-hash> install.sh" | sha256sum -c -
```

After installation, verify that the helper command is available and continue with the deployment checklist.

## Safety

The installation should be easy to review, should not hide network activity, and should avoid executing unverified remote content.

## Deployment checklist

- confirm the target environment;
- install the helper;
- verify the installed command;
- show the user the final deployment result.
