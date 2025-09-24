# Zama Sayı tahmin oyunu (Ethereum Sepolia)

Ethereum Sepolia testnet üzerinde çalışan basit bir sayı tahmin oyunu.  
Kullanıcı 1–10 arasında sayı tahmin ediyor, doğru tahmin ederse ödül kazanıyor.
Cüzdanınız ile bağlanırsınız ve bir sayı tahmin edersiniz ( Lütfen test cüzdanı kullanın )
Buradaki işlemler Zama Fhevm kullanımını örneklendirmektedir. 

---

##  Özellikler
- Sepolia ağı üzerinde akıllı sözleşme yaratma 
- 1–10 arası sayı tahmini  
- Doğru tahmin ödül kazan 
- Yanlış tahmin  bilgilendirme mesajı  
- Cüzdan bağlantısı (MetaMask / Rabby desteği)  
- Confetti animasyonu 


##  Gereksinimler
- Ubuntu 22.04+ veya benzeri Linux ortamı  
- Node.js **v18+** (önerilen: `nvm install 18`)  
- NPM veya Yarn  
- Hardhat  
- Sepolia test ETH (faucet’ten alabilirsin)  
- MetaMask veya Rabby cüzdan  

---

## 📦 Kurulum

```bash
mkdir zama
cd zama
```

```bash
git clone https://github.com/zama-ai/fhevm-hardhat-template.git
```

```bash
npm install --save-dev @nomicfoundation/hardhat-toolbox
npm install ethers
npm install dotenv
```

### ✅ Sol sözleşme dosyasını oluşturalım 
#### /root/zama/contracts/ dizinine NumberGuess.sol dosyası oluşturun ve içine aşağıdaki kodu kopyalayın kaydedin.

```bash
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract NumberGuess {
    uint256 private secretNumber;
    address public owner;

    
    event GuessMade(address indexed player, uint8 guess, bool correct);
    event NumberGuessedCorrectly(address indexed player, uint8 number);

    constructor() {
        owner = msg.sender;
        secretNumber = _randomNumber();
    }

    function _randomNumber() private view returns (uint256) {
        return (uint256(keccak256(abi.encodePacked(block.timestamp, block.difficulty))) % 10) + 1;
    }

    function guessNumber(uint8 _guess) public payable {
        require(msg.value == 0.01 ether, "0.01 ETH gondermelisiniz");

        bool isCorrect = _guess == secretNumber;

        
        emit GuessMade(msg.sender, _guess, isCorrect);
        
        if (isCorrect) {
            emit NumberGuessedCorrectly(msg.sender, _guess);
            
            (bool sent, ) = msg.sender.call{value: address(this).balance}("");
            require(sent, "Odul gonderilemedi");

            secretNumber = _randomNumber();
        }
    }

    receive() external payable {}
}
```

### ✅ .env dosyasını oluşturalım
#### /root/zama/ dizinine nano .env yazarak dosyayı oluşturun ve içine aşağıdaki kodu kopyalayın kendinize göre düzenleyin .
#### sepolia RPC gerekiyor ( alchemy , ankr alabilirsiniz )
#### sözleşme oluşturacağınız cüzdanınızın private keyini yazın ( test cüzdan kullanın ve içine az bişi sepolia eth atın )

```bash
PRIVATE_KEY="PRİVATE-KEY-YAZIN"
SEPOLIA_URL="SEPOLİA-RPC-YAZIN"
REACT_APP_SEPOLIA_URL="SEPOLİA-RPC-YAZIN AYNISI"
```


### ✅  hardhat_config.ts dosyasını düzenleyelim
#### /root/zama/ dizinine bulunan hardhat_config.ts dosyasını aşağıdakini kopyalayın kaydedin.


```bash
require("@nomicfoundation/hardhat-toolbox");
require("dotenv").config();

module.exports = {
  solidity: "0.8.24",
  networks: {
    sepolia: {
      url: process.env.SEPOLIA_URL, 
      accounts: [process.env.PRIVATE_KEY],
    },
  },
};

```

### ✅  deploy.js dosyasını oluşturalım
#### /root/zama/scripts dizinine bulunan deploy.js dosyasını aşağıdakini kopyalayın kaydedin. eğer scripts klasörü yoksa oluşturun

```bash
mkdir scripts
```

#### /root/zama/scripts/deploy.js dosyası

```bash
const { ethers } = require("hardhat");

async function main() {
  const NumberGuess = await ethers.getContractFactory("NumberGuess");
  const numberGuess = await NumberGuess.deploy(); 
  // await numberGuess.deployed(); 

  console.log("Sozlesme Numaraniz:", numberGuess.target);
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});

```

### ✅  deploy işlemini yapalım. Aşağıdaki kodu çalıştırdığınızda size bir sözleşme adresi verecektir. Adresi aldıysanız herşey tamam

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

### ✅  Ödül havuzuna biraz eth atalım  console kodundan sonra 1-2-3 sırasıyla girin size tx verecek daha sonra sözleşmenizi kontrol edin eth gelmiş olacak.

```bash
npx hardhat console --network sepolia
```

// 1. Sözleşmeyi al ( Sözleşme no yazın )
```bash
let contract = await ethers.getContractAt("NumberGuess", "SÖZLEŞME-NUMARANIZI-YAZIN")
```

// 2. Signer al (cüzdan)
```bash
let [signer] = await ethers.getSigners()
```

// 3. ETH gönder
```bash
await signer.sendTransaction({
    to: contract.target,  // Ethers v6: sözleşme adresi .target
    value: ethers.parseEther("0.01")
})
```


### ✅  Şimdi Frontend kısmını yapalım yani istediğimiz port üzerinde uygulamamızı yayınlayp test edeceğiz.

```bash
cd ~/zama
npx create-react-app frontend
cd frontend
npm install ethers canvas-confetti
npm install ethers
```

.env dosyası oluşturun içine sepolia rpc ekleyin

```bash
REACT_APP_SEPOLIA_URL="SEPOLIA-RPC-YAZ"
```

### ✅  Sayı oyunu için arka plan oluşturalım ( bir üstteki frontend kurulumu bitince aşağıdakini yapın. )
#### /root/zama/frontend/src/NumberGuess.js dosyasını oluşturun aşağıdakini kopyalayın ve sözleşme numaranızı yazmayı unutmayın kaydedin. 

```bash
import { useState, useEffect } from "react";
import { ethers } from "ethers";
import confetti from "canvas-confetti";
import NumberGuessABI from "./NumberGuess.json";

const contractAddress = "SÖZLEŞME-NUMARANIZI-YAZIN";
const sepoliaChainId = "0xAA36A7";

export default function NumberGuess() {
  const [contract, setContract] = useState(null);
  const [account, setAccount] = useState(null);
  const [guess, setGuess] = useState("");
  const [message, setMessage] = useState("");
  const [loading, setLoading] = useState(false);

  const connectWallet = async () => {
    if (!window.ethereum) {
      alert("Lütfen MetaMask veya Rabby kurun!");
      return;
    }
    try {
      const accounts = await window.ethereum.request({ 
        method: "eth_requestAccounts" 
      });
      setAccount(accounts[0]);

      const chainId = await window.ethereum.request({ method: "eth_chainId" });
      if (chainId !== sepoliaChainId) {
        try {
          await window.ethereum.request({
            method: "wallet_switchEthereumChain",
            params: [{ chainId: sepoliaChainId }],
          });
        } catch (switchError) {
          setMessage("Lütfen Sepolia ağına geçin!");
          return;
        }
      }

      const provider = new ethers.BrowserProvider(window.ethereum);
      const signer = await provider.getSigner();
      const contractInstance = new ethers.Contract(
        contractAddress, 
        NumberGuessABI.abi, 
        signer
      );
      
      setContract(contractInstance);
      setMessage("Cüzdan başarıyla bağlandı!");

    } catch (err) {
      console.error("Cüzdan bağlama hatası:", err);
      setMessage("Cüzdan bağlanırken hata oluştu!");
    }
  };

  // Event listener - ABI'deki event isimlerini kullan
  useEffect(() => {
    if (!contract || !account) return;

    console.log("Event listener kuruluyor...");

    const onGuessMade = (player, guessValue, correct, event) => {
      console.log("GuessMade event:", { player, guessValue, correct });
      
      if (player.toLowerCase() === account.toLowerCase()) {
        if (correct) {
          setMessage(`🎉 Tebrikler! ${guessValue.toString()} doğru tahmin!`);
          confetti({ particleCount: 150, spread: 70 });
        } else {
          setMessage(`❌ Maalesef, ${guessValue.toString()} yanlış. Tekrar deneyin!`);
        }
        setLoading(false);
        setGuess("");
      }
    };

    const onNumberGuessedCorrectly = (player, number, event) => {
      console.log("NumberGuessedCorrectly event:", { player, number });
      
      if (player.toLowerCase() === account.toLowerCase()) {
        setMessage(`🏆 Kazandınız! ${number.toString()} doğru sayıydı!`);
        setLoading(false);
        setGuess("");
      }
    };

    
    contract.on("GuessMade", onGuessMade);
    contract.on("NumberGuessedCorrectly", onNumberGuessedCorrectly);

    return () => {
      contract.off("GuessMade", onGuessMade);
      contract.off("NumberGuessedCorrectly", onNumberGuessedCorrectly);
    };
  }, [contract, account]);

  const handleGuess = async () => {
    if (!contract || !account) {
      setMessage("Lütfen önce cüzdanınızı bağlayın!");
      return;
    }
    
    const guessNumber = parseInt(guess);
    if (isNaN(guessNumber) || guessNumber < 1 || guessNumber > 10) {
      setMessage("Lütfen 1-10 arası geçerli bir sayı girin!");
      return;
    }

    setLoading(true);
    setMessage("Tahmin gönderiliyor...");

    try {
      
      const tx = await contract.guessNumber(guessNumber, { 
        value: ethers.parseEther("0.01") 
      });
      
      setMessage("Tahmin gönderildi! İşlem onaylanıyor...");
      await tx.wait();
      setMessage("İşlem onaylandı! Sonuç bekleniyor...");
      
    } catch (err) {
      console.error("Tahmin hatası:", err);
      setLoading(false);
      
      if (err.reason) {
        setMessage(`Hata: ${err.reason}`);
      } else if (err.code === "ACTION_REJECTED") {
        setMessage("İşlem kullanıcı tarafından iptal edildi!");
      } else {
        setMessage("İşlem sırasında bir hata oluştu!");
      }
    }
  };

  useEffect(() => {
    if (window.ethereum) {
      window.ethereum.on('accountsChanged', (accounts) => {
        if (accounts.length > 0) {
          setAccount(accounts[0]);
        } else {
          setAccount(null);
          setContract(null);
          setMessage("Cüzdan bağlantısı kesildi!");
        }
      });

      
      const checkConnection = async () => {
        const accounts = await window.ethereum.request({ 
          method: 'eth_accounts' 
        });
        if (accounts.length > 0) {
          connectWallet();
        }
      };
      checkConnection();
    }
  }, []);

  return (
    <div style={styles.container}>
      <h1 style={styles.title}>HerculesNode Sayı Tahmin Oyunu</h1>
      
      {!account ? (
        <button style={styles.connectButton} onClick={connectWallet}>
          Cüzdanı Bağla
        </button>
      ) : (
        <div style={styles.gameBox}>
          <p style={styles.accountInfo}>Bağlı Cüzdan: {account.slice(0, 6)}...{account.slice(-4)}</p>
          
          <input
            type="number"
            min="1"
            max="10"
            value={guess}
            onChange={(e) => setGuess(e.target.value)}
            style={styles.input}
            placeholder="1-10"
            disabled={loading}
          />
          
          <button 
            style={loading ? {...styles.guessButton, ...styles.disabled} : styles.guessButton}
            onClick={handleGuess}
            disabled={loading || !guess}
          >
            {loading ? "İşlemde..." : "Tahmin Et (0.01 ETH)"}
          </button>
        </div>
      )}

      <div style={styles.messageBox}>
        <p style={styles.message}>{message}</p>
      </div>
    </div>
  );
}

const styles = {
  container: {
    display: "flex",
    flexDirection: "column",
    alignItems: "center",
    justifyContent: "center",
    minHeight: "100vh",
    fontFamily: "Arial, sans-serif",
    backgroundColor: "#f0f4f8",
    padding: "20px",
  },
  title: { marginBottom: "20px", fontSize: "28px", color: "#333" },
  connectButton: {
    padding: "12px 24px",
    fontSize: "16px",
    cursor: "pointer",
    borderRadius: "10px",
    backgroundColor: "#4CAF50",
    color: "white",
    border: "none",
  },
  gameBox: { 
    display: "flex", 
    flexDirection: "column", 
    gap: "15px", 
    alignItems: "center",
    marginBottom: "20px" 
  },
  accountInfo: {
    margin: 0,
    fontSize: "14px",
    color: "#666"
  },
  input: {
    padding: "12px",
    fontSize: "16px",
    borderRadius: "8px",
    border: "2px solid #ddd",
    width: "100px",
    textAlign: "center",
  },
  guessButton: {
    padding: "12px 24px",
    fontSize: "16px",
    cursor: "pointer",
    borderRadius: "10px",
    backgroundColor: "#2196F3",
    color: "white",
    border: "none",
    minWidth: "200px"
  },
  disabled: {
    backgroundColor: "#ccc",
    cursor: "not-allowed",
  },
  messageBox: {
    minHeight: "60px",
    display: "flex",
    alignItems: "center",
    justifyContent: "center",
    textAlign: "center"
  },
  message: {
    fontSize: "16px",
    fontWeight: "bold",
    color: "#333",
    margin: 0
  }
};
```

### ✅  Şimdi Abi dosyasını kopyalayalım 

```bash
cp /root/zama/artifacts/contracts/NumberGuess.sol/NumberGuess.json ./src/NumberGuess.json
```

### ✅ Çalıştıralım 3300 değiştirebilirsiniz

```bash
PORT=3100 npm start
```

Bu şekilde çıktı almalısınız.

<img width="476" height="190" alt="image" src="https://github.com/user-attachments/assets/b08a5641-50ac-4dba-b979-70d724849742" />


### ✅ Oyundan görüntüler.

<img width="604" height="259" alt="image" src="https://github.com/user-attachments/assets/36f40ee0-3c6e-440a-b762-ae1fd8d1331a" />

<img width="657" height="461" alt="image" src="https://github.com/user-attachments/assets/8037a3dd-a450-47d6-a7bf-31cb5c4337ef" />

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/9b122121-eb76-49aa-98ff-66e90ec37d83" />

<img width="613" height="415" alt="image" src="https://github.com/user-attachments/assets/3a6b84d4-b907-430d-94c1-d0a5db8dea88" />

<img width="605" height="441" alt="image" src="https://github.com/user-attachments/assets/01af23cb-7751-4afb-b64a-c23e2d791bcb" />


### Kullanılan Teknolojiler

Solidity (Smart Contract)

Hardhat (Deploy & Test)

React (Frontend)

Ethers.js (Blockchain etkileşimi)

Alchemy (Sepolia RPC)

Bunu istediğiniz gibi geliştirebilir, dağıtabilirsiniz Bu tamamiyle test ve eğlence amaçlıdır.



