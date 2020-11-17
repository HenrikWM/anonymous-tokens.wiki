As the [Norwegian Institute for Public Health (FHI) announced their initial plans](https://www.fhi.no/om/smittestopp/digital_smittesporing/#torsdag-15-oktober-2020-status-for-uka) for a new version of Smittestopp, [Eivind Arvesen](https://github.com/EivindArvesen) raised the question of whether the suggested token system would make it possible to trace users. Smittestopp 2 will be using the Google/Apple Exposure Notification System (ENS), which in part is largely based on the [DP^3T initiative](https://github.com/DP-3T). In private conversation, DP^3T's [Kenny Paterson](https://appliedcrypto.ethz.ch/people/kenny-paterson.html) confirmed that the uploads should be anonymous. As a consequence, [Tjerand Silde](https://tjerandsilde.no) and [Martin Strand](https://github.com/martstr) wrote a note describing how Privacy Pass could be used to improve privacy while providing the same functionality as the suggested token system.

TODO: Name roles in Smittestopp, connect to roles in Privacy Pass.

Based on the above work, FHI encouraged a pull request to the official project. [Henrik Walker Moe](https://github.com/HenrikWM) then joined the team in order to write production-level code, which was beyond the current skill-set of Tjerand and Martin.

## Implementation choices
The following have been chosen to instantiate the system
* Elliptic curve library: [Bouncy Castle](http://www.bouncycastle.org/csharp/)
* Hash function: SHA256
* Elliptic curve: (Currently) Koblitz curve secp256k1, to be replaced with djb's Curve25519.