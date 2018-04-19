
0. 安装[HDWalletProvider模块](https://github.com/trufflesuite/truffle-hdwallet-provider#readme)  
   npm install truffle-hdwallet-provider
1. 修改truffle.js  
   引入HDWalletProvider 模块：var HDWalletProvider = require("truffle-hdwallet-provider");  
   定义12个助记符：var mnemonic = "claw neither hedgehog pulse cinnamon become rally rally pistol love since now";

   在network下添加
    ropsten: {
      provider: function() {
        return new HDWalletProvider(mnemonic, "https://ropsten.infura.io/");
      },
      network_id: '3',
    },
2. 修改app.js
    App.web3Provider = new Web3.providers.HttpProvider('https://ropsten.infura.io/');

3. MetaMask 在Ropsten Test Net下登录一个包含余额的账户（余额可以到http://faucet.ropsten.be:3001/ 免费领取）

4. 编译智能合约
   truffle compile
5. 迁移智能合约
   truffle migrate  --network ropsten
6. 异常：
  Error encountered, bailing. Network state unknown. Review successful transactions manually.
exceeds block gas limit


http://truffleframework.com/tutorials/using-infura-custom-provider

