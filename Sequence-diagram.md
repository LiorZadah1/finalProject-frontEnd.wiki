![image](https://github.com/LiorZadah1/finalProject-frontEnd/assets/127761096/2a3f5336-9564-46e1-943e-751430dfe88a)

# Explanation:
## Objects (Actors):

### Admin:
The Admin is responsible for initializing the voting process on the blockchain system. This is typically an authoritative entity or individual who has the credentials and permission to deploy smart contracts to the blockchain network.

### Voter:
The Voter is an individual who has the right to cast a vote in the system. Voters are the primary users of the voting system, and their identity must be verified before they are allowed to vote to ensure the integrity of the voting process.

### Registration Authority:
The Registration Authority is responsible for verifying the identity of voters. This can be an automated system or a group of individuals who ensure that only eligible voters can register to cast their vote. It acts as a gateway to prevent fraudulent or duplicate voting.

### Blockchain:
The Blockchain is the underlying technology that ensures the security, transparency, and immutability of the voting process. It is where the smart contracts are deployed and executed, and where votes are recorded.

### Public:
The Public represents everyone who has access to the results of the vote but may not be directly involved in the voting process itself. In the context of a blockchain, this often means that the results are available for verification by anyone to ensure transparency.


## Connections (Interactions):
### Admin to Blockchain: "Deploy Voting Contract":
This interaction involves the Admin deploying the smart contract to the blockchain, which will govern the rules, procedures, and recording of votes.

### Voter to Registration Authority: "Request to Register":
Here, the Voter requests the Registration Authority to register for voting. This step is crucial for verifying the Voter's 
eligibility to participate.

### Registration Authority to Blockchain: "Verify & Register Voter":
After verifying the Voter's identity and eligibility, the Registration Authority sends a message to the blockchain to register the Voter. This action often includes adding the Voter's credentials to the smart contract.

### Voter to Blockchain: "Cast Vote":
The Voter casts their vote through the blockchain system. This action involves creating a transaction that interacts with the smart contract to record 
the Voter's choice.

### Blockchain to Voter: "Confirm Vote":
Once the vote is cast, the Blockchain sends a confirmation back to the Voter. This ensures the Voter that their vote has been securely recorded.

### Blockchain to Admin: "Tally & Close Voting":
After the voting period ends, the Blockchain tallies all votes and closes the voting process. This may be an automatic process governed by the smart contract, which executes upon a certain condition, such as the end of the voting period.

### Blockchain to Public: "Announce Results":
Finally, the results of the voting process are announced to the Public. Because the results are recorded on the blockchain, they are tamper-proof and can be independently verified by anyone