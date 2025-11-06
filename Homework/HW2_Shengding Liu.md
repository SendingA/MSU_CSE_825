# Homework Assignment #2 Solutions

**Name:**  Shengding Liu
**ID:** 181595928  

---

## Problem 1: True/False Questions

1. **True** — A denial-of-service (DoS) attack indeed attempts to compromise availability by hindering or blocking a service.  
2. **True** — The best defense against participating in a DDoS attack is to prevent systems from being compromised.  
3. **False** — Reflector and amplifier attacks use innocent third-party servers (e.g., DNS, NTP), not compromised systems.  
4. **True** — DKIM has been widely adopted by major email and Internet service providers.  
5. **False** — SMTP is mainly used between MTAs. MUA to MSA typically uses submission protocols; strictly speaking, MUA–MSA can use SMTP, but textbooks often treat this as false.  
6. **True** — Most browsers and servers support SSL/TLS.  
7. **False** — HTTPS is HTTP over TLS, not DTLS.  
8. **False** — IPSec tunnel mode protects the entire IP packet (header + payload). Transport mode protects only the payload.  
9. **True** — The recipient verifies an email signature using DSS with the sender’s public key.  

**Answers:** T, T, F, T, F, T, F, F, T  

---

## Problem 2: Multiple Choice Questions

1. **A. Analyzer** — Responsible for determining if an intrusion has occurred.  
2. **B. MIME** — Defines content formats for multimedia email.  
3. **C. Enveloped data** — Contains encrypted content and session keys.  
4. **D. Clear-signed data** — Only the signature is Base64 encoded.  
5. **A. Digital signature** — Digest encrypted with DSS private key.  
6. **A. MDA** — Transfers the message from MHS to MS.  
7. **D. Handshake protocol** — The most complex part of TLS.  
8. **C. CipherSuite** — Contains supported algorithm combinations.  
9. **B. Tunnel** — ESP supports transport and tunnel modes.  

**Answers:** A, B, C, D, A, A, D, C, B  

---

## Problem 3: Short Answer Questions

1. **DAC vs. MAC**:  
   - DAC (Discretionary Access Control): Access rights are decided by the resource owner.  
   - MAC (Mandatory Access Control): Enforced by system-wide policies, not user choice.  

2. **DoS attack**:  
   A DoS attack aims to exhaust resources or disrupt services, making them unavailable to legitimate users.  

3. **SIP-based DoS against 911**:  
   Attackers can exploit SIP-based voice services (VoLTE/VoWiFi) to repeatedly generate emergency calls, bypassing the user interface. This overloads 911 services.  

4. **HTTP Slowloris attack**:  
   The attacker sends partial/incomplete HTTP requests (e.g., via chunked transfer encoding), keeping connections open indefinitely and exhausting server resources.  

5. **Typical intruder behavior (six steps)**:  
   1. Reconnaissance and scanning  
   2. Initial access  
   3. Privilege escalation  
   4. Install backdoors/tools  
   5. Lateral movement  
   6. Covering tracks  

6. **Monitoring system calls**:  
   Intrusion detection can monitor system calls, since abnormal patterns often reveal malicious activity.  

7. **Why ECB cannot be used for MAC**:  
   ECB mode produces identical ciphertext for identical plaintext blocks, lacking integrity protection. It does not prevent tampering, hence unsuitable for MAC generation.  

8. **IPSec SA establishment and tracking**:  
   During SA setup, IP/identity information may leak, enabling device/user tracking. Therefore, some vulnerability exists.  

9. **Why IDXP is not broadly used**:  
   IDXP (RFC 4764) is complex and lacks demand. Simpler protocols (e.g., syslog over TLS/SSH) are more practical.  

10. **Why φ(n) is critical in RSA**:  
    If adversaries find φ(n), they can compute the private key `d` because `d` is the modular inverse of `e` modulo φ(n). Thus RSA security relies on keeping φ(n) secret.  

---

## Problem 4: RSA Encryption Problem

Given: p=7, q=17 → n=119  

1. **φ(n)** = (p−1)(q−1) = 6 × 16 = **96**  
2. **Private key d**: Solve 35 × d ≡ 1 (mod 96). Solution: **d = 11**  
3. **Encrypt plaintext 5**: C = 5^35 mod 119 = **101**  
4. **Decrypt ciphertext 77**: P = 77^11 mod 119 = **7**  

---

## Problem 5: Diffie-Hellman Key Exchange

Given: q=13, α=6, Alice’s secret=2, Bob’s secret=3  

1. Alice sends: 6^2 mod 13 = **10**  
2. Bob sends: 6^3 mod 13 = **8**  
3. Shared key: 8^2 mod 13 = 64 mod 13 = **12**  
   (Verification: 10^3 mod 13 = 12)  

---

