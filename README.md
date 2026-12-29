<picture>
  <source media="(prefers-color-scheme: light)" srcset="images/banner-light.webp">
  <img src="images/banner-dark.webp" width="100%" alt="Rickey Cornett. Cloud network engineer and Navy veteran. Network tools, mobile apps and the occasional game.">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/rickey-cornett-0054b51a8/"><img src="images/button-linkedin.webp" height="40" alt="LinkedIn"></a>
  &nbsp;
  <a href="https://budgetark.app"><img src="images/button-budgetark.webp" height="40" alt="budgetark.app"></a>
</p>

<h2><picture><source media="(prefers-color-scheme: light)" srcset="images/heading-route-light.webp"><img src="images/heading-route-dark.webp" height="34" alt="The route"></picture></h2>

<img src="images/mark-trophy.svg" width="16" alt="Done:"> &nbsp;**Navy veteran**

<img src="images/mark-trophy.svg" width="16" alt="Done:"> &nbsp;**5+ years** building and automating large-scale, multi-vendor networks, from DoD global edge networks to healthcare, finance and semiconductor environments

<img src="images/mark-trophy.svg" width="16" alt="Earned:"> &nbsp;**CCNA**, **CompTIA Security+ CE** and **AWS Solutions Architect Associate**

<img src="images/mark-arrow.svg" width="16" alt="In progress:"> &nbsp;**Now: Cloud Network Engineer.** Studying for CCNP Security, taking the **Boot.dev backend course in Go**, and working on a B.S. in Computer Science at WGU, expected Spring 2028

<img src="images/mark-next.svg" width="16" alt="Next:"> &nbsp;**Next hop:** a role as a DevOps engineer, software engineer or network automation engineer

<h2><picture><source media="(prefers-color-scheme: light)" srcset="images/heading-projects-light.webp"><img src="images/heading-projects-dark.webp" height="34" alt="What I'm building"></picture></h2>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <br>
      <a href="https://github.com/RickeyNet/Plexus"><img src="images/logo-plexus.webp" width="110" alt="Plexus logo"></a>
      <h3><a href="https://github.com/RickeyNet/Plexus">Plexus</a></h3>
      <p><b>A self-hosted web app for running a network.</b> It keeps an inventory of your devices, draws how they connect, watches their health, and backs up and changes their configuration. Its path trace follows a flow hop by hop through routes, firewall rules and NAT.</p>
      <p><code>FastAPI</code> <code>React</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Docker Compose</code></p>
      <a href="https://github.com/RickeyNet/Plexus"><img src="images/button-repo.webp" height="36" alt="View the Plexus repo"></a>
      <br><br>
    </td>
    <td width="50%" align="center" valign="top">
      <br>
      <a href="https://github.com/RickeyNet/BudgetArk"><img src="images/logo-budgetark.webp" width="110" alt="BudgetArk logo"></a>
      <h3><a href="https://github.com/RickeyNet/BudgetArk">BudgetArk</a></h3>
      <p><b>A private budgeting app with hundreds of users across iPhone and Android.</b> Budgets, debt payoff plans and net worth, with no account and all your data kept on your device. Get it in the <a href="https://apps.apple.com/us/app/budgetark/id6760246006">App Store</a> or on <a href="https://play.google.com/store/apps/details?id=com.budgetark.app">Google Play</a>.</p>
      <p><code>React Native</code> <code>Expo</code> <code>TypeScript</code> <code>GitHub Actions</code> <code>EAS</code></p>
      <a href="https://github.com/RickeyNet/BudgetArk"><img src="images/button-repo.webp" height="36" alt="View the BudgetArk repo"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <br>
      <a href="https://github.com/RickeyNet/FirewallMigrationTool"><img src="images/logo-fmt.webp" width="110" alt="Firewall Migration Tool logo"></a>
      <h3><a href="https://github.com/RickeyNet/FirewallMigrationTool">Firewall Migration Tool</a></h3>
      <p><b>Moves firewalls from one vendor to another.</b> FortiGate to and from Cisco FTD and Palo Alto PAN-OS, and Cisco ASA to Palo Alto.</p>
      <div align="left">
        <ul>
          <li><b>Converts</b> addresses, services, groups, interfaces, zones, static routes and policies</li>
          <li><b>Imports</b> the result into Cisco FTD or Palo Alto (beta) through their APIs, and can roll it back</li>
          <li><b>Fits new hardware:</b> maps ports, grows port channels and bridge groups, and fixes VLAN ID conflicts</li>
          <li><b>Sets up SNMPv3</b> on Cisco FTD through the API</li>
        </ul>
      </div>
      <p><code>Python</code> <code>Tkinter</code> <code>PyYAML</code> <code>REST and XML APIs</code></p>
      <a href="https://github.com/RickeyNet/FirewallMigrationTool"><img src="images/button-repo.webp" height="36" alt="View the Firewall Migration Tool repo"></a>
      <br><br>
    </td>
    <td width="50%" align="center" valign="top">
      <br>
      <a href="https://github.com/RickeyNet/NetForge"><img src="images/logo-netforge.webp" width="110" alt="NetForge logo"></a>
      <h3><a href="https://github.com/RickeyNet/NetForge">NetForge</a></h3>
      <p><b>Takes new Cisco switches and firewalls from the box to configured.</b></p>
      <div align="left">
        <ul>
          <li><b>Catalyst switches:</b> builds complete Layer 2 and Layer 3 configurations from presets, then pushes them over the console cable with pySerial</li>
          <li><b>New Cisco FTD firewalls:</b> runs the whole first-boot setup over the console, from the password to the management address</li>
          <li><b>FTD firmware:</b> uploads the image and starts the upgrade through the API</li>
          <li><b>Ready to ship:</b> registers the FTD with its FMC, sets up the management interface and saves a copy of the configuration</li>
        </ul>
      </div>
      <p><code>Python</code> <code>Tkinter</code> <code>Jinja2</code> <code>pySerial</code> <code>FDM REST API</code></p>
      <a href="https://github.com/RickeyNet/NetForge"><img src="images/button-repo.webp" height="36" alt="View the NetForge repo"></a>
      <br><br>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <br>
      <a href="https://github.com/RickeyNet/Canopy"><img src="images/logo-canopy.webp" width="110" alt="Canopy logo"></a>
      <h3><a href="https://github.com/RickeyNet/Canopy">Canopy</a></h3>
      <p><b>Turns studying for IT certifications, coding courses and a degree into a game.</b> Log your study time, earn XP, keep a streak and see what to study next, with a skill tree, practice tests and a focus timer. It runs on Windows, macOS and Linux.</p>
      <p><code>Tauri 2</code> <code>React 19</code> <code>TypeScript</code> <code>Rust</code></p>
      <a href="https://github.com/RickeyNet/Canopy"><img src="images/button-repo.webp" height="36" alt="View the Canopy repo"></a>
      <br><br>
    </td>
  </tr>
</table>

<h2><picture><source media="(prefers-color-scheme: light)" srcset="images/heading-also-light.webp"><img src="images/heading-also-dark.webp" height="34" alt="Also built"></picture></h2>

- **[Horde Survival](https://rickeynet.github.io/horde-survival-support/support.html):** a mobile arcade game where you hold a bridge against waves of zombies, built with React Native and Skia. The code is private.
- **[Oh My Posh setup script](https://github.com/RickeyNet/ohmyposh):** a PowerShell script that sets up Oh My Posh on Windows, with a custom theme and a Nerd Font.
- **[CiscoSwitch](https://github.com/RickeyNet/CiscoSwitch):** Netmiko scripts for Catalyst IOS-XE and Nexus NX-OS.
- **[CiscoConfigDocs](https://github.com/RickeyNet/CiscoConfigDocs):** reference documentation for setting up Cisco devices.
- **[MD5-HashChecker](https://github.com/RickeyNet/MD5-HashChecker):** a PowerShell script that lists the MD5 hash of every file in a folder.

<h2><picture><source media="(prefers-color-scheme: light)" srcset="images/heading-skills-light.webp"><img src="images/heading-skills-dark.webp" height="34" alt="What I work with"></picture></h2>

| | |
|---|---|
| **Automation and scripting** | Python, Ansible, Terraform, AWS CloudFormation, PowerShell, REST APIs, Jinja2, Netmiko, Nornir |
| **Network engineering** | BGP, OSPF, EIGRP, VLANs, QoS, high availability design, Spanning Tree, data center networking |
| **Security and firewalls** | Palo Alto / Panorama, Fortinet FortiManager / FortiGate, Cisco FMC / FTD / ASA, Cisco ISE, Zero Trust, SonicWall, OPNsense |
| **Platforms and tools** | Cisco Catalyst / Nexus, Cisco Catalyst Center, SolarWinds NPM / NCM, IOS-XE, NX-OS, AWS (VPC, EC2, NLB/ALB, Site-to-Site VPN) |
| **Going deeper into** | nornir, napalm, pyATS |

<sub>Banner painting: Worthington Whittredge, "The Brook in the Woods" (dark), or Albert Bierstadt, "Merced River, Yosemite Valley" (light). The Metropolitan Museum of Art, public domain.</sub>
