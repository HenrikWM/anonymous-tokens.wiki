Health authorities are trying to respond to the COVID-19 pandemic in multiple ways, among which is using smartphones to trace close contacts. The idea is that one could alert contacts in case of possible risk of infection. The dominant solution is the Google/Apple Exposure Notification System (ENS), which in part is largely based on the [DP^3T initiative](https://github.com/DP-3T). In ENS, phones within range exchange short codes. In case of infection, the health authorities can provide a person with an upload code, which enables the patients to upload seeds for all codes sent from their handset anonymously. Other handsets can access these seeds, expand the codes, and check for overlap with their own records. DP^3T did not detail how the upload codes should be distributed. Some countries have central infrastructures containing test results, and are thus able to automatically provide the smartphone apps with upload tokens following authentication against said infrastructure.

## Implementing Privacy Pass in Smittestopp
As the [Norwegian Institute for Public Health (FHI) announced their initial plans](https://www.fhi.no/om/smittestopp/digital_smittesporing/#torsdag-15-oktober-2020-status-for-uka) for a new version of Smittestopp (litt. translation: "Infection stop"), [Eivind Arvesen](https://github.com/EivindArvesen) raised the question of whether the suggested token system would make it possible to trace users. After having verified that this indeed could be the case, [Tjerand Silde](https://tjerandsilde.no) and [Martin Strand](https://github.com/martstr) wrote a note ([Norwegian text only](https://github.com/folkehelseinstituttet/Fhi.Smittestopp.Documentation/issues/4#issue-736113110)) describing how anonymous tokens could be used to improve privacy while providing the same functionality as the suggested token system. The improved version is inspired by [Privacy Pass](https://privacypass.github.io), designed for anonymous web-browsing. Based on the above note, FHI encouraged a pull request to the official project. [Henrik Walker Moe](https://github.com/HenrikWM) then joined the team in order to write a simplified Privacy Pass implementation as a re-usable Open Source project.

Using the roles of Smittestopp and [our notation for Privacy Pass](https://github.com/HenrikWM/anonymous-tokens/wiki/Privacy-Pass), this is how one could use anonymous tokens in order to ensure that uploads are private. Note that tokens could still be correlated using timings, so authorities should refrain from extensive logging of requests.

The sequence of anonymous tokens in Smittestopp will be (cf. [Introduction to Privacy Pass](https://github.com/HenrikWM/anonymous-tokens/wiki/Introduction-to-Privacy-Pass)):
1. FHI generates public and private keys, and distributes the private key _k_ to Fhi.Smittestopp.Backend and Fhi.Smittestopp.Verification.
2. Fhi.Smittestopp.App generates a request _P_, and lets the user identify itself against Fhi.Smittestopp.Verification.
3. Fhi.Smittestopp.Verification verifies the infection status, and generates the response (_Q_, _c_, _z_), where the latter two constitute the transcript of the zero-knowledge proof of correctness.
4. Fhi.Smittestopp.App verifies the proof, generates the tuple (_t_, _W_) and submits it to Fhi.Smittestopp.Backend.
5. Fhi.Smittestopp.Backend verifies that _W_ is generated from _t_ and signed with the secret key _k_. It then stores _t_ for as long as _k_ is valid.

We believe that this work should be readily available for other countries' COVID-19 apps as well.

## Implementation choices
The following have been chosen to instantiate the system
* Elliptic curve library: [Bouncy Castle](http://www.bouncycastle.org/csharp/)
* Hash function: SHA256
* Elliptic curve: NIST curve P-256