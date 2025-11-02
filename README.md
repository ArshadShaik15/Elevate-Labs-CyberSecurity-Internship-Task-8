# Elevate-Labs-CyberSecurity-Internship-Task-8<br>

<br>

### Task 8 : Working With VPNs<br>
<br>

### 🎯 Objective:<br>

To understand the role of Virtual Private Networks (VPNs) in protecting privacy and securing communication through hands-on practice and a detailed analysis.<br>
<br>
<br>

### 💻 Lab Setup:<br>

<p align="left"><strong>VPN Client:</strong>  Proton VPN Free Tier (or a similar free, reputable service)<br>
<p align="left"><strong>Verification Tool:</strong>  whatismyipaddress.com<br>
<p align="left"><strong>Speed Test Tool:</strong>  Speedtest by Ookla<br>
<br>
<br>
  
### Step 1: Initial Baseline (Pre-VPN)<br>

<br>  <img width="1275" height="627" alt="Screenshot 2025-11-02 183943" src="https://github.com/user-attachments/assets/76cd95e9-1c66-4865-811d-0ab4629e0e4c" />  <br>
<br>
<p align="left">• <strong>Network Status Check:</strong> Navigated to <strong>"whatismyipaddress.com"</strong> to establish a baseline.</p>
<p align="left">• <strong>Data Recorded:</strong> The <strong>Original Public IP Address</strong>, <strong>City/Region</strong>, and <strong>ISP Name</strong> were recorded for internal analysis.</p>
<br>

### **Step 2: VPN Installation And Connection**<br>

<br>  <img width="1277" height="791" alt="Screenshot 2025-11-02 184459" src="https://github.com/user-attachments/assets/08d73da6-48f9-445b-88eb-6b5f541c46ca" />  <br>
<br>
<p align="left">• <strong>Client Installation:</strong> Downloaded and installed the <strong>Proton VPN</strong> free version.</p>
<p align="left">• <strong>Server Connection:</strong> Connected to the <strong>Amsterdam</strong> server location offered by the free tier.</p><br>
<br>  <img width="1275" height="778" alt="Screenshot 2025-11-02 184136" src="https://github.com/user-attachments/assets/c00faecb-443b-40d3-8698-b297e28fc9c5" />  <br>
<br>

<p align="left">• <strong>Verification:</strong> Navigated back to <strong>"whatismyipaddress.com"</strong>. The displayed IP address and approximate location immediately changed from the baseline.</p>
<br>

### Step 3: Network Speed Comparison And Analysis<br>
<br>
To quantify the impact of the VPN's encryption and routing, a speed test was performed before and after connecting to the Amsterdam server.<br>

<br>  <img width="1274" height="678" alt="Screenshot 2025-11-02 184348" src="https://github.com/user-attachments/assets/04c7fcee-2296-434b-ba85-f46a8599beb5" />  <br>
<br>  <img width="1276" height="596" alt="Screenshot 2025-11-02 184247" src="https://github.com/user-attachments/assets/2fb91f55-760d-4052-ba23-1ecc521c6d4e" />  <br>
<br>

<p align="left">The Download speed saw an expected decrease (-46.0%) due to the overhead of data encryption/decryption and the increased geographic distance to the Amsterdam server. However, the Upload speed experienced an unexpected increase (+40.3%). This improvement strongly suggests that the **VPN successfully bypassed potential bandwidth throttling** being imposed by the local ISP, demonstrating a key functional benefit of the VPN in certain network conditions.</p><br>

| Connection Status | Server Location | Download Speed (Mbps) | Upload Speed (Mbps) |
| :--- | :--- | :--- | :--- |
| **Baseline (No VPN)** | Local ISP (Jio) | 4.11 | 6.25 |
| **Connected to VPN** | Amsterdam | 2.22 | 8.77 |
| **Performance Change** | N/A | **-46.0%** (Decrease) | **+40.3%** (Increase) |
<br>
<br>
<br>

### VPN Summary:<br>
<br>

| Category | Benefits (Pros) | Limitations (Cons) |
| :--- | :--- | :--- |
| **Security & Privacy** | Encrypts all data traffic, protecting it from Man-in-the-Middle attacks and ISP monitoring (especially on public Wi-Fi). Masks the user's real IP address and geographic location. | Does not guarantee **complete anonymity**; user activity can still be tracked via cookies, browser fingerprinting, or voluntary logins. |
| **Performance & Access** | Helps prevent **bandwidth throttling** by hiding the type of activity from the ISP. Allows users to bypass **geo-restrictions** and access region-locked content. | Can significantly **slow down** connection speeds due to encryption overhead and routing through a remote server. Some online services actively detect and block VPN connections. |
| **Trust** | Essential for secure **remote access** to corporate networks. | Free/unreliable VPNs may have weak security, sell user data, or retain damaging activity logs, requiring a high degree of trust in the provider. |
<br>
<br>
<br>

### Conclusion:<br>

<p align="left">This assignment successfully demonstrated the critical role of a Virtual Private Network (VPN) as a foundational tool for data confidentiality and digital privacy. Through the hands-on setup, i established an encrypted tunnel that successfully masked the user's personal Public IP address, thereby achieving immediate geographical and network anonymity. The performance analysis revealed the typical trade-off of encryption overhead, resulting in a 46% drop in download speed. However, the counter-intuitive 40% increase in upload speed served as crucial mitigation evidence, suggesting the VPN effectively bypassed potential ISP bandwidth throttling, showcasing a real-world cybersecurity benefit beyond basic IP masking. In conclusion, the VPN provides an essential layer of security by mitigating risks associated with public networks and ISP surveillance, while the documentation process itself reinforced the necessity of adopting professional cybersecurity practices, such as redacting sensitive IP information, to maintain a rigorous standard of digital hygiene.</p>
