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


## Outside flow:

<img width="406" alt="outside flow" src="https://github.com/el-tumero/graviola/assets/73755148/718ea274-6fbf-4537-a224-4409e2844392">

- VRF Oracle
  - acts as a seed for the generation algorithm

- Onchain AI Oracle (ORA.io)
  - adds a cid of an image generated from prompt provided by the generation algorithm