# touchx

🛠️ A CLI tool to instantly create named files with the correct extension — just pass your words and a language.

---

## Usage

```bash
touchx <word1> [word2 ...] <language>
```

### Examples

```bash
touchx hello world python        # → hello_world.py
touchx api service typescript     # → api_service.ts
touchx main c                     # → main.c
touchx read me markdown           # → read_me.md
touchx index html                 # → index.html
```

---

## Supported Languages

| Language | Alias | Extension |
|---|---|---|
| python | py | `.py` |
| javascript | js | `.js` |
| typescript | ts | `.ts` |
| java | — | `.java` |
| kotlin | kt | `.kt` |
| c | — | `.c` |
| cpp / c++ | — | `.cpp` |
| csharp | cs | `.cs` |
| go | — | `.go` |
| rust | rs | `.rs` |
| ruby | rb | `.rb` |
| php | — | `.php` |
| swift | — | `.swift` |
| bash / shell | sh | `.sh` |
| powershell | ps1 | `.ps1` |
| sql | — | `.sql` |
| html | — | `.html` |
| css | — | `.css` |
| json | — | `.json` |
| yaml | yml | `.yaml` |
| markdown | md | `.md` |
| ... and more | | |

Run `touchx --help` to see the full list.

---

## Installation

### Linux / macOS — Add as a global command

**1. Clone the repo**
```bash
git clone https://github.com/your-username/touchx.git
cd touchx
```

**2. Make the script executable**
```bash
chmod +x touchx
```

**3. Move it to your PATH**
```bash
sudo mv touchx /usr/local/bin/
```

**4. Done — use it anywhere**
```bash
touchx hello world python
```

---

### Linux / macOS — Add as an alias instead

If you prefer not to move files, add an alias to your shell config:

**Bash** → edit `~/.bashrc`
```bash
alias touchx="python3 /path/to/touchx"
```

**Zsh** → edit `~/.zshrc`
```bash
alias touchx="python3 /path/to/touchx"
```

Then reload your shell:
```bash
source ~/.bashrc   # or source ~/.zshrc
```

---

### Windows — Add as an alias in PowerShell

**1. Open your PowerShell profile**
```powershell
notepad $PROFILE
```

**2. Add this line** (update the path to where you cloned the repo)
```powershell
function touchx { python "C:\path\to\touchx" @args }
```

**3. Reload the profile**
```powershell
. $PROFILE
```

**4. Done — use it anywhere**
```powershell
touchx hello world python
```

---

## License

MIT
