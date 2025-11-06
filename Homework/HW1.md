------



# Homework Assignment 1

Name:Shengding Liu

## 1. Please briefly describe three objectives of computer security.

The three key objectives of computer security are:

- **Confidentiality**: This objective ensures that private or confidential information is not made available or disclosed to unauthorized individuals or entities. For example, using encryption for email communication protects the content from being read by an eavesdropper.
- **Integrity**: This objective protects information system resources (including hardware, software, and data) from unauthorized modification or destruction. It ensures that data remains accurate and unaltered.
- **Availability**: This objective ensures that information system resources are accessible and available to authorized users when needed.

## 2. Please describe why it is challenging to achieve the objectives of computer security (list three challenges).

Achieving computer security objectives is challenging for several reasons:

- **Ease of circumvention**: Security features are often difficult to use and unintuitive, which may encourage users to bypass or disable them.
- **Asymmetry of attack and defense**:  Attackers only need to find a single weakness. However,  the system administrator  needs to find all weaknesses (hard to defend ).
- **Lack of visible returns**: The benefits of security are often not apparent until a failure occurs, making it hard to justify investment in security measures to management and users.

## 3. What is the least common mechanism (one of fundamental security design principles)?

The Least Common Mechanism is a security design principle that advocates for **minimizing the amount of mechanisms shared among different users or processes.** The idea is that any shared mechanism can become a potential attack surface, as it may create an unintentional and unprotected channel for information flow between multiple entities. By reducing shared components, this principle aims to limit the impact of a security flaw, preventing a compromise in one area from affecting the entire system. For example, giving each user a unique session identifier ensures that if one session is compromised, it does not endanger others.

## 4. Why does 3DES's encryption algorithm use `Encode(Decode(Encode(data, K3),K2),K1)` instead of `Encode(Encode(Encode(data, K3), K2),K1)`?

3DES uses the `Encode(Decode(Encode(...)))` structure (E-D-E) instead of a simple triple encryption (E-E-E) primarily for **backward compatibility**. If all three keys are the same, i.e., $K1=K2=K3=K$, the decryption operation `Decode(..., K2)` in the middle will cancel out the first encryption `Encode(..., K1)`, and the entire process will revert to a standard single DES encryption operation. $E(D(E(data,K),K),K)=E(data,K)$.This design allows 3DES systems to interoperate with older systems that still use single DES.

## 5. The website, `www.realtor.com`, allows a new user, Alice, to sign up by her existing Facebook account. If we map this usage to E-Authentication Model defined by NIST, who is the subscriber, who is the registration authority, who is the relying party, and who is the verifier?

Based on the NIST E-Authentication Model, the roles in this scenario are:

- **Subscriber**: Alice
- **Registration Authority**: Facebook
- **Relying Party**: `www.realtor.com`
- **Verifier**: Facebook

## 6. Why does the Linux password system require a slow hash function?

The Linux password system requires a slow hash function to **increase the time cost of brute-force attacks**. Even if an attacker gains access to the file storing password hashes, a slow hash function makes it computationally expensive to perform a dictionary attack or brute-force attempt on each hash, significantly reducing the likelihood of a successful attack.

## 7. What are the two steps contained in the user authentication process?

The user authentication process consists of two steps:

- **Identification step**: Presenting an identifier to the security system.
- **Verification step**: Verifying the authentication information that corroborates the binding between the entity and the identity.

## 8. What is the main difference between memory-card-based (e.g., MSU student card) token authentication and smart-card-based (e.g., chip on the credit card) token authentication from a hardware perspective?

From a hardware perspective, the main difference is the **processing capability**.

- **Memory-card-based** tokens can only store data but cannot process it.
- **Smart-card-based** tokens contain a full-fledged microprocessor, memory, and I/O ports, enabling them to process data and perform cryptographic operations, which provides a higher level of security.

## 9. IEEE S&P'19 paper, "Breaking LTE on Layer Two," presented an attack where adversaries can transmit a fake DNS server assignment to a mobile user. Please briefly describe how this attack was launched.

The paper "Breaking LTE on Layer Two" (IEEE S&P 2019) introduced the **ALTER** attack, which exploits **the lack of integrity protection in LTE's user plane** to redirect a mobile user to a fake DNS server. Here's a brief summary of how the attack works:

1. **Man-in-the-Middle Setup**:  
   The attacker uses a malicious LTE relay (built with low-cost SDRs) that acts as a fake base station to the victim's phone and as a fake phone to the real network. This allows the attacker to intercept and forward all traffic transparently.

2. **DNS Request Identification**:  
   Although the traffic is encrypted (AES-CTR), the attacker can identify DNS requests by their **packet size**, as DNS packets are typically smaller than other IP traffic.

3. **Packet Modification**:  
   LTE user data is encrypted but **not integrity-protected**, so the attacker can **flip specific bits** in the encrypted packet to change the destination IP address of the DNS request to that of a malicious DNS server.

4. **Checksum Compensation**:  
   To avoid detection, the attacker adjusts other header fields (like TTL or IP ID) so that the **IP and UDP checksums remain valid** after the modification.

5. **DNS Redirection**:  
   The modified DNS request is forwarded to the attacker-controlled DNS server, which responds with a **fake IP address** (e.g., for a phishing site). The attacker then modifies the response packet to make it appear as if it came from the original DNS server.

6. **Result**:  
   The victim unknowingly visits the **malicious website**, believing it to be legitimate, enabling further attacks like credential theft or malware delivery.

In short, **ALTER** is a stealthy, real-world attack that manipulates encrypted LTE traffic to hijack DNS resolution without decrypting any data.

## 10. Is the EAP-SIM protocol vulnerable to the user privacy leakage attack mentioned on page 35 of Lecture 2? If so, how can this security issue be addressed?

Yes, **EAP-SIM is vulnerable** to user privacy leakage attacks, particularly **attacks targeting the permanent identity (IMSI) of the user.**

### 1. **Vulnerability**

- **EAP-SIM authentication** is widely used in GSM and 3G networks for authenticating subscribers using the SIM card.
- During the authentication process:
  1. The network requests the user’s identity.
  2. If the user responds with the permanent identity (IMSI), it can be **intercepted by a passive or active attacker**.
- This allows attackers to **track users across networks**, violating privacy.
- Additionally, even if the temporary identity (GUTI) is used, some attacks exploit **linkability** between sessions to deduce the permanent identity.

**Reference attack:** The “IMSI catcher” (or Stingray) attack is a real-world example exploiting this weakness.

### 2. **How the Attack Works**

1. An attacker sets up a rogue base station.
2. The rogue station requests the IMSI of nearby users.
3. Users respond, revealing their permanent identity.
4. The attacker can track, profile, or target the user.

- **Passive eavesdropping** can also leak temporary identities and correlate sessions.
- Some research (e.g., EAP-SIM privacy analyses) shows that even temporary identities may leak sufficient information for **linking attacks**.

### 3. **Mitigation Strategies**

1. **Use Temporary Identities (Pseudonyms)**
   - Always respond with a temporary identity (like TMSI or GUTI) instead of IMSI.
   - Only reveal the permanent IMSI if absolutely necessary (rare case).
2. **Randomized Challenge/Response**
   - Use cryptographic mechanisms to prevent linkability between sessions.
   - Each authentication exchange should appear unlinkable.
3. **Upgrade to EAP-AKA’ or EAP-AKA**
   - **EAP-AKA and EAP-AKA’** (used in 3G and 4G) offer stronger privacy protections.
   - They mitigate permanent identity exposure and reduce linkability.
4. **Network-side Protection**
   - Mobile operators should **never request IMSI in unencrypted form**.
   - Implement detection of rogue base stations and IMSI catcher activity.
5. **End-to-End Encryption**
   - Where possible, protect identity messages via **encrypted tunnels** (e.g., TLS) to prevent passive eavesdropping.





