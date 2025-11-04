# SSH Log Analyzer (Bash)

A lightweight Bash tool to analyze SSH authentication logs — detect brute-force attempts, summarize login statistics, and export CSV reports.

---

## Features

* Parses `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL/CentOS)
* Counts totals for **Failed**, **Invalid**, and **Accepted** logins
* Shows **Top-N attacking IPs** and **usernames**
* Lists **most frequently accepted users**
* Optional **CSV export** for data analysis
* No dependencies beyond standard GNU tools (`awk`, `grep`, `sort`, `uniq`, `column`)
* Color output (auto-disabled with `--no-color` or non-TTY)

---

## Usage

```bash
./ssh-log-analyzer.sh [OPTIONS]
```

### Options

| Option         | Description                                                                      |
| :------------- | :------------------------------------------------------------------------------- |
| `--file PATH`  | Path to auth log (default auto-detects `/var/log/auth.log` or `/var/log/secure`) |
| `--top N`      | Show top N entries (default: 10)                                                 |
| `--export DIR` | Export CSV reports to this directory                                             |
| `--no-color`   | Disable colored output                                                           |
| `--help`       | Show usage info                                                                  |
---

## Requirements

* Bash **4+**
* Tools: `grep`, `awk`, `sort`, `uniq`, `head`, `column` (optional)
* Read access to system auth logs or a sample log file

---

## License

MIT License — feel free to fork, modify, and reuse.

