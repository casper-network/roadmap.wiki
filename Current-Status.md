# Engineering Status
* Status reports are delivered weekly at 9:00 AM PT (16:00 UTC, Sydney +11, Beijing +8, Greece +3, Amsterdam +2, Onitsha +1, New York -4, Seattle -7)  
https://casperlabs.zoom.us/j/488766416 and live-streamed. 
* This update is available on YouTube at: https://youtu.be/dnSX7cel8N8
* Prior updates are available at: https://www.youtube.com/playlist?list=PL8oWxbJ-csEpezWe5KccTtOm-ZuzJP70O

## Execution
The team is working on _first_ weekly sprint of **1.3.0** release cycle (**Sprint 13.4**). Release 1.3.0 marks the third major production upgrade of the Casper protocol. The top priority is to keep Mainnet (casper network) and Testnet (capser-test network) stable. 

The goal of 1.3.0 release is to prepare a patch for **casper network** with the third round of sustainability features:

* Context state improvements 
* Network stability enhancements
* Deploy processing stabilization
* Event stream enhancements

## Release
[Tag v1.1.1](https://github.com/casper-network/casper-node/releases/tag/v1.1.1) with Rust node was cut on 19 April 2021. 


## Mainnet - Casper Network
Casper Network started on March 31th. Current [status on cpsr.live](https://cspr.live) for casper **Block Height: 52348** with **53 Validators**


## Current Focus

Performance, hardening, and production engineering work.

#### Highway
* Exclude inactive validators from the leader sequence.

#### Node - Rust
* Authenticate with validator key when connecting.
* Integration test with equivocation and upgrade.


#### Test and SRE
* Support the network and release.
* NCTL: shutdown validator node during wasm deployment.

#### Ecosystem
* Exchanges integration support.
* [GoLang SDK](https://github.com/casper-ecosystem/casper-golang-sdk) support
* JS SDK: Implement CLValue json serialization.
* Casper Signer UI/UX enhancements.
* Casper course slides and recordings.

#### Economics Research
* Formulate (and calculate) platform welfare measures.
* Investigate joint uses of spot and forward markets.

#### Contract Runtime
* Quantstamp audit remediation.


### Team & Company Update
* The zoom meeting id is [https://casperlabs.zoom.us/j/924713678](https://casperlabs.zoom.us/j/924713678).


## Governance Status
* We have adopted a Casper Enhancement Proposal (CEP) process to vet and accept important features and changes. Details of the process can be found here https://github.com/CasperLabs/ceps. 
* Meetings are Tuesday mornings @ 9 am PT. 
* Meetings are available on YouTube.
* Zoom Link: https://casperlabs.zoom.us/j/488766416 & live streamed on YouTube.
* Governance research [Repository](https://casperlabs.atlassian.net/wiki/spaces/TEMP/overview)