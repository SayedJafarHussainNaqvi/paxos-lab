# Paxos Lab

A JavaScript-based learning project exploring the Paxos consensus protocol, quorum behaviour, proposer failures, network partitions, and safety assumptions.

## Requirements

- Node.js
- npm

## Setup

Clone or download the repository, then run:

```bash
npm install
## Run the scenarios

npm start
npm run failure
npm run proposers
npm run partial
npm run preserve
npm run multi
npm run partition
npm run majority-loss
npm run state-loss
npm run quorum-error
npm run hardening

## Topics explored

- Basic Paxos proposal and acceptance
- Quorum requirements
- Competing proposers
- Previously accepted value preservation
- Network partitions and acceptor failures
- State loss and quorum misconfiguration
- Basic hardening checks

## Learning note

This is an educational simulation. Its behaviour depends on the implementation and assumptions represented in the code.
