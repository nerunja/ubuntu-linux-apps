# Terminal-Based Browsers for Ubuntu

## Issue: "Browser Not Supported" Error

Modern websites often check the User-Agent string or require JavaScript. Here are solutions:

---

## 1. Change User-Agent String

### For w3m:

```bash
w3m -o user_agent="Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" https://example.com
```

Or set it permanently in `~/.w3m/config`:

```
user_agent Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36
```

### For Lynx:

```bash
lynx -useragent="Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" https://example.com
```

Or set in `/etc/lynx/lynx.cfg` or `~/.lynxrc`:

```
HTTP_PROTOCOL:Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36
```

---

## 2. Try Browsh (Modern Headless Browser)

Browsh uses Firefox in headless mode, so it supports JavaScript and modern web standards:

```bash
# Install Firefox first if not installed
sudo apt install firefox

# Install Browsh
wget https://github.com/browsh-org/browsh/releases/download/v1.8.0/browsh_1.8.0_linux_amd64.deb
sudo dpkg -i browsh_1.8.0_linux_amd64.deb

# Run
browsh https://example.com
```

---

## 3. Use Carbonyl (Chromium-based)

A newer option that uses Chromium in the terminal:

```bash
# Download from GitHub releases
wget https://github.com/fathyb/carbonyl/releases/download/v0.0.3/carbonyl.linux-amd64.zip
unzip carbonyl.linux-amd64.zip
chmod +x carbonyl
./carbonyl https://example.com
```

---

## 4. Use curl/wget with Headers

If you just need to fetch/read content:

```bash
curl -A "Mozilla/5.0 (X11; Linux x86_64) Chrome/120.0.0.0" https://example.com | lynx -stdin
```

---

## 5. Use links2 in Graphics Mode

```bash
sudo apt install links2
links2 -g https://example.com
```

---

## Best Terminal Browsers for Pure Text Browsing

### 1. Lynx

```bash
sudo apt install lynx
```

- The oldest and most stable text browser (since 1992)
- Simple, straightforward interface
- Excellent for basic browsing and reading documentation
- Good keyboard navigation
- Usage: `lynx https://example.com`

### 2. w3m

```bash
sudo apt install w3m
```

- Very popular and feature-rich
- Supports tables and frames better than Lynx
- Can display images in terminal (with w3m-img package)
- Tab support
- Can be used as a pager
- Usage: `w3m https://example.com`

### 3. Links2

```bash
sudo apt install links2
```

- Improved version of the original Links browser
- Better rendering than Lynx
- Supports both text and graphical modes
- Pull-down menus (press Esc)
- Good JavaScript support (limited)
- Usage: `links2 https://example.com`

### 4. ELinks

```bash
sudo apt install elinks
```

- Enhanced/Extended Links (fork of Links)
- Advanced features: tabs, bookmarks, history
- Highly configurable
- Protocol support: HTTP, FTP, BitTorrent
- Usage: `elinks https://example.com`

### 5. Browsh

```bash
# Requires manual installation
wget https://github.com/browsh-org/browsh/releases/download/v1.8.0/browsh_1.8.0_linux_amd64.deb
sudo dpkg -i browsh_1.8.0_linux_amd64.deb
```

- Modern headless browser (uses Firefox)
- Better rendering of modern websites
- Shows a "graphical" representation in text
- Heavy on resources
- Usage: `browsh`

---

## Quick Comparison

| Browser | Best For |
|---------|----------|
| Lynx | Simplest/Lightest |
| Browsh | Modern sites |
| ELinks | Most features |
| w3m | Feature balance |
| Links2 | Best rendering |

---

## Common Keybindings

Most terminal browsers share similar keybindings:

- `↑/↓` - Navigate links
- `←/→` - Back/Forward
- `g` - Go to URL
- `q` - Quit
- `/` - Search on page

---

## Recommendations

- **For pure text browsing**: w3m or elinks
- **For modern websites**: Browsh or Carbonyl
- **For documentation**: Lynx or w3m
- **For maximum compatibility**: Change User-Agent string

---

**Last Updated**: November 2025
