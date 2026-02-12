# ISC² Certified in Cybersecurity (CC) Exam Study Guide

## Domain 1: Security Principles

### 1.1 Security Concepts

**Risk Management Process**

-**The three-step risk management process** is identification (to frame the risks), assessment (to understand the risks), and treatment (to take action on the riks).

-**"The primary purpose of risk management"** is to identify and prioritize potential risks to an organization's assets or systems. This involves assessing the likelihood and impact of various threats and vulnerabilities and then developing and implementing strategies to mitigate those risk.

-**"Risk avoidance"** is shutting down the data center eliminates the risk altogether. Example: exit the process that arises risk

-**"Risk transference"** is the responsibility for risk, to but insurance. Example: purchase insurance

-**"Risk acceptance"** occurs when the organization does nothing and accepts the consequences of what may happen but that is not what is happening here.

-**"Risk mitigation"** is putting countermeasures or controls in place. While moving the data center assets may sound link mitigation, the purpose of moving them is to avoid the risk and therefore "Risk avoidance" is the best answer. It is putting controls in place to reduce the risk.
Example: install antivrius

-**"Risk identification"** is the first step of risk management and involves listing and describing the risks each asset may face.

-**"Risk assessment"** involves building off of the risk identification by assessing the impact of each threat using qualitative or quantitative methods.

-**"Risk treatment"** step approaches to handling risk are made to management. Approaches include **transfer, accept, avoid, or mitigate**. The process of **deciding and applying actions** to reduce, avoid, transfer, or accept risks.

-**"Risk testing"** is not normally part of risk management process and would not include listing and describing risks.

-**"Qualitative risk analysis"** considers priorities to evaluate the impact of threats to the business and may be as simple as an executive saying, "this asset is important to us therefore I designate it as high risk".

-**"Quantitative risk analysis"** assigns financial or numerical values to assets along with factors with numerical weights. Quantitative analysis requires a lot of data and can be very complex to perform.

-**"Defense in depth"** is the concept of coordinating and leveraging multiple layers of controls.

-**"Zero trust"** is a security concept that requires all users to be specifically authenticated and authorized before being granted access to a resource.

-**"Risk Management"** is the practice of studying potential threats facing an organization and choosing the right kind of security to protect the organization against those threats. While risk management may have influenced the security engineer's decisions of which controls to implement, that is not the best answer given this scenario.

-**"Security Governance"** is the practice of developing strategies to oversee the security program to facilitate alignment with the goals and objectives of the organization. While security governance does influence the implementation of security controls, this is not the best choice given the scenario.

-**"Security Control"** is to reduce the likelihood and impact of security incidents. While it is not possible to completely eliminate all risks to an organization, security controls can be put in place to mitigate these risks and reduce the likelihood of a security incident occuring.

-**"Risk"** isn't just likelihood of a threat but also takes into account the impact of the occurrence on the organization. **The chance that something bad could happen and how much damage it would cause.** Includes both **likelihood + impact**.

-**"Threat"** is the potential occurrence of an event but does not consider the impact to the organization. Only considers **the possibility**, **not the damage**.

- **Threat = “what can happen?”**
- **Risk = “what can happen × how bad it would be?””**

-**"Exposure"** is the potential that a security breach could occur.

-**"Control"** is something that is put into place to mitigate a risk.

-**"Single Loss Expectancy (SLE)"** is the potential loss due to single threat event, such as a cyberattack or natural disaster.

-**"SLAs"** specify service details like data ownership and destruction terms.

-**"SLE = single loss expectancy ARO = annual rate of occurrence"**, The formula is SLE x ARO, and the formula is AV x EF = SLE, where AV is the asset value, EF is the exposure factor, and is used in quantitative risk analysis to estimate the potential impact of a risk event.

-**"Annual Loss Expectancy (ALE)"** is the potential loss due to all threat events occurring over the course of one year.

-**"Single Exposure Factor"** is not a valid term used in quantitative analysis.

-**"Annualized Rate of Occurrence"** is a prediction of how many times the event may occur during a year.

### 1.2 Security Controls

**Control Types and Functions**

-**"Corrective controls"** fix a system or process after a problem happens. Restoring a database from backup, repairing a corrupted file.

-**"Preventive controls"** prevent or stop an adverse event or incident. In this example the incident (database corruption) has already occurred.

-**"A fence"** provides preventive control functionality as it prevents someone from entering somewhere they shouldn't be.

-**"Detective controls"** help to detect or identify when something bad might have occurred. **Tell people what they should do**; communicate expected behavior.

-**"Directive controls"** communicate expected behavior (such as policies, standard), a control functionality which describes the protection a control provides. It is not control type.

-**"Deterrent controls"** **Discourage attackers** from doing bad things. Login banners, “No Trespassing” signs, watermarked sensitive documents. **“warn or scare people so they don’t attack”**.

-**Turnstiles** are a physical access control mechanism designed to allow only one person to pass through at a time, making them effective against tailgating.

-**"Technical"** controls are hardware or software components that protect computing and network resources such as computers, servers, mobile devices, computer networks, or data stored within a system. In this case the biometric authentication system is controlling access to the organization's laptop.

-**"Administrative"** controls are management-oriented controls that provide directives and instruction aimed at people within the organization. It also referred to as soft controls or managerial controls

-**"Physical"** controls are controls put in place to protect physical resources against physical threats, including but not limited to break-ins, fires, theft, physical harm, and so on. In this example, a laptop is being protected versus a building.

---

-Administrative Control:

```
+Vulnerability Management Procedure
+Security Awareness Training
```

---

### 1.3 Security Governance

**Policies and Procedures**

-**"Security policies"** are the backbone of the security program. They lay out the requirements that everyone in the organization must follow. Just as an organization's human resources (HR) policies communicate the personnel practices the organization wants their employees to follow, the security policies communicate the required security practices everyone must follow.

-**"Security governance"** is a subset of organizational governance focused on developing strategies to oversee the security program to facilitate alignment with the goals and objectives of the organization.

-**"Posters"** are a common awareness tool to remind employees of security practices.

-**"The latest news about security incidents"** is a security policy would never contain the latest news about security incidents. That information would normally be found on the organization's security website, newsletter, or on public news source.

-**"List of Acronyms"** is a policy can certainly contains a list of acronyms if the policy contains terms that warrant such a section.

-**"Policy Scope"** is good security policies usually contain a section describing the scope of the policy and its applicability.

-**"Policy Enforcement"** are many security policies have a section on enforcement which covers how the organization enforces the policy and the ramifications of non-compliance.

-**"Procedure"** is step-by-step workflows or instructions that define how a task should be accomplished. In this case, the engineer is documenting procedures for how to troubleshoot the web application firewall. **Keyword operational and guideline**

-**"Policy**" is a management document that contains high-level statements that provide directives to the organization. A policy does not include step-by-step workflows. **Keyword is strategic**

-**"Law"** is a rule of conduct established by a governmental body that is legally enforceable.

-**"Regulation"** is standards and rules adopted by administrative agencies that govern how laws are interpreted and enforced, are legal requirements that must be followed. Regulations carry legal force and penalties for non-compliance.

-**"Standards"** define specific requirements or benchmarks that must be met but don't typically include detailed step-by-step instructions. **Keyword is tatical**

---

-**"The Bring Your Own Device (BYOD)"** policy defines requirements for employee use of their own equipment.

-**"Data Handling Policy"** defines the requirements for how the organization handles data, usually covering the entire data life cycle.

-**"Privacy Policy"** defines the requirements for how the organization protects personal data and meets privacy regulations it must follow.

-**"The Acceptable Use Policy (AUP)"** defines what employees may and may not do with company resources, usually stating such resources are to be sued for official business purposes only.

-**"By implementing a change management policy"** requires that only authorized, tested and approved changes are made to computing assets and that they are made in orderly and controlled manner.

-**"By implementing an access control policy and By turning on auditing"** is an access control policy would not address approvals of changes to settings. Neither would auditing

-**"With proper governance"** is a proper governance dictates only approved changes should be made, but the vehicle to define and enforce this requirement is via a change management policy.

---

### 1.4 Security Awareness

-Most organizations should cover these topics in their awareness programs:

- Company security policies
- Social engineering defenses
- Security best practices
- Job-specific security practice

---

### 1.5 Threat Landscape

**Threats and Attack Types**

-**"Advanced persistent threat"** is an attack in which the attacker maintains a stealthy long term presence in a victim's network.

-**"Hacktivism"** is a variant of cyberterrorism, intended to bring attention to a cause.

-**"Cyberterrorism"** is cyber-criminal activity that is politically motivated but not necessarily intended to bring attention to a cause.

-**"Tailgating"** refers to following someone through a door or gate to gain access to a physical location.

-**"Piggybacking"** refers to using someone else's access to gain unauthorized access.

-**"Buffer overflow"** is a type of scripting attack.

-**"Denial of service"** is any attack against availability.

-**"Distributed denial of service"** is a Dos attack launched from many computers usually in the form of a botnet and not necessarily persistent or stealthy.

-**"Backdoor"** is a feature of many kinds of attacks whereby an unauthorized user can bypass access or security controls to gain access.

---

**Social Engineering**

-**"Malware"** is software designed to infiltrate and gain unauthorized access to systems for malicious purposes. Malware includes viruses, trojans, worms, botnets, ransomware, and rootkits.

-**"Ransomware"** is a type of malware that force the victim to either pay a ransom or deal with the damage the ransomware causes to the system on which it resides.

-**"Quid Pro Quo"** is a category of social engineering that uses an exchange of information or goods such as purchase to deceive the victim.

-**"Mantrap"** is sound like social engineering, the term actually refers to a special kind of vestibule used to protect a secure area. It has two doors and requires a visitor to go through the first door and close it before going through the second door to gain entry to the secure area.

-**"Pretexting"** is a category of social engineering that uses a fake scenario to deceive the victim.

-**"Baiting"** is a category of social engineering that lures the victim into a trap.

-**"Rootkit"** is a set of tools used to enable and maintain privileged access to an operating system for the purpose of compromising the security of the system.

-**"Timing attack"** is an attack that takes advantage of the time between a sequence of events.

-**"Zero day"** refers to a type of exploit in which there are no patches available yet.

-**"Trojans"** are malicious programs that disguise themselves as legitimate or trusted software, often embedding a malicious payload within the trusted software. Once executed, they can perform harmful actions, such as granting unauthorized access to a system or stealing data. Trojans disguise malicious code within legitimate software to evade detection.

-**"Side-channel Attack"** exploits physical or environmental factors (such as power consumption, timing, or electromagnetic leaks) to gather information from a system, often aiming to break encryption or extract secrets from a device.

---

### 1.6 Cryptography Basics

-**"Asymmetric cryptography"** requires two keys: one private and one public but that feature is not an enabler of fraud.

-**"Digital signatures"** ensure authentication, integrity, and non-repudiation, but not confidentiality.

---

### 1.7 ISC² Ethics

-**The ISC2 Code of Ethics** includes the following four cannons:

**1.Protect society, the common good, necessary public trust and confidence, and the infrastructure.**

**2.Act honorably, honestly, justly, responsibly, and legally.**

**3.Provide diligent and competent service to principals.**
This canon requires ISC2 members to avoid conflicts of interest.

**4.Advance and protect the profession.**

-**"Due care"** specifically means performing tasks based on appropriate knowledge and preparation.

---

## Domain 2: Business Continuity (BC), Disaster Recovery (DR) & Incident Response Concepts

### 2.1 Business Continuity and Disaster Recovery

-**"Business continuity"** management encompasses planning for and executing how and organization can continue to operate in the event of an incident. The activation phase involves notifying personnel to asses the damage.

-**"Disaster recovery"** recovery is a subset of business continuity that focuses on the IT or business processing aspects of recovering from an incident.

-**"Incident response"** involves planning and processes for responding to security incidents.

-**"Information assurance"** refers to the measure of information security or the extent to which security is achieved.

-**"Stakeholder"** coordination involves communication both within and outside the organization.

-**"Disk Mirroring"** is writing data to two disks simultanaously.

-**"A succession plan"** lays out a process and timeline for action in the event a key executive or employee is lost to the organization.

-**"Hot site"** is a fully equipped and configured backup facility that includes servers, networking devices, software, and up-to-date data. It is ready to take over operations almost immediately after a disaster, usually within minutes to a few hours. Hot sites provide fast recovery but are expensive to maintain.

-**"Warm site"** is a partially prepared backup facility that has the building, power, HVAC, and network connectivity in place but does not have fully installed or configured IT systems. Servers, applications, and data must be installed or restored before operations can resume, which typically takes one day or longer.

-**"Cold site"** is an empty facility with little or no IT infrastructure or equipment. After a disaster, all hardware, software, networking, and data must be brought in and set up from scratch. It is the least expensive option but requires the longest recovery time, often taking several days to weeks.

-**"Tertiary site"** refers to a third backup location, not the readiness level of the site.

-**"Mirror site"** is most expensive and extensive IT risk mitigation strategy.

-**BCP Process:**

1.Develop the contingency planning policy

2.Conduct the business impact analysis (BIA)

3.Identify preventive controls

4.Create contingency strategies

5.Develop an information system contingency plan

6.Ensure plan testing, training, and exercises

7.Ensure plan maintenance

---

-**"Differential"** backups backs up all files that have changed since the last full backup. To restore the data, the last full backup is restored and then the most recent differential backup is restored.

-**"Full"** backup stores a backup of all of the files on the system each time the backup process is run.

-**"Incremental"** backup backs up all files that have changed since the last backup of any type.

---

-**"Call trees"** defines who7 calls whom for each type of incident. Calling is set up in hierarchical trees so that each person only has to call one or two people in order for everyone (or almost everyone) to be notified in a timely manner.

-**"Automated dialing and Spam"** are not a good idea, as there is no way to be sure the right people are contacted. And systems may be down, so automated systems may not be available.

---

-**"Full interruption testing"** uses scenarios in which the operational site is actually shut down to simulate an actual disaster. Therefore, this type of test gives the best indicator of the organization's preparedness for a disaster.

-**"Checklist testing, Structured walkthrough testing, Tabletop exercises"** are all make-believe, they do not involve actually shutting down resources as in an actual disaster. They are merely reviews of the planning and recovery documents and do not provide as good an indication of what will really happen as full interruption testing.

---

-**"Recovery point objective (RPO)"** is the amount of data that is acceptable to be lost in the event of a disaster.

-**"Recovery time objective (RTO)"** is the time target for restoring a business process or service after a disruption caused by a disaster or security event. The overall length of time an information system's components can be in the recovery phase before negatively impacting the organization's mission or mission/business processes.

-**"Work recovery time (WRT)"** is the amount of time to restore the data and perform testing to ensure the capability is fully operational.

-**"Maximum Tolerable Downtime (MTD)"** is determined by the data owner, system owner, business owner.

---

-**"Change Management"** is the process designed to ensure that any changes to a system, such as updates, upgrades, or configuration changes, do not negatively affect business operations. It includes assessing, authorizing, and documenting changes to reduce risks and ensure stability.

-**"Vulnerability Management"** focuses on identifying and addressing security weakness.

-**"Configuration Management"** maintains system configurations.

-**"Inventory Management"** involves tracking assets.

-**"Incident Management"** is reducing and impact and restore services.

-**When problem occur:** first need to confirm, second need to report to the senior security management, third disconnect and the last one is finding the root cause of the incident.

### 2.2 Incident Response

**Incident Response Lifecycle**

-The incident response or lifecycle phases include:

```
+Preparation
+Detection and analysis
+Containment, eradiction, and recovery
+Post-incident activity
```

-**"Preparation"**, the organization would train staff on how to respond to security incidents following the incidents response plan.

-**"Detection and analysis"** is to determine when something bad is happening.

-**"Containment, eradication and recovery"** is focused on getting things back to normal.

-**"Post-incident activity"** is focused on reviewing the incident and looking for opportunities to improve the process. As part of this phases the organization may decide they need to implement more training.

-**"Detect and Analysis"** include Detection: Detect only (By tool or Process or People) and Response: Confirm and Triage

-**"Containment"** include Mitigation: Fix Temporary and Reporting: Technical and Non Technical Reporting

-**"Eradication and Recovery"** include Recovery: Restore System and Remediation: Root Cause to fix

-**"Post - Incident Activity"** include Lesson Learned: Learn from incident to improve Process

---

-**"Conduct a lessons learned"**, The preparation phase is the first phase in the incident response process. Lessons learned occur as part of the post-incident activity phase of the incident response process, which is the last phase.

-The preparation phase is the first phase in the incident response process. This phase includes activities such as documenting the incident response plan, staffing the incident response function, developing communication plans, and training staff on the incident response plan.

```
+ "Document an incident response plan"
+ "Develop stakeholder communication plans"
+ "Train staff on the incident response plan"
```

---

-**"Isolating infected endpoints from the network"** is an example of a containment strategy. Endpoint containment prevents the spread beyond a specific system, device, server, workstation, or laptop, such as disconnecting network access for specific endpoints, shutting down a system, disabling certain ports or services, or leveraging antimalware software to quarantine an infection. The ability to disconnect a device from the network is sometimes referred to as endpoint isolation.

-**"Review IDS alerts"** is an action that would occur as part of the detection and analysis phase to investigate events and identify when an incident has occurred.

---

-**"Incident response plan"** provides the roadmap for how an organization responds to security incidents. In some cases, this includes the specific procedures for responding to incidents, and in other cases the incident response plan may reference separate procedure documents.

-**"Incident response policy"** is a collection of high-level management statements focused on governing and setting forth the requirements for the incident response function. This answers the "what" but not the "how" question.

---

-**"Notify management"** is the security analyst should notify management of their findings.

-**"Notify law enforcement**" is not the best next step. Depending on the violation, notifying law enforcement may be necessary, however, management should always be notified first.

-**"Notify the employee in question"** is notifying the employee in question is not the best next step. The employee may be performing nefarious activity that should be reported to management for review.

-**"Do nothing"** is never the best next step when a security professional identifies suspicious behavior.

---

## Domain 3: Access Controls Concepts

### 3.1 Access Control Models

-**"Mandatory access control (MAC)"** is an access control model that is commonly used in military and government environments to protect classified information. In MAC, access to resources is based on a hierarchical system of **security labels** and clearances that are assigned by a central authority. This allows for a high level of security and ensures that only users with the appropriate clearances can access classified information.

-**"Discretionary access control (DAC)"** is an access control model that allows owners or administrators to control access to resources based on the identity of the user and the permissions assigned to them.

-**"Role-based access control (RBAC)"** is an access control model that provides granular access control based on a user's job responsibilities.

-**"Attribute-based access control (ABAC)"** is an access control model that grants access to resources based on a user's attributes or characteristics, such as job title, location, or department, time, device types, resource types based on a variety of attributes, such as who is making the request, what resource is being requested, environmental conditions, and the action being requested.

-**"Single sign-on (SSO)"** is a technology that allows users to access a range of resources after authenticating just once. For example, with SSO, employees can access separate corporate systems (such as e-mail, payroll, and document management) by authenticating once instead of having users create and remember separate passwords for each system.

-**"Crime prevention through environmental design (CPTED)"** is a design technique focused on preventing crime by leveraging environmental design elements that discourage criminal activity by changing human behavior.

-DAC : Owner | user centeric | ACL | lot of flexibility to the user and less administration for IT

-MAC: Government | Clearance | label | NDAC Strict access control | Need-to-know

-RBAC: user job roles | best system for a company that has high employee turnover

---

-**"Access control model that enforces access based on predefined roles"** is a Role-based access control (RBAC) enforces access based on roles that define permissions and the level of access provided to any subjects assigned to that role. Roles are typically developed for similar users with the same access need (HR, Sales, IT, Security).

-**"Access control model that provides the owner of the resource complete control"** is a Discretionary access control (DAC) provides the owner of the resource, typically the creator, full control to configure which subjects (users, groups) can access the object (file, folder). This allow the user (object owner) the ability ("discretion") to make decisions such as what permission other users or groups of users have over the object.

-**"Access control model that leverages a central authority"** is Mandatory access control (MAC) leverages a central authority, typically a security administrator, that regulates access based on security labels, such as the clearance level that a subject (user) has been approved for, as well as the classification of the object (file, database).

-**"Access control model that grants permissions based on a variety of attributes"** is Attribute-based access control (ABAC) grants permissions based on a variety of attributes such as who is making the request (subject), what resource is being requested (object), environmental conditions (time of day or location), and what action is being requested (read, write).

---

-**"Zero trust"**, enterprise, access control and authorization are explicitly.

-**"Zero day"** refers to a type of exploit in which there are no patches available yet.

-**"Net zero"** refers to carbon emissions, not cybersecurity controls.

-**"Zero Mostel"** is the name of an American actor.

---

### 3.2 Access Control Administration

-**"Centralized"** access control administration is where one department is responsible for governing, managing, and configuring tools for access administration for all systems.

-**"Decentralized"** access control administration is where access control is managed by different departments or people for different systems throughout the organization.

-**"Fail-secure (also known as fail-closed)"** means that during a disaster (such as a power outage), the door systems are set to automatically close and lock.

-**"Always fail"** is a made-up term.

-**"Fail-safe and Fail-open"** means that the doors are configured to open and remain unlocked.

---

-**"Segregation (or separation) of duties"** requires job functions to be assigned so that one employee cannot commit fraud by themself since the critical job function is split between two or more employees. As a result, the employees must collude with each other to commit fraud.

-**"Asymmetric cryptography"** requires two keys: one private and one public but that feature is not an enabler of fraud.

-**"Principle of least privilege"** is the concept that a user should have access to the resources they need to do their job function but no more than that.

-**"Two-factor authentication"** is an access control method that requires two access control factor (Type 1, 2, or 3) used in combination.

-**"Two-person rule"** ensures that no single individuals has control over all aspects of any critical transaction, promoting checks and balances.

---

### 3.3 Identity and Access Management Components

-**"Accountability"** is the function of using logs to record access control events that can be used to support security investigations and auditing.

-**"Identification"** is the act of a subject providing identifying information to the system. It is the process of a user providing information that claims them to be a particular identity.

-**"Authentication"** is the method by which the system verifies the user is who they claim to be. It is the process of verifying that identity.

-**"Authorization"** is the bestowing of a set of permissions to objects or resources within a system.

-**"Verification"** is the process of validating the accuracy of user information.

-**"Directory services"** are commonly used to manage user identities and authentication.

---

### 3.4 Authentication Methods

-**"Dual-factor"**, in general two factors used in combination are almost always better than any single factor used by itself.

---

-**"Type 1"**, something you know, such as a password.

-**"Type 2"**, something you have, such as smartcard.

-**"Type 3"**, something you are, uses biometrics which is an improving technology that is not perfect and can falsely reject a valid user or falsely accept an unknown user.

---

2.Which method of authentication factor is most likely to falsely reject a valid user?

=> Type 3

-**"Type 1"**, something you know, such as a password.

-**"Type 2"**, something you have, such as smartcard.

-**"Type 3"**, something you are, uses biometrics which is an improving technology that is not perfect and can falsely reject a valid user or falsely accept an unknown user.

---

-**"USB hardware token"**, for authentication is not an example of biometric authentication. The three authentication factors include type 1 (something you know), type 2 (something you have), and type 3 (something you are). A USB hardware token is an example of something you have.

-**"Biometric authentication"** is type 3 (something you are). Example of biometric authentication include fingerprint or palm scans, iris scans, retina scans, as well as behavioral characteristics such as computer keystroke patterns, written signature patterns, or voice patterns.

---

3.Which type of access card has a microprocessor in the card and is capable of both storing and processing information?

=> Smart card

-**"Smart card"** has a microprocessor in the card and is capable of both storing and processing information. A smart card can store biometric data, cryptographic keys, and other information.

-**"Barcode card"** is simply a visual representation of data. You will see these on grocery store products that are scanned at the checkout (like a can of soup). Information can be stored in the barcode but it does not have a microprocessor and cannot process information.

-**"Magnetic stripe card"** require the card to be physically swiped into the card reader (similar to a credit card or hotel card). Data is encoded in the dark black magnetic stripe of the card. They can store data but do not have a microprocessor and cannot process information.

---

4.Which of the following cards uses radio waves to communicate with a reader and can be read without making physical contact?

=> RFID card

-**"RFID card"** stands for radio frequency identification. These cards leverage radio frequency waves instead of a magnetic stripe and can operate from a farther distance than proximity cards. RFID technology can be integrated into smart card.

---

### 3.5 Logical Access Monitoring

-**"Review the sign-in sheet"** is a physical access log. -"Logical access log" is focused on access to computer and network resources. Logical access can be monitored through regular account audits, reviews of logical access logs, as well as automated tooling such as SIEM alerts.

---

## Domain 4: Network Security

### 4.1 Network Fundamentals

**OSI Model**

-**"Layer 1: Physical Layer"** deals with how bits (binary 1's and 0's) are transmitted and received.

-**"Layer 2: Data Link Layer"** is responsible for transmitting and delivering frames throughout a LAN based on the unique physical MAC addresses of the devices on the network.

-**"Layer 3: Network Layer"** is responsible for the routing and route selection for network packets based on logical IP addresses. Routers are the most common network devices that operate at this layer.

-**"Layer 4: Transport Layer"** handles end-to-end transport services and the establishment of logical connections between two computer.

---

-Router (Layer 3) -Switch and Hub (Layer 2) -Firewall (Layer 4)

---

**Network Protocols**

-**"User Datagram Protocol (UDP)"** is a protocol for transmitting data between computers. In contrast to TCP, UDP is not a connection-oriented protocol and is instead referred to as a connectionless protocol, as it does not establish a connection (three-way handshake) before transmitting data. This makes UDP less reliable than TCP but also faster as it requires less overhead for communication.

---

-**"TCP handshake"** uses SYN, SYN/ACK, and ACK packets.

---

-**"HTTP"** is a communication protocol that provides a means of transmitting and formatting messages between clients and servers. It is the primary way web browsers communicate with web servers to access web pages over the internet. It is not used for time synchronization across systems and devices.

---

-**"Network Time Protocol (NTP)"** is a protocol for the synchronization of time between the system clocks of computers. This is particularly important when it comes to logging and monitoring and investigating when a security event tool place. If your systems all have different times set on their system clocks, good luck getting them to synchronize!

-**"HTTP"** is a communication protocol that provides a means of transmitting and formatting messages between clients and servers. It is the primary way web browsers communicate with web servers to access web pages over the internet. It is not used for time synchronization across systems and devices.

-**"Address Resolution Protocol (ARP)"** is used to map IP addresses to MAC addresses (and vice versa) on a LAN. ARP serves as the bridge that connects the IP address and the MAC address. Computer on a network use ARP to learn which MAC address corresponds to which IP address and store that information for future communication. It is not used for time synchronization across systems and devices.

-**"SFTP"** is used for transferring files between systems. SFTP leverages the SSH protocol to encrypt communications. It is not used for time synchronization across systems and devices.

---

**Network Addressing**

-**"Internet Protocol (IP) address"** are used for identifying devices for the purpose of routing traffic. An IP address is referred to as a logical address or software address as it is a virtual address that is not hardcoded into hardware like a MAC address.

-**"Media access control (MAC) address"** is a unique string of numbers and letters assigned to the network interface of a computing device used to uniquely identify devices on the same network. The MAC address is often referred to as a physical address or hardware address since it is assigned to the device's physical network interface hardware.

---

### 4.2 Network Security Infrastructure

**Firewalls**

-**"Network Firewall"** is a network device used to enforce certain security rules that govern how traffic may flow, such as allowing certain types of traffic and denying other types of traffic.

-**"Network Fence"** is a made up term here.

-**"Network IDS"** is a network intrusion detection system (IDS) merely detects that will alert and reports on potential malicious activity. It will not block traffic. It uses agent installed on the host system to monitor activity on the host for signs of malicious activity.
 NIDS monitor network traffic for intrusion signs.

-**"IPS"** actively blocks malicious traffic, while an IDS only detects.

-**"Host-based Firewall"** is a firewall on an individual computer that allows or denies connections to that computer based on a set of rules. This is not the best options for blocking IP addresses at the perimeter of the company network.

-**"IPSec"**, Organizations protect data in transit primarily by using encryption methods such as protocols and protocol suites like IPSec, HTTPS, SSL/TLS, SFTP, and FTPS.

---

-**"Packet filter (Gen 1)"** is the simplest and least expensive type of firewall and uses Access Control Lists to control traffic.

-**"Proxy (Gen 2)"** do not allow direct communication between the networks and they hide the IP address of devices in the protected network.

-**"Stateful inspection/Dynamic packet filter (Gen 3)"** takes into account the nature of the communication and uses more than just ACLs.

-**"Web filter"** are specialized software that limits the web sites users can access.

---

3.Which of the following is a benefit of using CIDR?

=> It provides more flexibility for splitting IP address space.

-**"Class A"** is (/8)

-**"Class B"** is (/16)

-**"Class C"** is (/24)

-**The ranges for private IP addresses are:**

1.10.0.0.0 to 10.255.255.255

2.172.16.0.0 to 172.31.255.255

3.192.168.0.0 to 192.168.255.255

-**"To protect against buffer overflow attacks"**, organization should take a multilayered approach that includes regular patching and updating of software, using intrusion detection/prevention systems to monitor network traffic for signs of attack, and using code analysis tools to identify and mitigate vulnerabilities in software. Additionally, developers should follow secure coding practices to minimize the likelihood of introducing buffer overflow vulnerabilities in the first place.

-**"A buffer overflow"** is a programming error that occurs when a program tries to write more data to a buffer than it can hold. This can cause the extra data to overwrite adjacent memory locations, potentially allowing an attacker to execute malicious code or cause the program to crash.

### 4.3 System Hardening

-**"System hardening"** is the practice of reducing the entry points an attacker can use by keeping systems patched, applying secure configuration baseline settings, and following configuration management procedures to keep all changes up to date.

-**"A service pack"** bundles multiple patches together.

---

1.Which of the following best represents the activities typically included in the patch management lifecycle?

=> Asset discovery, vulnerability discovery, patch acquisition, patch validation, patch deployment, reporting

---

## Domain 5: Security Operations

### 5.1 Data Security

**Data Lifecycle**

1.Which of the following best describes the phase of the data lifecycle?

=> Create > Store > Use > Share > Archive > Destroy

-**"Create > Store > Use > Share > Archive > Destroy"**, Data passes through stages starting from when data is created and progressing through how it is stored, used, shared, archived, and eventually destroyed when it no longer serves a purpose.

---

-**"Data retention"**, there are many state and federal laws that require organizations to retain data for specific periods of time. As a result, when data is no longer needed by an organization, it may still need to be stored for a period of time. This type of storage is called data retention. Retention policies may conflict with forensic evidence requirements.

-**"Data destruction"** occurs when data is no longer needed, and must be securely sanitized. Sanitization methods include overwriting, degaussing, and physical destruction.

-**"Data classification"** is the process of assigning classification levels to data types based on risk. The classification of the data dictates the controls that are utilized to protect it appropriately.

-**"Data encryption"** is the process of transforming plaintext (information that is in a readable format) into ciphertext (information that is in an encrypted, unreadable format)

---

-**"Archive"**, when data is no longer needed in the production environment but needs to be kept for future use (or due to legal requirements), it may need to be archived. There are many state and federal laws that require organizations to retain data for certain periods of time. As a result, when data is no longer needed by organization, it may still need to be stored for a period of time.

-**"Create"** is the first phase of data lifecycle, which is how the data comes to exist.

-**"Store, use, share"** is created and classified is placed into production, where it is stored, used, and shared based on the organization's secuirty policies and procedures and the appropriate security controls.

-**"Destroy"**, when data is no longer needed, it must be securely destroyed, which is the last phase of the data lifecycle.

-**"Storage phase"**, data is often encrypted to protect its confidentiality.

-**"Archival"** refers to the long-term storage of data.

-**"Sharing"** involves distributing or making data available to others.

-**"Creation"** is the initial phase of generating data.

---

-**"Erasure"** is not a secure means of data sanitization. Erasure occurs when you delete data by pressing the Delete key on a computer or everything the recycle bin on your desktop. When this occurs, the data is not actually removed from the hard drive and may be recovered. Secure sanitization methods must be used such as zeroization, overwriting, or physical destruction.

-**"Zeroization"**, overwriting, and physical destruction are all methods that can be used to securely sanitize media. It refers to the process of setting all data bits to zero, effectively erasing the data.

-**"Degaussing"** demagnetizes magnetic media by exposing the media to an extremely powerful magnetic field. This sanitizes the magnetic media. The media itself can then be reused; however, degaussing will make most modern hard drives inoperable.

-**"Disintegration"** is a physical media destruction technique. It does not use magnets to demagnetize media.

-**"Overwriting"** occurs when data is overwritten with other data such as binary 1's and 0's using other data, patterns, or random data.

-**"Physical destruction"** occurs when physical media (hard drives, disks)

-**Cybersquatting** violates trademark law and is illegal.

---

-**"Version control"** is used to track changes and to allow organizations to revert to a previous state if necessary.

-**"Platform as a Service (PaaS)"** is specifically tailored for enabling businesses and developers to host and focus on coding and application logic, builds, and deploy consumer-facing applications while the cloud provider manages the underlying infrastructure including servers storage and networking.

-**Infrastructure as a Service (IaaS)** provides virtualized infrastructure resources such as virtual machines storage and networking but it does not specifically focus on hosting and building consumer facing apps.

-**Software as a Service (SaaS)** refers to the delivery of software
applications over the internet where users access and use the software without worrying about underlying infrastructure or application development.

-**Hybrid Cloud** refers to a combination of on premises infrastructure and cloud service where some resources are kept in house and others are hosted in the cloud

Term Meaning

- Threat: Potential danger
- Vulnerability: Weakness
- Likelihood: Chance it happens
- Risk: Damage if it happens

Resources:

1.https://cyberani.org

2.https://medium.com/@fadzlynnafadzil/getting-through-isc2s-certified-in-cybersecurity-cc-certification-ce95084f334f
