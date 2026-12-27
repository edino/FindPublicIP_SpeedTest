# FindPublicIP_SpeedTest

`find_public_ip_speedest.py` finds your public IP address and the network interface in use, runs an internet speed test through that interface,
and saves the result.

```bash
curl -sLo /tmp/find_public_ip_speedest.py https://raw.githubusercontent.com/edino/FindPublicIP_SpeedTest/main/find_public_ip_speedest.py
sudo python3 /tmp/find_public_ip_speedest.py
```

- Needs Linux with Python 3, `curl` and `ip`. `sudo` is only needed to save in `/var/`, the default folder; you can type another one.
- It asks whether to show the output, and where to save it.
- The result goes to `<interface>_<public ip>_<time>.speedtestcap`, and a log to `speedtest_log.txt` in the current folder.
- The test itself is `speedtest.py`, downloaded each time from [my copy of speedtest-cli](https://github.com/edino/speedtest-cli). It uses
  `--share`, so speedtest.net also makes a picture of the result with a public link.
- Both files hold your public IP address: think of that before you share them.

## License

GPL-3.0, see [LICENSE](LICENSE).
