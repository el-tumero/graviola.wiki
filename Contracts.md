# Target contract structure
<img width="2628" alt="contracts flow" src="https://github.com/el-tumero/graviola/assets/73755148/be599baa-ba92-43c3-bc8a-cc8892caf0b4">

General flow:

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