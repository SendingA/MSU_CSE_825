# Homework Assignment #2 Solutions

**Name:**  Shengding Liu
**ID:** 181595928  

---

## Problem 1: True/False Questions

1. **T**
2. **T**  
3. **F**
4. **T** 
5. **T** 
6. **T**
7. **F** 
8. **F** 
9. **T**

---

## Problem 2: Multiple Choice Questions

1. **A** 
2. **B**
3. **C**
4. **D** 
5. **A**  
6. **A** 
7. **D**   
8. **C** 
9. **B** 

---

## Problem 3: Short Answer Questions

#### 1.What is the main difference between DAC and MAC?

**Discretionary access control (DAC):** 

▪ Control access **based on the identity of the requesting entity**.

 ▪ An entity can, **at its discretion** , modify the permissions one the resources it owns, thereby permitting access to the resources to other entities. 

**Mandatory access control (MAC):** 

▪ MAC disallows the entity to modify the permissions of resources it owns;  **only system administrators**  can modify them.

#### 2. What is the denial-of-service attack?

DoS attack is an action that prevents or impairs the authorized use of networks, systems, or applications by  exhausting resources such as central processing units (CPU), memory, bandwidth, and disk space.

A DoS attack aims to exhaust resources or disrupt services, making them unavailable to legitimate users. 

####  3. Please briefly explain how to launch SIP-based DoS attacks against 911 services by  smartphones. Can we bypass the UI restrictions and dial multiple calls? (Hint: cellular  network voices, such as VoLTE and VoWiFi, are SIP-based voice services)?

##### How to Launch SIP-based DoS Attacks on 911-like Services

The core of this attack vector lies in the fact that modern cellular voice services, like **VoLTE (Voice over LTE)** and **VoWiFi (Voice over WiFi)**, use the **SIP (Session Initiation Protocol)** to set up and tear down voice calls.

1.  **The SIP Registration and Call Flow:**  smartphone, when connected to VoLTE or VoWiFi, is essentially a SIP user agent. It registers with carrier's IMS (IP Multimedia Subsystem) core using a SIP `REGISTER` request. To make a call, it sends a SIP `INVITE` request.

2.  **Targeting 911:** Emergency numbers like 911 are not just regular phone numbers; they are routed to specialized Public Safety Answering Points (PSAPs). However, the initial signaling to connect to these PSAPs still goes through the carrier's IMS infrastructure using SIP. An attacker can program a device to send SIP `INVITE` messages directly to the SIP URI (e.g., `sos@carrier-ims.emergency`) or, more simply, just repeatedly initiate a call to the emergency number (911) via the standard cellular API.

3.  **The DoS Attack Mechanism:** The attack is a **call flooding attack**. The attacker uses a fleet of compromised smartphones (a botnet) to generate a massive volume of simultaneous SIP `INVITE` requests to the emergency service (e.g., 911).
    *   **Resource Exhaustion:** Each incoming emergency call must be processed by the carrier's IMS core and then delivered to a limited pool of human operators at the PSAP.
    *   **Impact:** By flooding the system with calls, the attacker exhausts the available call-handling capacity. This causes a Denial-of-Service, where legitimate emergency callers get a busy signal, are put on hold for a critically long time, or cannot get through at all.

---

##### Can We Bypass the UI Restrictions and Dial Multiple Calls?

**Yes, it is technically possible to bypass the standard user interface (UI) restrictions.**

The standard phone app has built-in restrictions to prevent accidental redials or rapid calling. However, these are UI-level controls.

1.  **Bypassing the UI:** An attacker does not need to use the standard Phone app. They can write a malicious application or script that uses the **Android Telephony Manager API** (or similar low-level APIs on other OSes) to programmatically initiate outbound calls.

2.  **Automating the Attack:** This malicious app can be designed to:
    *   Ignore the "call in progress" state.
    *   Immediately redial 911 as soon as one call ends (or even attempt to place a new call before the previous one has fully terminated).
    *   Use multiple SIM cards (if available) to amplify the attack.
    *   Coordinate with other infected devices to create a synchronized botnet.

By exploiting the programmatic call initiation features of a smartphone's operating system and the SIP-based foundation of modern cellular voice, an attacker can indeed bypass UI restrictions to launch a automated, high-volume call flooding attack against emergency services. This is a known and serious vulnerability in public safety infrastructure, and carriers employ various mitigation techniques (like call gating, anomaly detection, and source blocking) to counter it, but the fundamental technical possibility remains.

#### 4. Please briefly explain how HTTP Slowloris-based DoS attack works. How to send a  HTTP request that never completes? [Hint: I mentioned it in class. If you have no clues,  please google " Chunked transfer encoding"].

##### How the Slowloris Attack Works

Slowloris is a type of **Denial-of-Service (DoS)** attack that aims to make a web server unavailable by exhausting its connection pool. Its key feature is that it requires a very low bandwidth to execute, unlike traditional flooding attacks.

The attack works in three main steps:

1.  **Establish Connections:** The attacker opens many connections to the target web server.
2.  **Send Incomplete Headers:** On each connection, the attacker sends a legitimate, partial HTTP request—typically just the initial request line (e.g., `GET / HTTP/1.1\r\n`) and a few headers, but it *never sends the final `\r\n\r\n`* that marks the end of the request headers.
3.  **Keep Connections Open:** The server, waiting for the rest of the headers to complete the request, keeps these connections open. The attacker periodically sends a subsequent header (like `X-a: b\r\n`) on each connection to keep the socket from timing out.

By doing this with hundreds or thousands of concurrent connections, the attacker fills the server's maximum concurrent connection pool. Once the pool is full, the server cannot accept new legitimate connections from real users, resulting in a denial of service.

---

##### How to Send an HTTP Request That Never Completes

As the hint suggests, one of the most effective methods is to use **Chunked Transfer Encoding**.

In a normal HTTP request with a body, you might specify the `Content-Length` header to tell the server exactly how many bytes of data to expect.

In a **chunked transfer encoding** request, you don't specify a `Content-Length`. Instead, you tell the server you will be sending the data in a series of "chunks." The body is sent as follows:

```
[Size of the chunk in hex]\r\n
[Chunk data]\r\n
```

The transmission is ended by sending a **zero-length chunk**: `0\r\n\r\n`.

**To make the request never complete, you simply never send that final `0\r\n\r\n`.**

Here is an example of a malicious, never-completing HTTP POST request:

```
POST /target-page HTTP/1.1\r\n
Host: example.com\r\n
Transfer-Encoding: chunked\r\n
\r\n
```

After these headers, the server expects chunked data. The attacker can then send a very small chunk very slowly:

```
1\r\n
X\r\n
```

The server is now waiting for the next chunk. The attacker can wait until just before the server's timeout period expires and then send another tiny chunk:

```
1\r\n
Y\r\n
```

This process repeats indefinitely, keeping the HTTP request and the server connection open for as long as the attacker desires, without ever completing the transmission.

**By using `Transfer-Encoding: chunked` and periodically sending a non-zero chunk, an attacker can create a long-lived, incomplete HTTP request, which is the fundamental mechanism for a Slowloris-style attack.**

#### 5. Please describe the typical behavior of intruders (hints: six steps).

**Typical intruder behavior (six steps)**:  

1. Target acquisition  and information  gathering
2. Initial access  
3. Privilege escalation  
4. Information  gathering or  system exploit
5. Maintaining  access 
6. Covering tracks  

#### 6. Why is it useful for intrusion detection by monitoring the system function call usage?

Monitoring system function calls is useful because **unusual or unexpected patterns of system function calls often indicate malicious activity**, so monitoring them helps detect intrusions by revealing behaviors that differ from normal program execution.

 It shifts the security paradigm from **"what something is"** to **"what something does."** This behavioral approach is one of the most effective ways to detect novel, sophisticated, and fileless attacks that easily bypass traditional signature-based defenses. It forms the core of modern **Endpoint Detection and Response (EDR)** systems, providing the deep visibility needed to hunt for and respond to advanced threats. 

#### 7. Can we use symmetric encryption algorithms, e.g., 3DES, AES, to generate message  authentication code (e.g., retrieving the last 16/32 bits of encrypted data) using the  operation mode Electronic Code Book (ECB)?If not, please explain why ECB mode  cannot be used to generate message authentication code.

**No, we cannot securely use the ECB mode of a symmetric cipher like AES or 3DES to generate a Message Authentication Code (MAC).**

##### Why ECB is fundamentally unsuitable for a MAC

The fatal flaws of using ECB for a MAC stem from its basic operation.

##### Flaw 1: Lack of Diffusion (The "Tux Problem")

n ECB mode, every identical plaintext block encrypts to an identical ciphertext block. This means **patterns in the plaintext are preserved in the ciphertext**.

##### Flaw 2: No Protection Against Replay or Reordering

Because each block is encrypted independently, an attacker can freely manipulate the ciphertext without affecting other blocks.

##### Flaw 3: Malleability

ECB is a highly *malleable* mode. While an attacker without the key might not be able to decrypt a specific block, they can often make predictable changes to it. 

Using the last block of an ECB-encrypted message as a MAC is **cryptographically broken**. It provides virtually no security against intentional tampering because it fails to authenticate the *structure and entirety* of the message. The lack of chaining in ECB means the "MAC" is just a deterministic function of the last block alone, independent of the rest of the message content. We should always use a purpose-built MAC like **HMAC** or an authenticated encryption mode like **AES-GCM**.

#### 8. Are IPSec users vulnerable to device/user tracking attacks during the IPSec SA  establishment? Please justify your answers.

**Yes, users are potentially vulnerable to tracking attacks during the IPsec Security Association (SA) establishment**, despite IPsec's core goal of providing confidentiality and authentication.

The vulnerability exists primarily in the initial **Internet Key Exchange (IKE)** phases, specifically IKEv1 Phase 1 or IKEv2 initial exchange, before the secure tunnel is fully established.

Here’s a justification, breaking down the potential tracking vectors:

|          Tracking Vector           |   IKEv2   | IKEv1 Main Mode | IKEv1 Aggressive Mode |               Type of Attacker                |
| :--------------------------------: | :-------: | :-------------: | :-------------------: | :-------------------------------------------: |
|       **Source IP Address**        |    Yes    |       Yes       |          Yes          |                    Passive                    |
|    **Initiator/Responder SPI**     |    Yes    |       Yes       |          Yes          |                    Passive                    |
| **Vendor ID (VID) Fingerprinting** |    Yes    |       Yes       |          Yes          |                    Passive                    |
|     **User Identity (`IDi`)**      | Encrypted |    Encrypted    |   **In Clear Text**   | Passive (for Aggressive), Active (for others) |
|       **Client Certificate**       | Encrypted |    Encrypted    |      Encrypted*       |          **Active** (Requires MitM)           |

- **Passive Eavesdroppers** can reliably track a device/user using the combination of **Source IP, SPIs, and VID fingerprints** during the initial unencrypted IKE_SA_INIT exchange.
- **Active Attackers** (those who can perform a Man-in-the-Middle attack) pose a greater threat. They can impersonate the VPN gateway and, by completing the initial key exchange, force the client to reveal its **long-term identity (username) or client certificate**, which are powerful, persistent tracking tokens.

#### 9. Why, although IDXP is stipulated in RFC 4764, is it not broadly implemented in  practice?

RFC 4764 (IDXP) and its companion RFC 4765 (IDMEF) represented a well-intentioned, academically rigorous effort to standardize intrusion detection messaging. However, they failed to achieve critical mass because:

1. **They were too complex** for the problem they were solving.
2. **They were outmaneuvered by simpler, pre-existing solutions** (Syslog) and emerging industry trends (Rful APIs over HTTP/S).
3. **The underlying technology (BEEP/XML)** lost the format war to more developer-friendly alternatives (HTTP/JSON).

In essence, the market voted with its feet and chose **pragmatism over perfection**. The ideas behind IDMEF live on in the structured data models of modern SIEMs, but the IDXP protocol itself remains a footnote in the history of cybersecurity standards.

#### 10. Please explain why finding φ(n) is critical for adversaries to infer the private key  of a RSA user, when n and public key e are known to the adversaries.

**Knowing φ(n) allows an adversary to easily compute the private key `d` because `d` is defined as the modular inverse of the public key `e` modulo φ(n).**

###### The Logical Chain for an Adversary

The adversary's thought process and the critical role of φ(n) can be summarized as follows:

```
Known: (n, e)
Goal: Find d

Path to Success:
1. Find φ(n) from n.  <--- This is the computationally hard problem.
2. Once φ(n) is known, calculate d ≡ e⁻¹ (mod φ(n)). <--- This is computationally easy.

Why is step 1 hard?
Because the only known way to calculate φ(n) for an RSA modulus n = p*q is to know the prime factors p and q.
∴ Finding φ(n) is equivalent to factoring n.
```

Therefore, finding **φ(n)** is critical for an adversary because it directly unlocks the ability to compute the private key `d`

---

## Problem 4: RSA Encryption Problem

#### We assume that RSA parameters are p=7, q=17, n=p*q=119. You are requested to  answer the following questions.

#### (4.1) Please calculate φ(n) (3pt)

Given: p=7, q=17 → n=119  

**φ(n)** = (p−1)(q−1) = 6 × 16 = **96**  

#### (4.2) We assume that the e (public key) is 35. Please determine d (private key). (3pt)

**Private key d**: Solve $$35 × d ≡ 1 (\mod 96)$$. Solution: **d = 11**  

#### (4.3) If the plain text is 5, what is the cipher text when using the public key for  encryption? (3pt)

**Encrypt plaintext 5**: $$C = 5^{35}\mod 119 = $$  **108**

#### (4.4) If the cipher text is 77 (using the public key for encryption), what is the plain text?  (3pt)

**Decrypt ciphertext 77**: $$P = 77^{11} \mod 119 = $$**49**  

---

## Problem 5: Diffie-Hellman Key Exchange

#### We assume that DHK parameters are q = 13 (prime), α=6 (primitive root of q). Alice  and Bob want to calculate a shared secret key by DHK.  Alice selects a temporary secret  key 2 and Bob selects a temporary secret key 3. Please answer the following questions.

#### (5.1) What is the number Alice has to send to Bob? (4pt)

Given: q=13, α=6, Alice’s secret=2, Bob’s secret=3  

Alice sends: $$6^2 \mod 13 =$$ **10**  

#### (5.2) What is the number Bob has to send to Alice? (4pt)

Bob sends: $$6^3 \mod 13$$ = **8**  

#### (5.3) What is the shared secret key for Alice and Bob? (4pt)

Shared key: $$8^2 \mod 13 $$= $$64 \mod 13$$ = **12**  (Verification: $$10^3 \mod 13 = 12$$)  

---

