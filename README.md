# Free Proxy List: tested HTTP, HTTPS, SOCKS4 and SOCKS5 proxies

[![Updated daily](https://img.shields.io/badge/updated-daily-brightgreen)](https://zeeproxy.com/free-proxy-list)
[![No API key](https://img.shields.io/badge/API-no%20key-blue)](https://zeeproxy.com/api-docs)

A free proxy list that is **actually tested**. Every proxy here passed a live test by the [ZeeProxy](https://zeeproxy.com/free-proxy-list) proxy monitor before it was published. The monitor checks connectivity, real exit country, response time, HTTPS support and anonymity. Dead, slow and unreliable proxies are removed automatically.

This repository is refreshed automatically by a GitHub Action after each test run.

## Lists

| File | Contents |
|---|---|
| [`proxies/all.txt`](proxies/all.txt) | All working proxies, best first (`IP:PORT`) |
| [`proxies/http.txt`](proxies/http.txt) | HTTP proxies |
| [`proxies/https.txt`](proxies/https.txt) | HTTP proxies that support HTTPS (CONNECT) |
| [`proxies/socks4.txt`](proxies/socks4.txt) | SOCKS4 proxies |
| [`proxies/socks5.txt`](proxies/socks5.txt) | SOCKS5 proxies |
| [`proxies/elite.txt`](proxies/elite.txt) | Elite (high-anonymity) proxies only |
| [`proxies/all.json`](proxies/all.json) | Full data: country, anonymity, latency, uptime, score |
| [`proxies/all.csv`](proxies/all.csv) | The same data as CSV |

Raw URL example:

```
https://raw.githubusercontent.com/paidtrickbyrizwan-sudo/free-proxy-list/main/proxies/socks5.txt
```

## Live API (fresher than this repo)

The same data is available from a free API with **no key**, plus filters for country, anonymity, speed and protocol:

```bash
curl "https://zeeproxy.com/api/proxies.php?protocol=socks5&country=US&format=txt"
```

Full documentation and code examples: **[zeeproxy.com/api-docs](https://zeeproxy.com/api-docs)**

## Use it

**Python**

```python
import random, requests

proxies = requests.get("https://raw.githubusercontent.com/paidtrickbyrizwan-sudo/free-proxy-list/main/proxies/https.txt", timeout=15).text.split()
proxy = "http://" + random.choice(proxies)
print(requests.get("https://zeeproxy.com/proxy-test?format=json",
                   proxies={"http": proxy, "https": proxy}, timeout=15).json()["ip"])
```

**proxychains**: append lines from `socks5.txt` to your `proxychains.conf` as `socks5 IP PORT`.

## Check a proxy

[zeeproxy.com/proxy-test](https://zeeproxy.com/proxy-test) shows the IP and headers a website sees and checks your browser for WebRTC leaks. Its JSON endpoint (`/proxy-test?format=json`) tells you a proxy's exit IP from a script.

## Statistics

How many public proxies actually work? See the live [free proxy statistics](https://zeeproxy.com/proxy-statistics). In a typical run only around 2% of the public proxies we test pass.

## Guides

- [What is a proxy server?](https://zeeproxy.com/blog/what-is-a-proxy-server)
- [SOCKS5 vs HTTP proxies](https://zeeproxy.com/blog/socks5-vs-http-proxy)
- [How to use a proxy with Python requests](https://zeeproxy.com/blog/python-requests-proxy)
- [Web scraping without getting blocked](https://zeeproxy.com/blog/web-scraping-without-getting-blocked)
- [All guides](https://zeeproxy.com/blog)

## Disclaimer

These are public proxies run by unknown third parties. Use them for testing and public data, over HTTPS, and never for logins or personal data. Read [free vs paid proxies](https://zeeproxy.com/blog/free-vs-paid-proxies) before relying on them. Need reliable capacity? See [ZeeProxy plans](https://zeeproxy.com/pricing).
