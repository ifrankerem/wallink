README.md: |
  # 🐋 Walrus On-Chain LinkTree  
  **A decentralized version of LinkTree — built on Sui Network and Walrus Sites**  
  *Developed by [@ifrankerem](https://github.com/ifrankerem), [@erenakay1](https://github.com/erenakay1), and [@Theedevriim](https://github.com/Theedevriim) for the Sui Hackathon.*

  ---

  ## 🌐 Overview

  **Walrus On-Chain LinkTree** is a fully decentralized LinkTree alternative where user profiles, social links, and metadata are stored **on-chain** using the **Sui blockchain** and **Walrus Sites** infrastructure.  
  Each user profile exists as an on-chain object and is accessible through a **custom SuiNS domain** or a **B36 Walrus site URL**.

  > Our goal was to demonstrate how Web3 identities and Web2-style personalization can merge seamlessly through decentralized storage.

  ---

  ## 💡 What It Does

  - Users can **create, update, and publish** their own LinkTree-like profiles directly on-chain.  
  - Each profile stores:
    - On-chain name/title  
    - Avatar CID (stored via Walrus)  
    - Bio and short description  
    - List of links (label + URL)  
    - Theme or color configuration  

  - The **frontend** (React + Vite + TypeScript) is built as a **Walrus Site**, hosted and retrieved directly from the Walrus network.  
  - Each user’s on-chain object can be viewed publicly at:
    ```
    https://<b36-oid>.trwal.app/
    ```
    or, if connected to SuiNS:
    ```
    https://<username>.trwal.app/
    ```

  ---

  ## 🧱 Architecture

  **Backend (On-chain Logic)**
  - Built using **Move** smart contracts on the Sui network.  
  - Defines a single `LinkTreeProfile` object that stores user data on-chain.  
  - Dynamic fields are used for name → object_id mappings, enabling readable resolution.

  **Frontend**
  - Developed with **React**, **Vite**, and **Mysten dApp Kit**.  
  - Allows wallet connection, profile creation, editing, and viewing.  
  - Data is retrieved through Sui RPC via the Mysten TypeScript SDK.

  **Deployment**
  - Hosted as a Walrus Site using the **site-builder CLI**.  
  - Deployed with:
    ```bash
    site-builder deploy ./dist --epochs 1
    ```
  - Configured via `ws-resources.json` and connected with SuiNS for readable names.

  ---

  ## 🔗 Core Technologies

  - **Walrus Sites** for decentralized hosting  
  - **Sui Network** for on-chain object management  
  - **Mysten dApp Kit** for wallet connection and RPC calls  
  - **Move** for smart contract logic  
  - **SuiNS** for human-readable domain integration  
  - **React + Vite + TypeScript** for the frontend  

  ---

  ## 🚀 Getting Started

  ### 1️⃣ Clone the repository
  ```bash
  git clone https://github.com/ifrankerem/walrus-onchain-linktree.git
  cd walrus-onchain-linktree
  ```

  ### 2️⃣ Install dependencies
  ```bash
  npm install
  ```

  ### 3️⃣ Run the frontend locally
  ```bash
  npm run dev
  ```

  ### 4️⃣ Build and deploy to Walrus
  ```bash
  npm run build
  site-builder deploy ./dist --epochs 1
  ```

  ---

  ## 🌍 Deployment Access

  Once deployed:
  - Access via **B36**:  
    `https://<b36-hash>.trwal.app/`
  - Access via **SuiNS name**:  
    `https://<name>.trwal.app/`

  ---

  ## 🧠 Key Learnings

  - How to build **fully on-chain dApps** using Sui and Move  
  - Integrating **decentralized hosting** with Walrus Sites  
  - Managing on-chain objects and RPC queries through Mysten SDK  
  - Using **dynamic fields** for object resolution and **SuiNS** for human-readable identities  
  - Deploying decentralized frontends directly to **TRWal Portal**

  ---

  ## 🧩 Future Improvements

  - Multi-profile management per wallet  
  - Customizable themes and on-chain settings  
  - zkLogin integration for non-wallet users  
  - Sponsored transactions via Enoki SDK  
  - Flatland-style dynamic routing for every object  

  ---

  ## 📜 License

  This project was developed for the **Sui Hackathon**.  
  It is open for educational and portfolio use — feel free to explore and learn.

  ---

  🧑‍💻 *Developed with care by [@ifrankerem](https://github.com/ifrankerem), [@erenakay1](https://github.com/erenakay1), and [@Theedevriim](https://github.com/Theedevriim)*
