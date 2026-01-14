# SoulIdentity Protocol: Whitepaper
### 灵魂身份协议：基于零知识证明的身份涅槃与绝对隐私层

> **Abstract**
> SoulIdentity is a decentralized privacy protocol that establishes a "Digital Air-Gap" between physical existence and Web3 identity. Leveraging **Zero-Knowledge Proofs (ZK-SNARKs)**, the protocol transmutes verifiable biological entropy (Age) into digital assets ($AGE) while ensuring the immediate, cryptographic destruction of source data. It introduces a **Dual-Token Economy** governed by a "Dark Forest" mechanism, where identity persistence requires periodic Proof-of-Life, and absolute privacy is mathematically guaranteed.
>
> **摘要**
> SoulIdentity 是一个在物理生存与 Web3 身份之间建立“数字气隙”的去中心化隐私协议。利用 **零知识证明 (ZK-SNARKs)** 技术，协议将可验证的生物熵（年龄）转化为数字资产（$AGE），同时确保源数据即刻被加密销毁。协议引入了由“黑暗森林”机制治理的**双代币经济体系**，其中身份的存续依赖于定期的生存证明，且用户的绝对隐私得到数学层面的保障。

---

## 1. Introduction (引言)

### 1.1 The Trilemma of Digital Identity (数字身份的三难困境)
Current decentralized identity (DID) solutions face a fundamental trilemma: balancing **Sybil Resistance** (anti-bot), **Privacy**, and **User Sovereignty**. Traditional KYC methods compromise privacy by linking on-chain addresses to government databases, creating centralized points of failure.

目前的去中心化身份 (DID) 解决方案面临着一个基础的三难困境：如何平衡**抗女巫攻击 (Sybil Resistance)**、**隐私性**与**用户主权**。传统的 KYC 方式通过将链上地址与政府数据库关联，牺牲了隐私，并制造了中心化的单点故障风险。

### 1.2 The Solution: Identity Transmutation (解决方案：身份嬗变)
SoulIdentity proposes a paradigm shift: **Identity is fuel, not storage.** The protocol verifies biological uniqueness once, mints tokens based on the time-value of the physical entity, and then permanently severs the link. This process creates a **Sovereign Ghost Identity**—traceable only by its on-chain behavior, not its physical origin.

SoulIdentity 提出了一种范式转移：**身份是燃料，而非存储对象。** 协议一次性验证生物唯一性，基于物理实体的“时间价值”铸造代币，随即永久切断关联。这一过程创造了一个**主权幽灵身份**——仅可通过链上行为追踪，而无法回溯至物理起源。

---

## 2. Technical Architecture (技术架构)

The core workflow utilizes **ZK-Biometrics** to ensure data sovereignty.
核心工作流采用 **ZK-生物识别** 技术以确保数据主权。

### 2.1 Phase I: The ZK-Combustion (零知识燃烧)
1.  **Client-Side Computation (客户端计算)**: The user's device scans government-issued ID and performs liveness detection locally.
2.  **Proof Generation (生成证明)**: A ZK-Circuit (e.g., Circom) generates a proof verifying the user is alive and derives Age without revealing PII.
3.  **Data Purge (数据清洗)**: Upon proof generation, all raw biometric data is **wiped from the memory stack**. No PII leaves the user's device.
4.  **On-Chain Verification (链上验证)**: The smart contract verifies the proof. If valid, it executes the mint function.

1.  **客户端计算**：用户设备本地扫描法定证件并进行活体检测。
2.  **生成证明**：ZK 电路（如 Circom）生成证明，验证用户为活体并推导年龄，且不暴露个人信息。
3.  **数据清洗**：证明生成后，所有原始生物数据立即**从内存栈中擦除**。没有任何个人信息离开用户设备。
4.  **链上验证**：智能合约验证证明。若有效，执行铸造函数。

---

## 3. Economic Model (经济模型)

### 3.1 $AGE: The Genesis Token (创世代币)
* **Definition**: An inelastic asset representing the user's accumulated entropy (Time) prior to digital rebirth.
* **Minting Logic**: $Supply = Age_{years}$.
* **Property**: Non-inflationary, Soulbound.
* **定义**：代表用户在数字重生前积累的熵（时间）的非弹性资产。
* **铸造逻辑**：$供应量 = 年龄_{周岁}$。
* **属性**：无通胀，灵魂绑定。

### 3.2 $LIFE: The Proof-of-Time Token (时间证明代币)
* **Definition**: A utility token generated via "Proof-of-Time" (PoT) consensus.
* **Emission Rate**: $1 \text{ Verified Hour} = 1 \$LIFE$.
* **Utility**: Burned for encrypted messaging and privacy mixing.
* **定义**：通过“时间证明” (PoT) 共识产生的效用代币。
* **排放率**：$1 \text{ 验证小时} = 1 \$LIFE$。
* **用途**：销毁以用于加密通讯和隐私混币。

---

## 4. Governance: The Dark Forest (治理：黑暗森林)

To ensure the network consists only of active human participants:
为了确保网络仅由活跃的人类参与者构成：

### 4.1 Proof-of-Life (PoL) Heartbeat (生存心跳证明)
* **Cycle**: 30 Days.
* **Penalty**: Failure to submit PoL within the epoch results in **Account Sealing**. Assets are frozen indefinitely.
* **周期**：30天。
* **惩罚**：周期内未提交 PoL 将导致**账号封存**。资产无限期冻结。

### 4.2 The "Three Strikes" Rule (三振法则)
* **Rule**: 3 consecutive biometric verification failures trigger `selfDestruct()`. All assets are burned.
* **法则**：连续3次生物验证失败将触发 `selfDestruct()`。所有资产销毁。

---

## 5. Contribution (贡献)

We seek contributors proficient in ZK-SNARKs (Circom), Solidity, and React.
我们寻找精通 ZK-SNARKs (Circom)、Solidity 和 React 的贡献者。

> **Disclaimer**: This protocol involves experimental cryptographic primitives. Participation implies acceptance of the risk of total asset loss.
> **免责声明**：本协议涉及实验性密码学原语。参与即意味着接受因机制导致资产完全损失的风险。
