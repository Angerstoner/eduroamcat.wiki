Tags are structured in nested XML order, number in brackets indicates how often the tag can occur 
- (1) AuthenticationMethods
    - (1) EAPMethod: 
    - (0..1) ServerSideCredential
        - (0..*) CA: 
        - (0..*) ServerID
    - (0..1) ClientSideCredential
        - (0..1) allow-save
        - (0..1) AnonymousIdentity
        - (0..1) UserName
        - (0..1) ClientCertificate
        - (0..1) Passphrase
        - (0..1) Password
        - (0..1) PAC
        - (0..1) ProvisionPAC
         
    - (0..*) InnerAuthenticationMethod
        - (0..1) EAPMethod
        - (0..1) ServerSideCredential
        - (0..1) ClientSideCredential
        - (0..1) NonEAPAuthMethod

- (0..1) CredentialApplicability: not mentioned in the rfc draft but still used in many eap-configs
    - (0..*) IEEE80211:
        - (0..1) SSID 
        - (0..1) MinRSNProto
        - (0..1) ConsortiumOID

- (1) ProviderInfo: as it's not mentioned in the draft it's unclear how often these child tags can occur. But most of the tags are by nature (0..1), 
    - (0..1) DisplayName
    - (0..1) Description
    - (0..*) ProviderLocation
    - (0..1) ProviderLogo
    - (0..1) TermsOfUse
    - (0..1) Helpdesk
        - (0..1) EmailAddress
        - (0..1) WebAdress
        - (0..1) Phone

