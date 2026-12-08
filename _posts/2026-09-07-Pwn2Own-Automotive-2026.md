---
title: "Pwn2Own Automotive 2026 Results - BoB::Takedown"
date: 2026-09-07 22:50:00 +0900
categories: [Pwn2Own]
tags: [Pwn2Own, Automotive, ZDI, EV Charger, Phoenix Contact, Grizzl-E]
pin: true
---

<style>
  .p2o-board { overflow-x: auto; margin: 1rem 0 1.5rem; }
  .p2o-table { width: 100%; border-collapse: separate; border-spacing: 0; font-size: 0.92rem; }
  .p2o-table thead th {
    text-align: left; font-weight: 600; font-size: 0.72rem; text-transform: uppercase;
    letter-spacing: 0.05em; color: var(--text-muted-color, #8a8a8a);
    padding: 0.5rem 0.9rem; border-bottom: 1px solid var(--main-border-color, #e6e6e6); white-space: nowrap;
  }
  .p2o-table tbody td { padding: 0.7rem 0.9rem; border-bottom: 1px solid var(--main-border-color, #eee); }
  .p2o-table tbody tr:last-child td { border-bottom: none; }
  .p2o-table .prize { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-weight: 700; white-space: nowrap; }
  .p2o-badge {
    display: inline-block; padding: 0.15rem 0.5rem; border-radius: 6px; font-size: 0.7rem; font-weight: 700;
    background: rgba(34, 197, 94, 0.18); color: #22c55e; white-space: nowrap;
  }
  .p2o-stats { display: flex; flex-wrap: wrap; gap: 0.75rem; margin: 1rem 0 0.5rem; }
  .p2o-stat {
    flex: 1 1 140px; padding: 0.8rem 1rem; border-radius: 10px;
    border: 1px solid var(--main-border-color, #e6e6e6);
  }
  .p2o-stat .num { font-size: 1.5rem; font-weight: 700; color: #7dd3fc; line-height: 1.2; }
  .p2o-stat .label { font-size: 0.75rem; color: var(--text-muted-color, #8a8a8a); text-transform: uppercase; letter-spacing: 0.05em; }
</style>

## Results

At **Pwn2Own Automotive 2026**, our team **BoB::Takedown** successfully exploited two EV chargers.

<div class="p2o-stats" markdown="0">
  <div class="p2o-stat"><div class="num">$21,750</div><div class="label">Total Prize</div></div>
  <div class="p2o-stat"><div class="num">2 / 2</div><div class="label">Successful Targets</div></div>
  <div class="p2o-stat"><div class="num">5.75</div><div class="label">Master of Pwn Points</div></div>
</div>

<div class="p2o-board" markdown="0">
<table class="p2o-table">
  <thead>
    <tr><th>Target</th><th>Result</th><th>Prize</th><th>Points</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Grizzl-E Smart 40A</td>
      <td><span class="p2o-badge">SUCCESS</span> 2 bugs (1 collision)</td>
      <td class="prize">$15,000</td>
      <td>3</td>
    </tr>
    <tr>
      <td>Phoenix Contact CHARX SEC-3150</td>
      <td><span class="p2o-badge">SUCCESS</span> 3 bugs (2 collisions)</td>
      <td class="prize">$6,750</td>
      <td>2.75</td>
    </tr>
  </tbody>
</table>
</div>


The rest of this post walks through our CHARX SEC-3150 entry.

## Target Overview
- Vendor: Phoenix Contact
- Model: CHARX SEC-3150
- Firmware Version: V1.8.0
- Local Modbus Version: pymodbus / 3.6.9
- Initial Privilege: Unauthenticated
- Impact: Remote Code Execution

## Brief
The vulnerability allows an unauthenticated attacker to achieve command injection, leading to remote code execution.

## Trigger Sequence
### 1. Unauthenticated Remote Shutdown of EV Charger via Modbus Register
Initially, the following ports are exposed to unauthenticated users:
```md
22: SSH
80/443: HTTP/HTTPS
502: Modbus
1883: MQTT
5353: mDNS
```
Among these services, we focused on the Modbus protocol.
![modbus_reboot](/assets/img/pwn2own/Auto_2026/modbus.png)  
According to the manual, writing to register 165 can restart the CHARX controller.  
This allows an unauthenticated user to remotely reboot the CHARX controller.


### 2. Configuration Injection During the EV Charger Shutdown Window
We then accidentally discovered a logic bug in the shutdown sequence.
![firewall](/assets/img/pwn2own/Auto_2026/firewall.png){: style="max-width: 80%; display: block; margin: 10px auto; margin-bottom: 25px;" }  
As shown above, the firewall shuts down before the `charx-system-config-manager` process.  
As a result, additional ports including port `5001` are temporarily exposed during the shutdown process.  
During this time window, we can add additional ports to the `incoming` field in `/data/charx-system-config-manager/system-user-configuration.ini`.
![firewall_bypass](/assets/img/pwn2own/Auto_2026/firewall_bypass.png){: style="max-width: 70%; display: block; margin: 10px auto; margin-bottom: 25px;" }  


### 3. Final-Stage Code Execution [REDACTED]
The final stage was not disclosed, so we did not receive credit for this vulnerability.    
Although we did not use it in our final exploit chain, we found a similar vulnerability. 
- OS Command Injection via CellularNetwork.idledisconnect

Special characters can be injected into the `/import` endpoint on port 5001, targeting the `CellularNetwork/idledisconnect` field in `configuration.ini`.  
Therefore, the following shows an example of the insertion and its result.  

![special_character_inject](/assets/img/pwn2own/Auto_2026/special_character_inject.png){: style="max-width: 80%; display: block; margin: 10px auto;" }

The `PPP` component allows a shell command to be specified through its `connect` option.
![ppp](assets/img/pwn2own/Auto_2026/ppp.png){: style="max-width: 70%; display: block; margin: 10px auto;" }

After the reboot, the reverse shell is triggered if `CellularNetwork` is enabled. If it is disabled, we can enable it while modifying the configuration through port `5001`.

## Exploit

<video controls autoplay loop muted playsinline width="100%" style="display: block; margin: 15px auto;">
  <source src="{{ '/assets/img/pwn2own/Auto_2026/exploit.mp4' | relative_url }}" type="video/mp4">
  브라우저가 비디오 태그를 지원하지 않습니다.
</video>