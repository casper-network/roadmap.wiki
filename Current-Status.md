# Engineering Status
* Status reports are delivered weekly at 9:00 AM PT (16:00 UTC, Sydney +11, Beijing +8, Greece +3, Amsterdam +2, Onitsha +1, New York -4, Seattle -7)  
https://casperlabs.zoom.us/j/488766416 and live-streamed. 
* This update is available on YouTube at: https://youtu.be/dnSX7cel8N8
* Prior updates are available at: https://www.youtube.com/playlist?list=PL8oWxbJ-csEpezWe5KccTtOm-ZuzJP70O

## Execution
The team is wrapping up the _fifth_ weekly sprint of **1.3.x** release cycle and entering the integration testing phase. Release 1.3.x marks the third major production upgrade of the Casper protocol. The top priority is to keep Mainnet (casper network) and Testnet (capser-test network) stable. 

The goal of 1.3.x release is to prepare a patch for **casper network** with the third round of sustainability features:

* Context state improvements 
* Network stability enhancements
* Deploy processing stabilization
* Event stream enhancements

## Release
* [Tag v1.2.0](https://github.com/casper-network/casper-node/releases/tag/v1.2.0) with Rust node was cut on the 13th of May 2021.
* V1.2.0 upgrade to Testnet has been successfully activated as of 19th of May 2021
* V1.2.0 upgrade to Mainnet has been successfully activated as of 28th of May 2021, the technical release notes are now available at - 
  [Release notes 1.2.0](https://medium.com/casper-association/technical-release-notes-and-changelog-for-1-2-0-26bbe921ab51) 


## Mainnet - Casper Network
Casper Network started on March 31th. Current [status on cspr.live](https://cspr.live) for casper **Block Height: 98,270** with **87 Validators** and **3,708,887,647 total stake bonded**


## Current Focus

Performance, hardening, and production engineering work.

#### Highway
* [Design compressed sequence number diff-based panoramas.](https://github.com/casper-network/casper-node/issues/1527).
* [Implement CEP 48: New synchronizer](https://github.com/casper-network/casper-node/issues/1448)

#### Node - Rust
* [Fix SSE server tests](https://github.com/casper-network/casper-node/issues/1591)
* [Enhance deploy acceptor to validate associated keys ](https://github.com/casper-network/casper-node/issues/1441)

#### Test and SRE
* Support the network and release.
* NCTL: extension and support.

#### Ecosystem
* Exchanges integration support.
* [JS SDK](https://github.com/casper-ecosystem/casper-client-sdk): [Community PR with 1.5.0 up for review](https://github.com/casper-ecosystem/casper-client-sdk/issues/43)
* Casper Signer UI/UX enhancements and Quantstamp audit remediation.
* Casper course slides and recordings.

#### Contract Runtime
* Quantstamp audit remediation.
* [Local keys](https://github.com/casper-network/casper-node/issues/1420)

#### Economics Research
* Continued work on gas costs accounting.
* Overview of auction format choice.


#### DEVxDAO Update
* https://www.devxdao.com/
* Community meetings are Tuesday morning @ 10 am PT.
* Meeting link: https://jitsi.devdao.ch/dao

### Community projects
* https://cspr.live/
* https://casperstats.io/
* https://csprstats.com/

### Team & Company Update
* The zoom meeting id is [https://casperlabs.zoom.us/j/924713678](https://casperlabs.zoom.us/j/924713678).


## Governance Status
* We have adopted a Casper Enhancement Proposal [CEP](https://github.com/casper-network/ceps) process to vet and accept important features and changes. Details of the process can be found here https://github.com/CasperLabs/ceps. 
* Meetings are Tuesday mornings @ 9 am PT. 
* Meetings are available on YouTube.
* Zoom Link: https://casperlabs.zoom.us/j/488766416 & live streamed on YouTube.
* Governance research [Repository](https://casperlabs.atlassian.net/wiki/spaces/TEMP/overview)