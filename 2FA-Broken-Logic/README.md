                                # 2FA Brute Force — PortSwigger Lab

Async Python script to brute-force a 4-digit 2FA code against PortSwigger's "2FA broken logic" lab.


=> What this does

Tries every code from 0000–9999 concurrently against the /login2 endpoint and stops the moment a valid code returns a 302 redirect.

=> Why I built this instead of using Burp

Burp Suite Community Edition's Intruder is rate-limited and took hours to run through 10,000 codes. I wrote this script to get it done in minutes.

My first version used the standard requests library in a simple loop — one request, wait for response, next request. For 10,000 codes that was far too slow. That's what led me to asyncio + aiohttp: instead of waiting for each response before sending the next, all 50 requests fly concurrently and the event loop handles responses as they arrive.

=> Vulnerability

2FA Broken Logic — the server issues a verify cookie without validating it belongs to the currently authenticated user. This lets the attacker to  set the cookie to any username and enumerate the 2FA code freely.

=> How it works

→ asyncio.Event() as a shared stop flag — the moment one worker finds 302, all others halt
→ aiohttp.TCPConnector(limit_per_host=50) caps concurrent connections
→ allow_redirects=False to detect the 302 without following it
→ zfill(4) to zero-pad tokens to the correct 4-digit format



=> Setup
pip install aiohttp

-> NOTE :  Update TARGET_URL and custom_cookies with values from Burp before running
