# Target contract structure
<img width="2628" alt="contracts flow" src="https://github.com/el-tumero/graviola/assets/73755148/be599baa-ba92-43c3-bc8a-cc8892caf0b4">

## General (inside) flow:

- GraviolaToken (ERC20) 
  - acts as a fee required to generate token from GraviolaCollection (ERC721)
  - acts as a source of voting power on words voting coordinated by GraviolaSeasonsGovernor contract

- GraviolaSeasonsGovernor
  - adds words to GraviolaArchive contract (words storage)

- GraviolaArchive
  - shares data about seasons (for GraviolaGenerator and GraviolaSeasonsGovernor)
  - shares words to GraviolaGenerator for generating collection tokens (ERC721)

- GraviolaGenerator
  - mints new collection tokens
  - adds metadata for tokens


## Outside flow

<img width="406" alt="outside flow" src="https://github.com/el-tumero/graviola/assets/73755148/718ea274-6fbf-4537-a224-4409e2844392">

- VRF Oracle
  - acts as a seed for the generation algorithm

- Onchain AI Oracle (ORA.io)
  - adds a cid of an image generated from prompt provided by the generation algorithm

# Graviola Seasons Governor

It's special module for voting on words (candidates). Voting power is determined based on the amount of owned tokens (GraviolaToken) during snapshot (ERC20Votes).

NOTE: candidate is a word written in lower case letters (a-z), max 32 chars, encoded as uint256 (as in contracts/src/utils/BytesConverter.sol)

## Write functions:

```solidity
function addCandidate(uint256 word) external;
```
- adds candidate to the candidates collection


```solidity
function upvoteCandidate(uint256 word) external;
```
- adds value that is equal voting power to the candidate score 


```solidity
function downvoteCandidate(uint256 word) external;
```
- subtracts value that is equal voting power from the candidate score


```solidity
function undoVoteCandidate(uint256 word) external;
```
- removes voter's any contribution for specified candidate


```solidity
function promoteCandidate(uint256 word) external;
```
Candidates list is limited to 100 candidates. Candidates collection has unlimited size. This function was created for case when candidate in the list has less votes then some candidate outside the list  
