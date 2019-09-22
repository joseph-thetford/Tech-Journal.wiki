# Active Directory
## Introduction
Active Directory  is a portfolio of technologies used to manage user identity and access to network resources.
Roles
## Roles
* **AD Domain Services** ([[ADDS]])
    * Users, Computers, Policies
    * Acts as directory information source and makes information available and usable
    * Provides Manageability, Security, and Interoperability
    * Allows for centralized management and delegation of
 that management
* **AD Certificate Services** (ADCS)
    * Service, Client, Server, User identification, verification, More advanced security
    * Public Key Infrastructure (PKI): Resources used to manipulate digital certificates.
    * Manages Digital Certificates via:
        * Certification Authorities
        * CA Web Enrollment
        * Online Responders
        * Network Device Enrollment Service (NDES)
        * Certificate Enrollment Web Service
        * Certificate Enrollment Policy Web Service
* **AD Federation Services** (ADFS)
    * Resource access across traditional boundaries, allowing other organizations to access our resources without traditional security procedures.
    * Provides Single Sign-on (SSO) between directories for Web-based applications
    * Seamless, uses same credentials
* **AD Rights Management Services** (ADRMS)
    * Maintain security of data, both within and outside organization
    * Works with applications to protect data
    * Prevents, printing, forwarding, or copying by those unauthorized to do so.
    * Enforced regardless of the location of the information.
* **AD Lightweight Directory Services** (ADLDS)
    * ADDS template
    * Operates without domain related restrictions; Flexible
    * Does not have the overhead of domains and forests
    * Customizable