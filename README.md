# Repositório de Links Úteis para Polkadot e Blockchain

Este repositório foi cuidadosamente curado para auxiliar nos seus estudos de Polkadot e Blockchain, abrangendo desde conceitos fundamentais até tópicos mais avançados e ferramentas práticas.

---

## 1. Fundamentos e Comparativos de Blockchain

### Comparativos de Ecossistemas
* **Polkadot vs. Cosmos:** Uma análise aprofundada das arquiteturas e filosofias de Polkadot e Cosmos, essenciais para entender as diferentes abordagens de escalabilidade e interoperabilidade.
    * [Polkadot Wiki: Learn Comparisons Cosmos](https://wiki.polkadot.com/learn/learn-comparisons-cosmos)

### Whitepapers Essenciais
* **Bitcoin Whitepaper:** O documento seminal que introduziu o conceito de criptomoeda e a blockchain.
    * [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)
* **Ethereum Yellow Paper:** Uma especificação técnica detalhada do protocolo Ethereum.
    * [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf)
* **Polkadot JAM Gray Paper:** Documento que descreve a arquitetura e os princípios do Polkadot Joint-Accumulation Machine (JAM).
    * [Polkadot JAM Gray Paper](https://graypaper.com/)

### Teoria dos Jogos Algorítmica
* **Teoria dos Jogos Algorítmica:** Coleção de vídeos que introduzem a teoria dos jogos no contexto de algoritmos, crucial para entender a segurança e o incentivo em sistemas descentralizados.
    * [Playlist Teoria dos Jogos Algorítmica (Canal 1)](https://www.youtube.com/playlist?list=PLcrc6i6xwaQQGOK095_Im781aFOQ1BFix)
    * [Playlist Teoria dos Jogos Algorítmica (Canal 2)](https://www.youtube.com/playlist?list=PLEGCF-WLh2RJBqmxvZ0_ie-mleCFhi2N4)
    * [Playlist Teoria dos Jogos Algorítmica (Canal 3)](https://www.youtube.com/playlist?list=PLEGCF-WLh2RI77PL4gwLld_OU9Zh3TCX9)

### Livros e Conceitos Teóricos
* **"Especificando Sistemas" por Leslie Lamport:** Uma obra fundamental sobre a especificação formal de sistemas, relevante para o design de protocolos robustos.
    * [Livro "Especificando Sistemas"](https://lamport.azurewebsites.net/tla/book-21-07-04.pdf)

---

## 2. Consenso e Mecanismos de Segurança

### Introdução a Proof of Stake (PoS)
* **Ouroboros: A Provably Secure Proof-of-Stake:** Vídeo explicando o protocolo Ouroboros, um dos primeiros modelos de PoS com segurança comprovada [00:03:51].
    * [Ouroboros: A Provably Secure Proof-of-Stake](https://youtu.be/Nlmv4fg4NQk?si=6DXR5txphQpmR1K7&t=231)
* **Polkadot Consensus - Part 1: Introduction:** Uma introdução ao mecanismo de consenso de Polkadot.
    * [Polkadot Consensus: Part 1 - Introduction](https://polkadot.com/blog/polkadot-consensus-part-1-introduction/)
* **PoW vs PoS por Charles Hoskinson:** Discussão sobre as diferenças entre Proof of Work e Proof of Stake por Charles Hoskinson [00:01:42].
    * [PoW vs PoS por Charles Hoskinson](https://www.youtube.com/live/lMZ1xQzWtl4?si=ssf7ZW37LsERs1c5&t=102)

### Algoritmos Criptográficos
* **Site Explicando SHA256:** Recurso detalhado sobre o funcionamento do algoritmo de hash SHA256.
    * [Site SHA256 Algorithm](https://sha256algorithm.com/)
* **Vídeo Explicando SHA256:** Explicação visual de como o algoritmo SHA256 funciona.
    * [Vídeo Explicando SHA256](https://www.youtube.com/watch?v=f9EbD6iY9zI)

### Segurança e Reorganizações de Blocos
* **Incidentes Catastróficos em Blockchains (Lista):** Uma lista de incidentes notáveis de reorganizações de blocos e ataques em blockchains não permissionadas.
    * [Bitcoin 2010 - 53 blocos reorganizados](https://en.bitcoin.it/wiki/Value_overflow_incident)
    * [Bitcoin 2013 - 23 blocos reorganizados](https://en.bitcoin.it/wiki/BIP_0050)
    * [Ethereum 2016 - Ataque DoS](https://blog.ethereum.org/2016/09/22/ethereum-network-currently-undergoing-dos-attack)
    * [Polkadot 2021 - Fork temporário](https://polkadot.com/blog/a-polkadot-postmortem-24-05-2021/)
    * [Solana 2023 - 19 horas sem blocos + reorg](https://www.helius.dev/blog/solana-outages-complete-history#large-block-overwhelms-turbine-february-2023)

---

## 3. Desenvolvimento e Infraestrutura de Blockchain

### Programação e Referências Bitcoin
* **Exemplo de Programação no Bitcoin:** Um vídeo que demonstra como programar no ambiente Bitcoin.
    * [Exemplo de programação no Bitcoin](https://www.youtube.com/watch?v=0LSd8g8S06c)
* **Bitcoin Block Chain Reference:** Documentação de referência para a cadeia de blocos do Bitcoin.
    * [Bitcoin Developer Reference: Block Chain](https://developer.bitcoin.org/reference/block_chain.html#target-nbits)
* **Bitcoin Core POW Implementation:** Código-fonte da implementação do Proof of Work no Bitcoin Core.
    * [GitHub: bitcoin/bitcoin src/pow.cpp](https://github.com/bitcoin/bitcoin/blob/v30.0rc2/src/pow.cpp#L161-L171)

### Gerenciamento de Nonces
* **Gerenciamento de Nonces por Andreas Antonopoulos e Gavin Wood:** Capítulo do Ethereum Book sobre o gerenciamento de nonces em transações.
    * [GitHub: ethereumbook - The Transaction Nonce](https://github.com/ethereumbook/ethereumbook/blob/develop/06transactions.asciidoc#the-transaction-nonce)
* **Condições para Full-Nodes Aceitar/Rejeitar Transações:** Documentação sobre como os full-nodes OpenEthereum gerenciam a fila de transações pendentes.
    * [OpenEthereum: Transactions Queue](https://openethereum.github.io/Transactions-Queue)
* **Relato de Desafios e Soluções (Analog Timechain):** Um relato prático sobre os desafios e soluções no gerenciamento de nonces na Analog Timechain.
    * [GitHub: Analog-Labs/timechain - Issue Comment](https://github.com/Analog-Labs/timechain/issues/1003#issuecomment-2344880714)

### Nós e Infraestrutura Polkadot
* **Doc de Configuração de um Nó Polkadot:** Documentação oficial para configurar um nó completo na rede Polkadot.
    * [Docs Polkadot: Setup Full Node](https://docs.polkadot.com/infrastructure/running-a-node/setup-full-node/)
* **Light client Openethereum (Depreciado):** Código-fonte do cliente leve Openethereum (nota: este projeto está depreciado).
    * [GitHub: openethereum/openethereum](https://github.com/openethereum/openethereum)

### Merkle Trees e Estruturas de Dados
* **Site para Visualização do Merkle Root:** Uma ferramenta interativa para entender como as Merkle Trees funcionam.
    * [Blockchain Academy: Merkle Tree](https://blockchain-academy.hs-mittweida.de/merkle-tree/)
* **NOMT - Solução de Merkle Trie Binária (Polkadot):** Repositório de uma solução de Merkle Trie binária em desenvolvimento para Polkadot.
    * [GitHub: thrumdev/nomt](https://github.com/thrumdev/nomt)

### Armazenamento Descentralizado
* **IPFS - Protocolo de Armazenamento de Dados Descentralizada:** Informações sobre o InterPlanetary File System, uma rede para armazenamento e compartilhamento de dados descentralizados.
    * [IPFS Tech](https://ipfs.tech/)

---

## 4. Ecossistema Polkadot e Web3

### Governança e Programas
* **Polkadot OpenGov:** Artigo que explica a próxima geração de governança descentralizada da Polkadot.
    * [Medium: Polkadot OpenGov](https://medium.com/polkadot-network/gov2-polkadots-next-generation-of-decentralised-governance-4d9ef657d11b)
* **Atualizações de Protocolo da Polkadot via Referendo:** Exemplos de referendos on-chain para atualizações de protocolo.
    * [Polkassembly: Polkadot Referenda](https://polkadot.polkassembly.io/referenda)
* **Salário dos Core-Dev da Polkadot:** Discussão e aprovação de salários para desenvolvedores via referendo on-chain.
    * [GitHub: polkadot-fellows/RFCs - Pull Request 50](https://github.com/polkadot-fellows/RFCs/pull/50)
    * [Polkadot-Fellows: RFCs - Approved 0050](https://polkadot-fellows.github.io/RFCs/approved/0050-fellowship-salaries.html)
* **Polkadot Thousand Validators Programme:** Programa para apoiar a descentralização da rede Polkadot.
    * [Polkadot Blog: Thousand Validators Programme](https://polkadot.com/blog/supporting-decentralization-join-the-polkadot-thousand-validators-programme/)
* **Recompensas para Desenvolvedores:** Polkadot oferece recompensas para desenvolvedores que resolvem issues no GitHub.
    * [GitHub: paritytech/substrate - Pull Request 14343 Issue Comment](https://github.com/paritytech/substrate/pull/14343#issuecomment-1676725623)
* **GitHub do Grants da Polkadot (Polkadart):** Exemplo de aplicação para grants, especificamente para o projeto Polkadart.
    * [GitHub: w3f/Grants-Program - Polkadart](https://github.com/w3f/Grants-Program/blob/master/applications/Polkadart.md)

### Ferramentas e Projetos do Ecossistema
* **XCLAIM:** Projeto relacionado a interoperabilidade e garantias.
    * [XCLAIM](https://www.xclaim.io/)
* **Nakaflow:** Plataforma para análise e visualização do ecossistema.
    * [Nakaflow Website](https://nakaflow.io/)
* **Calculadora de Coeficiente Nakamoto:** Ferramenta para calcular o Coeficiente Nakamoto, uma métrica de descentralização.
    * [GitHub: xenowits/nakomoto-coefficient-calculator](https://github.com/xenowits/nakomoto-coefficient-calculator)
    * [Razão da Remoção da Ethereum Mainnet](https://github.com/xenowits/nakomoto-coefficient-calculator/pull/52)
* **Serviço de Arbitragem Descentralizada On-chain:**
    * [Kleros](https://kleros.io/)

### Segurança e Privacidade
* **Protocolo de Embaralhamento de Dados (Tornado Cash Whitepaper):** Whitepaper sobre um protocolo de privacidade para transações.
    * [Tornado Cash Whitepaper](https://berkeley-defi.github.io/assets/material/Tornado%20Cash%20Whitepaper.pdf)

---

## 5. Wallets e Gerenciamento de Chaves

### Hot Wallets
* **MetaMask:** Wallet amplamente utilizada para interagir com aplicações descentralizadas na Ethereum e outras redes compatíveis.
    * [MetaMask](https://metamask.io/)

### Cold Wallets e Soluções Air-Gapped
* **Bitaddress.org:** Site para geração de cold wallets (geração de chaves offline).
    * [Bitaddress.org](https://www.bitaddress.org/)
* **Parity Signer (Air-Gapped Crypto Wallet):** Uma solução de cold wallet air-gapped para Polkadot e Substrate.
    * [GitHub: novasamatech/parity-signer](https://github.com/novasamatech/parity-signer)
    * [Vault: Nova SAMA](https://vault.novasama.io/)

### Shamir's Secret Sharing
* **Repositório Banana Split:** Implementação de Shamir's Secret Sharing, um método para dividir uma chave secreta em várias partes.
    * [GitHub: paritytech/banana_split](https://github.com/paritytech/banana_split)

---

## 6. Tópicos Avançados e Desenvolvimento Rust

### Aprofundamento em Substrate/Polkadot
* **Substrate Storage Deep Dive (Shawn Tabrizi):** Artigos e insights de um core-dev da Polkadot sobre o armazenamento em Substrate.
    * [Shawn Tabrizi Blog: Substrate Storage Deep Dive](https://www.shawntabrizi.com/blog/substrate/substrate-storage-deep-dive/)

### Rust na Web3 e Além
* **Documentação do Rust:** Recurso essencial para aprender a linguagem de programação Rust, fundamental para o desenvolvimento em Polkadot/Substrate.
    * [The Rust Programming Language Book](https://doc.rust-lang.org/book/)
* **Artigo sobre a Reescrida do Core Android para Rust:** Um exemplo prático da adoção do Rust em projetos de larga escala.
    * [Google Security Blog: Rustc Interop in Android Platform](https://security.googleblog.com/2021/06/rustc-interop-in-android-platform.html)

### Conceitos Fundamentais de Computação
* **Vídeo Explicando o "Problema da Parada":** Uma explicação em português do clássico problema da teoria da computação [00:24:03].
    * [Vídeo Explicando o "Problema da Parada"](https://youtu.be/nXgT6Cyjt80?si=xBSwxlF6d-637qPA&t=1443)

### Pesquisas e Trends
* **Survey Web3:** Pesquisa sobre o cenário Web3 para aqueles interessados em contribuir ou entender as tendências.
    * [Survey Web3](https://surveys.expertresearchportal.com/referrals/v/267fe9a7-6143-466d-a4be-e2ef167ef6e9)
* **Vídeo - Blockchain: Qual seu futuro? com Balaji Srinivasan (Inglês):** Uma discussão sobre o futuro da blockchain com Balaji Srinivasan.
    * [Vídeo com Balaji Srinivasan](https://www.youtube.com/watch?v=dT9y-KQbqi4)