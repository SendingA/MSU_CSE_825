# Homework Assignment #3 Solutions

**Name:**  Shengding Liu
**ID:** 181595928  

---

#### Problem 1. Wireless Network Security -Wi-Fi. Please answer the following questions.

##### (1.1) Please describe how shared key authentication is proceeded (there are four steps)  in Wi-Fi networks (5pt)

**1.STA sends Auth Req to AP**
 The client (STA) sends an authentication request frame to the access point (AP), indicating it wants to use *shared key authentication*.

**2.AP sends a challenge by Auth Rsp to STA**
 The AP replies with a random challenge text (usually 128 bytes in plaintext).

**3.STA encrypts the challenge withthe shared secret key and sends it back to AP by Auth Req**
 The client encrypts the challenge text using the shared WEP key and sends it back to the AP.

**4.AP checks if the received challenge text is correctly encrypted and sends result to STA by Auth Rsp**
The AP decrypts the response using its own WEP key. If the result matches the original challenge text, authentication succeeds; otherwise, it fails.

##### (1.2) In open system authentication (OSA), how does the Wi-Fi AP authenticate user devices? (5pt)

In OSA, there is no real authentication process and it only authenticate users by checking if  clients know SSID (Service Set ID, e.g.,  EGRWiFi)

- Any station (STA) can send an authentication request to the AP.
- The AP always replies with “authentication success”, regardless of any credentials.
   Hence, the device is not truly authenticated—access control depends only on later encryption (if any).

##### (1.3) Please explain why WEP is not secure. You need to list at least two points. (10pt)

**1. IV (Initialization Vector) reuse:**
 The 24-bit IV is too short and often repeats, allowing attackers to collect packets with the same IV and derive the key stream.

**2. Weak RC4 key scheduling:**
 WEP’s use of RC4 is vulnerable to known-key recovery attacks (e.g., Fluhrer–Mantin–Shamir attack).

**3. No message integrity protection:**
 WEP uses CRC-32 for integrity, which is *linear* and can be modified easily without detection.

##### (1.4) Please explain how WPA2 improves WPA. (hint: cipher algorithm). (10pt)

+Using CCMP (Counter mode with CBC-MAC Protocol) for  message integrity and confidentiality protection.

- +Using AES block cipher instead of RC4 stream cipher 
- Use AES counter mode to encrypted data 
- Use AES CBC-MAC to generate message authentication code  (MAC)

##### (1.5) Is it possible for adversaries to calculate the PMK used by a user when WPA2 personal security protocol is used and the adversaries know the WiFi password (e.g.,  engineering to egrwifi at MSU) is used? Please briefly justify your answer. (10pt)

**Yes**, 

Calculation of PMK uses
1. PSK (e.g.,
  passphrase)
2. SSID.
3. Number of runs
4. PBKDF2(passphrase,ssid,4096)
  PBKDF2=Password-Based Key Derivation Function 2(RFC2898)

 if WPA2-Personal (PSK mode) is used, the PMK = `PBKDF2(passphrase, SSID, 4096, 256 bits)`.

Since the algorithm and SSID are public,  PMK is derived directly from the password using a deterministic function and knowing the password allows anyone to  reproduce the PMK.

##### (1.6) Some Wi-Fi access points allow users to connect with them without passwords. In  such scenarios, will user data be transmitted with confidentiality and integrity protection when WPA2 is used? Please briefly justify your answer. (10pt)

If a Wi-Fi AP allows connections without passwords, it cannot perform the 4-way handshake that establishes encryption keys.

Therefore, no confidentiality or integrity protection exists for user data, even if the SSID advertises “WPA2”.

Justification: Using WPA2, traffic is sent in plaintext, vulnerable to eavesdropping and tampering.

#### Problem 2. Please list three main 4G LTE security procedures and explain their main functions. (10%)

**Authentication and Key Exchange (AKA)**
 Establishes mutual authentication between UE and network (MME) and derives session keys.

**NAS Security Setup (between phone and controller)**
 Activates integrity protection and ciphering for NAS signaling messages.

**AS Security Setup(between phone and BS)**
 Activates encryption and integrity protection at the Access Stratum (RRC and user plane).

#### Problem 3. In the NAS Security Mode Command message, the UE network capability is  sent to the UE. Please explain why the controller (i.e., MME) needs to send the received  UE network capability to the UE. (10%)

The MME echoes the UE’s network capability to the UE to **prevent capability modification attacks**.

**Explanation:**
 If an attacker intercepted and changed the UE capability (e.g., disabling integrity protection), the UE can detect the mismatch when MME sends it back, ensuring both sides agree on the same security features.

#### Problem 4. In 4G LTE security, three security keys are generated, namely Krrc-int, Krrc enc, and Kup-enc. Please explain how and where these keys are used. (10%)

**Krrc-int:**
 Used to protect integrity of RRC (Radio Resource Control) signaling messages.

**Krrc-enc:**
 Used to encrypt RRC messages between UE and eNodeB.

**Kup-enc:**
 Used to encrypt user-plane data (IP packets).

These keys are used in the Access Stratum Security (between UE and eNodeB).

#### Problem 5. Please explain how a UE authenticates with the cellular infrastructure. (Hint:  how does the infrastructure prove it knows the shared secret key? AUTN, AuC, MAC)  (10%)

1. **[Phone → Controller] Attach Request (registration)**  
   - **IMSI**: International Mobile Subscriber Identity  
   - **UE Network Capability**: Security algorithms supported by phone  

2. **[Controller → AuC] Authentication Information Request**  
   - Get authentication vector  
   - **IMSI**: International Mobile Subscriber Identity  
   - **SN ID**: Serving Network ID  

3. **[AuC → Controller] Authentication Information Answer**  
   - **RAND**, **XRES**, **AUTN**, **K_ASME** (Access Security Management Entries)  

4. **[Controller → Phone] Authentication Request**  
   - **RAND**, **AUTN**  

5. **[Phone → Controller] Authentication Response**  


---

After the AKA procedure, the phone and controller authenticate each other and share a private key `K_ASME`.

$$
\text{AUTN} = \text{SQN} \oplus \text{AK} \, \| \, \text{AMF} \, \| \, \text{MAC}
$$

#### Problem 6.  Please introduce how 5G networks prevent the IMSIs of 5G devices from  leaking over the air. (10%)

5G replaces the cleartext IMSI with **SUCI (Subscription Concealed Identifier)**.

SUCI = Encrypted(IMSI) using the home network’s public key and the UE’s private key.

This prevents eavesdroppers from learning the real IMSI even if they intercept initial attach messages.

Consequently, the IMSIs of 5G are privacy protected over the air of the 5G radio network by using the SUCI.
