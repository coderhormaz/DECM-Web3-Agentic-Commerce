# DECM: Web3 Agentic Commerce

DECM (Decentralized Efficiency Commerce Model) is a research project that combines Solidity smart contracts for a tokenised marketplace with a Python simulation of AI buyer and seller agents. It follows the simulation protocol of a paper by Pranesh P. Naik and Dr. G. T. Thampi, using settings for the Monad testnet instead of Polygon Mumbai. It is for students and researchers studying agentic commerce, on-chain governance and decentralised identity (DID).

The repository has no web interface. The results included here come from offline simulation, not from transactions on a live network.

## Features

**Smart contracts**

- `DECMCore`: an ERC-1155 marketplace where registered agents propose deals, an evaluator contract approves or rejects them, and approved deals transfer the tokens. It also handles disputes and records gas and estimated carbon figures
- `DECMGovernance`: proposals with one vote per approved voter and a quorum that moves between 20% and 60% with recent turnout
- `DECMIdentity`: a registry of DID document hashes and trust levels, managed by the contract owner
- `MockAgenticAI`: a rule-based stand-in for an AI evaluator, with a fixed decision, price adjustment and confidence

**Python simulation**

- 100 buyer and 100 seller agents that pick a pricing strategy with Q-learning rules, or ask a local Llama 3 model through Ollama if you turn it on
- An off-chain deal evaluator with price, identity and carbon checks
- Four phases: a Web 2.0 baseline, full DECM, no AI, and a rule-based bot
- Monte Carlo runs, stress scenarios, statistical tests, charts and report generation

## How it works

The full DECM phase of the simulation runs like this:

```mermaid
flowchart LR
    A[Transaction seeds] --> B[Buyer and seller agents]
    B --> C[Deal evaluator]
    C --> D[Simulated execution]
    D --> E[Metrics per transaction]
    E --> B
    E --> F[Monte Carlo aggregate]
    F --> G[Tables, charts and reports]
```

By default the simulation runs offline. Gas, delay and dispute values come from random distributions, and the metrics cover five areas: transactional, computational, governance, cognitive and environmental. The contracts are a separate part with their own tests.

### Reading the results

The `data/results` folder holds 30 runs of 10,000 transactions for each of the four phases, plus tables, charts and reports. Keep these points in mind when you use them:

- The baseline is generated from average values taken from the paper. It is not measured.
- Some differences between phases are set in the code. Dispute rates are fixed at 1.2% for full DECM, 2% for the rule-based bot and 3% without AI. Delay is multiplied by 1.3 for the bot and 1.6 without AI, and negotiation rounds in those two phases are drawn from preset averages.
- The prices agents choose affect only the number of negotiation rounds. Deal prices come from the seed data and the evaluator.
- Deals that the evaluator rejects are still counted in the metrics.
- Cost, energy and carbon are estimates calculated from simulated gas.

The results show how the model behaves under these assumptions. They are not a benchmark of Monad or of a live marketplace.

## Tech stack

| Part | Used |
| --- | --- |
| Smart contracts | Solidity 0.8.24, OpenZeppelin Contracts 5, Hardhat 2 |
| Simulation | Python 3, NumPy, pandas, SciPy, psutil |
| Optional AI model | Llama 3 through Ollama's HTTP API |
| Optional chain access | web3.py, Monad testnet (chain ID 10143) |
| Charts and reports | Matplotlib, seaborn, docx for Node.js |

## Getting started

You need Node.js, npm and Python 3.

```bash
git clone https://github.com/coderhormaz/DECM-Web3-Agentic-Commerce.git
cd DECM-Web3-Agentic-Commerce
```

### Contracts

```bash
npm install
npx hardhat compile
npx hardhat test
```

The test file has 17 test cases. Use `npx hardhat test`, because `npm test` is only a placeholder.

To deploy to the Monad testnet, set `PRIVATE_KEY` and run:

```bash
npx hardhat run scripts/deploy.js --network monadTestnet
```

### Simulation

```bash
pip install -r requirements.txt
python -m scripts.simulate                # one run of all four phases
python -m scripts.monte_carlo --runs 5    # several runs, 30 by default
python -m scripts.robustness              # stress scenarios
python -m scripts.generate_report         # tables, charts and text report
```

These commands overwrite files in `data/results`. Add `--use-llm` to the first two to use Ollama. If Ollama is not available, the agents fall back to the built-in rules.

### Environment variables

The default offline simulation needs none of these. They can be set in a `.env` file.

| Variable | What it is for | Required |
| --- | --- | --- |
| `PRIVATE_KEY` | Test wallet for deployment and `--use-chain` | For chain use |
| `MONAD_TESTNET_RPC` | RPC endpoint for the Python scripts | No, has a default |
| `CHAIN_ID` | Chain ID for the Python scripts | No, defaults to `10143` |
| `OLLAMA_BASE_URL` | Ollama address | No, defaults to `http://localhost:11434` |
| `OLLAMA_MODEL` | Ollama model name | No, defaults to `llama3` |

## Project structure

```text
contracts/       Marketplace, governance, identity and mock evaluator contracts
test/            Hardhat tests
agents/          Python agents, evaluator, reward function, DID and catalogue modules
scripts/         Deployment, simulation, analysis and report scripts
data/seeds.csv   10,000 transaction seeds
data/results/    Simulation output, tables, charts and reports
```

## Research paper

The model comes from "Leveraging Web 3.0 Technologies to Achieve Efficient Digital Commerce: Structural Design, Consequences, and Role of Agentic AI" by Pranesh P. Naik and Dr. G. T. Thampi (TSEC, Mumbai). A copy is included as a [PDF](Leveraging%20Web%203.0%20Technologies%20to%20Achieve%20Efficient%20Digital%20Commerce%20%283%29.pdf). The paper describes simulations on Polygon Mumbai, and the code here is a separate implementation with settings for Monad.

## Limitations

- `DECMCore` records prices but does not move any payment. Only the ERC-1155 tokens change hands.
- The contract calls its evaluator in the same transaction, so the off-chain Python evaluator is not connected to it. Only the mock evaluator is included.
- A deal is proposed and completed in one transaction, so the on-chain delay value is always zero.
- Governance can change `DECMCore` settings only after ownership of `DECMCore` is moved to it, which the deploy script does not do. The base fee, gas limit and carbon threshold are stored but not applied to deals.
- `--use-chain` is unfinished. It does not register agents or mint tokens first, so deals fail on a fresh deployment and fixed fallback values are recorded.
- The stress scenarios stop after 2,000 transactions, which is when agent dropout is set to begin, so dropout does not take effect by default.
- The DID and product catalogue modules are not used by the simulation yet.
- No licence file has been added yet.

## Possible improvements

- Add the agent registration and minting steps needed for real testnet runs
- Connect the Python evaluator through an asynchronous request and callback
- Add payment settlement to the marketplace contract
- Start agent dropout earlier in the stress scenarios and report approved deals separately
- Use the DID and catalogue modules in the simulation
- Remove unused Python packages such as LangChain and CodeCarbon from `requirements.txt`

## Author

Built by [Hormaz Daruwala](https://hormazdaruwala.com) ([@coderhormaz](https://github.com/coderhormaz)). The DECM model and paper are by Pranesh P. Naik and Dr. G. T. Thampi.
