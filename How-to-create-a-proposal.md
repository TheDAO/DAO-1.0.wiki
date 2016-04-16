A proposal is used to propose a transaction or to start a split of the DAO (= choosing a new curator).
This is done by calling the `NewProposal` function (link: how to call a function TODO), which has 6 parameters you need to set:

* `recipient` The recipient of the transaction. This is an address, which can only be the address of the DAO itself, the curator or an address on the whitelist `allowedRecipients`. Any other address is not allowed and will block you from creating a new proposal. The whitelist is curated by the curator, and only he can add/remove addresses to/from that list.
The only exception to this rule is a proposal for a new curator. In this case the `recipient` is the address of the new curator (typically a multi signature account of trusted people)

* `amount` The amount of Wei (` = 10^-18 Ether`) to be sent from the DAO to the recipient in the proposed transaction

* `description` A short plain text describing the proposal

* `transactionData` The data of the proposed transaction. This is used to call a certain function in the case the `recipient` is a smart contract, and optionally to provide the function parameters thereof.

* `debatingPeriod` The amount of time (in seconds!) to debate and vote on the proposal. Unless this is a proposal for a new curator, this has to be at least 2 weeks (`= 604800` seconds). For a new curator proposal the minimum is 1 week. It is suggested to have a longer debating and voting period for controversial proposals or when a high amount of ether is proposed to be transferred. The maximal debating period is 8 weeks.

* `newCurator` This is a bool which can only be `true` or `false`. This is `true` in the case this is a proposal for a new curator, `false`otherwise.

The sender of the of the transaction needs to be a DAO token holder. In the case this is a new curator proposal, the `transactionData` should be empty and the `amount` as well as the amount of ether sent sent with the transaction calling the `NewProposal` function should be zero.
For a regular proposal there is minimal proposal deposit to be paid, which can be read from the contract using the `proposalDeposit` function. The sender of the transaction can choose to pay a higher deposit. The GUI for the DAO (work in progress) will sort the proposal after there proposal deposits. Therefore this can be used to advertise or prioritize certain proposals.
The deposit is paid back when the proposal gets executed and the minimal quorum is met. Depending an the proposed amount to be transferred, this is between 20% and 53.33% of all tokens (see Eq. (1) in the white paper).

### warning:
Do not propose transactions which may throw exceptions when they get executed. This will lead to you losing your deposit to the DAO. Such proposal will be closed after a short grace period.
Also make sure that the sender is not a smart contract with a fallback function which needs more than `9000` gas to get executed. This will make it impossible to pay back the deposit and the proposal can not be executed.

