# Homework Assignment #4 Solutions

**Name:**  Shengding Liu
**ID:** 181595928  

---

#### Problem 1 (Lecture 11). Please explain how CSFB (Circuit-Switched Fallback) provides  voice service to a 4G LTE user and list its three security vulnerabilities. (10%)

 **How CSFB (Circuit-Switched Fallback) provides  voice service to a 4G LTE user：**

1. Call Request
2. Paging Request (CS call)
3. Extend Service Request
4. Switch to 3G
5. Paging Response (CS call)
6. Setup Circuit-Switched Call
7. Call Conversion (This typically refers to the call being connected/answered)
8. Switch back to 4G (This happens after the call ends)

**Three security vulnerabilities:**

• V1: a 4G→3G switch can be triggered by anyone without the  callee’s consent 

• V2: carriers always proceed CS voice call setup prior to PS  data service recovery • Long data service disruption 

• V3: the subsequent 3G→4G switch can be deferred or  disabled by malicious callers • E.g., calling a victim again before their carrier switches  they back to 4G

#### Problem 2 (Lecture 11). The priority of the VoLTE voice bearer is 2 and it is provided with guaranteed bit rate delivery, whereas the priority of the VoLTE signaling bearer is 1  and it is provided with best-effort delivery. If resources are insufficient to satisfy the  demands of both bearers, which bearer should be served first? Please briefly justify your  answer. (10%)

When resources are insufficient, the **VoLTE signaling bearer (priority = 1)** should be served first,
because signaling is critical for establishing and maintaining the voice session, and its priority explicitly outranks the voice bearer (priority = 2).

#### Problem 3 (Lecture 11). In Wi-Fi calling security, what mechanisms are deployed by  mobile devices and infrastructure to defend against DoS attacks (e.g., discarding all Wi Fi calling packets)? (10%)

**A system-switch security mechanism is deployed against Wi-Fi  Calling Service DoS Attacks**

 System-switch (Wi-Fi-> Cellular) 

- If a user fails to dial a Wi-Fi voice call, the mobile device will  switch to use cellular-network-based voice services 
- If Wi-Fi calling service operators cannot route an incoming call to  a user by Wi-Fi calling, the operators will switch his/her phone to  use cellular-network-based one

#### Problem 4 (Lecture 12). Please explain why adversaries can send IMS-based text messages to Facebook’s short code (i.e., 32665) while bypassing the SMS security defenses on Android phones (e.g., SMS sending rate control and warning dialogs). (10%)

 **Insufficient SMS Access Control on Phones**

Android uses the permission SEND_SMS to control if  applications can send SMS messages

- Anti-SMS-abuse software or Android will monitor these applications granted with SEND_SMS

However, it is not applied  to IMS-based SMS service

To send a SIP MESSAGE (carries SMS) to IMS  server, an Android application only needs the  INTERNET permission 

The adversary can bypass current permission based SMS security defenses - unauthorized SMS  access

- No sending rate control
- No recipient control 
- Warning dialogs are suppressed

#### Problem 5 (Lecture 12). Please explain why adversaries can send an IMS-based SMS spoofing sender phone number from their mobile phones, whereas they cannot launch the same attack by using CS-based SMS service on mobile phones. (10%)

**Original Text stripped from slides:** 

Security mechanisms for control-plane channel (CS-based SMS) aren’t applied to IMS.  SIP MESSAGE (RFC3428), SIP extension for IM, support more fields (e.g., from).  Not all carriers verify the correctness of the sender phone number of SIP MESSAGE. 

**Explanation:** 

In CS-based SMS, the sender phone number is bound to the SIM card and verified by the operator’s signaling network (SMSC). Mobile phones cannot modify or spoof this number because the SMS message is sent through the control-plane channel managed by the modem and carrier.

However, in IMS-based SMS, messages are transmitted as SIP MESSAGE packets over IP. The “From” field in SIP can be specified by the client software, and if the carrier’s IMS core does not strictly validate the mapping between the SIP identity and the subscriber’s phone number, adversaries can craft and send messages with arbitrary sender numbers.

Therefore, spoofing the sender phone number is possible in IMS-based SMS but not in CS-based SMS.

#### Problem 6 (Lecture 13). In the paper titled “IMS is Not That Secure on Your 5G or 4G  Phones,” adversaries can launch NameSpoofing attack which allows them to transmit a SMS whose sender address is not a phone number but any ACSII characters, such as  “Mark verified by Verizon.” Please explain how adversaries can create such text messages and why they can be displayed by the victim devices successfully. (10%)

#### How adversaries create such messages:

1. **Leverage 3GPP2 SMS messages designed for the infrastructure use :**
   Present the message’s originating address using ASCII characters  for public safety, e.g., LAPD, NYPD
2. **Manipulating the Originating Address Field**:
   In the 3GPP2 SMS protocol, the Originating Address field can be configured to use 8-bit ASCII encoding, and the Type of Number can be set to “Internet Email Address (RFC822)”.
   This allows the attacker to insert any ASCII string (e.g., “Mark verified By Verizon”) as the sender address.

#### Why victim devices display these messages:

1. The IMS standard does not explicitly mandate discarding packets sent to the IMS client that  fall outside the four IPsec SAs.  
2. The ME may adopt a pass-through policy.  

As a result, fake IMS signaling including SMS can be sent to IMS client successfully even IPSec is enabled!!

#### Problem 7 (Lecture 13). In the paper titled “IMS Is Not That Secure on Your 5G or 4G  Phones,” adversaries can launch a DoS-All attack that prevents victims (mobile users)  from accessing their IMS services via all available networks, including 4G LTE and 5G NR, if the victims’ devices are connected to a malicious Wi-Fi network controlled by the adversaries. Please explain how this attack can be launched. Why can the victims not  send IMS signaling messages to the cellular infrastructure through 4G/5G base stations  that are not compromised by the adversaries? (10%)

#### How the attack is launched:

1. **Exploiting the Routing Policy Database (RPDB)**:
   IMS signaling messages are routed based on the Routing Policy Database (RPDB) on the mobile device.
   The RPDB assigns higher priority to local interfaces (e.g., Wi-Fi) over cellular interfaces (e.g., 4G/5G).
2. **Assigning IMS Server IP to Local Interface**:
   The attacker configures a malicious Wi-Fi network and advertises the IP address(es) of the legitimate IMS server(s) as local to the Wi-Fi interface.
   This causes the RPDB to route all IMS signaling messages to the malicious Wi-Fi interface, instead of the real IMS server over 4G/5G.
3. **Intercepting and Dropping IMS Messages**:
   Once the IMS messages are routed to the malicious interface, the attacker silently drops them, resulting in a Denial of Service (DoS) for all IMS-based services.

#### Why victims cannot use 4G/5G base stations:

- The RPDB routing decision is local and not overridden by the availability of cellular networks.
- Even though the 4G/5G base stations are uncompromised, the device’s own routing logic prevents IMS messages from reaching them.
- Android and other OSes do not protect against this manipulation of the RPDB, and VPN protections (like `CONTROL_VPN`) do not apply to this attack because it does not use VPN APIs.
- As a result, all IMS signaling is hijacked at the device level, and no fallback to cellular IMS is attempted, leading to a complete IMS blackout.

#### Problem 8 (Lecture 14). Please list four vulnerabilities discovered in the operational  U.S. cellular emergency services that demonstrate the services are not only deniable but  also abusable. (10%)

• V1: Unverifiable Emergency IP-CAN Session Requests.
• V2: Improper cross-layer security binding.
• V3: Non-atomic cellular emergency service initialization.
• V4: Improper Access Control on Emergency IP-CAN Sessions.

#### Problem 9 (Lecture 14). When a benign user is using an anonymous UE, the cellular infrastructure cannot verify whether the duplicate emergency IP-CAN request was sent by the benign user or by an adversary. Please explain why. (10%)

According to FCC Title 47, U.S. carriers need to support  **non service-initialized** devices (denoted **anonymous UE**) to access  emergency services 

- Only one emergency IP-CAN session can be established per UE 

However, for anonymous UEs, due to **the lack of the shared security context** with the serving operators benign user or an  

- The network **cannot differentiate** whether the emergency service request is sent  by a attacker

#### Problem 10 (Lecture 14). Please explain why the access control for emergency IP-CAN  sessions is problematic. (10%)

 The access of emergency IP-CAN session should be restricted to  emergency IMS servers 

-  In 4G/5G, the access control policies are imposed by PCF (Policy Control  Function)

However,  an emergency UE can communicate with  non-IMS-server devices over emergency IP-CAN sessions!

According 3GPP, IMS server assignment can be done through DNS queries after IP address is assigned to the device. Therefore, after the assigned IMS server receives the UE’s registration request, it needs to inform PCF so that the PCF
can configure the access control of emergency IP-CAN session correctly. 

if the UE does not perform IMS emergency registration towards the assigned IMS server, PCF will NOT receive notifications from IMS servers, and the access control of emergency IP-CAN session may NOT be configured properly. And all carriers allow various mobile-to-mobile communications when bypassing internal firewall protection





