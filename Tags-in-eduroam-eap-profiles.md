# Tags in eduroam eap-profiles

More explained tag list can be found in [this RFC](https://tools.ietf.org/html/draft-winter-opsawg-eap-metadata-02)

Tags are structured in nested XML order, number in brackets indicates how often the tag can occur 
- (1) AuthenticationMethods
    - (1..*) AuthenticationMethod: specifies properties of authentication method for EAPIdentityProvider
        - (1) EAPMethod: enumerated integer of the EAP method identifier, assigned by IANA (https://www.iana.org/assignments/eap-numbers/eap-numbers.xhtml#eap-numbers-4)
        - (0..1) ServerSideCredential: defines how the server authenticates to the peer
            - (0..*) CA: Certificate Authority which signes the expected server certificate; SHOULD contain a self-signed root CA certificate and COULD contain intermediate certificates
            - (0..*) ServerID: expected server name in the used X.509 certificate
        - (0..1) ClientSideCredential: defines how the peer authenticates to the server
            - (0..1) allow-save: specifies if the credentials should be stored permanently on the device
            - (0..1) AnonymousIdentity: identity used outside tunneled EAP
            - (0..1) UserName: username which should be used for authentication, for tunneled EAP this field should only be used in the InnerAuthenticationMethod 
            - (0..1) ClientCertificate: holds a X.509 certificate and private key; key can be protected by the following Passphrase field
            - (0..1) Passphrase: contains passphrase needed for the ClientCertificate
            - (0..1) Password: contains user password or otherwise secret key needed for authentication
            - (0..1) PAC: Protected Access Credential typically used in EAP-FAST and TEAP
            - (0..1) ProvisionPAC: boolean which indicates whether a PAC should be provisionised on the first connection
            
        - (0..*) InnerAuthenticationMethod: can contain all fields of AuthenticationMethod except 'InnerAuthenticationMethod'
            - (0..1) EAPMethod: see above
            - (0..1) ServerSideCredential: see above
            - (0..1) ClientSideCredential: see above
            - (0..1) NonEAPAuthMethod: mutual exclusive with EAPMethod; contains enumerated integer which points to a authentication method not based on EAP

- (0..1) CredentialApplicability: not mentioned in the rfc draft but still used in many eap-configs
    - (0..*) IEEE80211:
        - (0..1) SSID 
        - (0..1) MinRSNProto
        - (0..1) ConsortiumOID

- (1) ProviderInfo: as it's not mentioned in the draft it's unclear how often these child tags can occur. But most of the tags are by nature (0..1)
    - (0..1) DisplayName
    - (0..1) Description
    - (0..*) ProviderLocation
    - (0..1) ProviderLogo
    - (0..1) TermsOfUse
    - (0..1) Helpdesk
        - (0..1) EmailAddress
        - (0..1) WebAdress
        - (0..1) Phone

