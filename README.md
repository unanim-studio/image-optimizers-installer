# Image Optimizers Installer Addon for Jelastic

A Jelastic PaaS custom JPS (Jelastic Packaging Standard) manifest designed to install a comprehensive suite of image optimization tools system-wide.

Designed specifically for **AlmaLinux 9** based stacks (e.g., Apache/PHP 8.x environments).

## Features

* **Zero Coding Required:** Installs binaries system-wide.
* **Root Execution Bypass:** Bypasses Jelastic user terminal restrictions by executing the installation hook via native platform container provisioning with root privileges.
* **EPEL & CRB Automatic Configuration:** Automatically provisions the Extra Packages for Enterprise Linux (EPEL) repository and enables the Code Ready Builder (CRB) power-tools stream to pull down dependencies safely.

## Included Tools

| Utility | Binary Name | Target Image Formats | Package Source |
| :--- | :--- | :--- | :--- |
| **jpegoptim** | `jpegoptim` | JPEG / JPG | EPEL |
| **optipng** | `optipng` | PNG | BaseOS |
| **pngquant** | `pngquant` | PNG (Lossy compression) | EPEL |
| **gifsicle** | `gifsicle` | GIF | EPEL |
| **cwebp** | `cwebp` | WebP (via `libwebp-tools`) | AppStream |
| **avifenc** | `avifenc` | AVIF (via `libavif-tools`) | EPEL |

## Installation Guide

### Import into Jelastic

1. Log into your **Jelastic Dashboard**.
2. Click the **Import** button on the top menu bar.
3. Choose the **JPS** tab panel.
4. Paste the URL of the manifest: `https://raw.githubusercontent.com/unanim-studio/image-optimizers-installer/refs/heads/main/manifest.jps`
5. Click **Import**.
6. Select your target environment and application node group (e.g., `cp` or `apache2-php`).
7. Click **Install**.

### Verification

If you want to manually verify the installation path over SSH, run the following command inside your environment:

```bash
which jpegoptim optipng pngquant gifsicle cwebp avifenc
```

All paths should successfully return pointing to `/usr/bin/` paths.
