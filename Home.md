

为了方便交流：

    原生资产：指substrate中的balances模块资产；
    以太坊：特指evm中的主资产，并非指现实中的以太坊；
    令牌：合约定义的资产；

### template docker运行

暴露9933端口供rpc调用

`docker run -p 9933:9933 -t frontier-node-dev cargo run --bin frontier-template-node --release -- --dev --rpc-methods=unsafe --rpc-external=true --ws-external=true --rpc-cors=all`

### 问题

#### 调用不存在的rpc，节点会挂掉

调用未实现的web3 rpc接口时，现在的逻辑是直接panick，节点会挂掉。

#### 在metamask中执行交易

如果地址上没有以太坊余额的话，gasPrice必须为0，要到详细页面手工设置，因为默认的0是个很小的数字，并不是0。



### 加以太坊

只能自己给自己加，前提是自己有原生资产，调用evm.depositBalance(value)，这里的value就是原生资产，1个UNIT原生balance会转换成10^15个以太坊，交易成功后原生资产减1，以太坊增加10^15.



### 减以太坊

只能自己给自己减，前提是自己有以太坊，并有足够的原生资产做手续费，调用evm.withdrawBalance(value)，这里的value就是原生资产，1个UNIT原生balance会转换成10^15个以太坊，交易成功后原生资产加1，以太坊减少10^15.



### 获得substrate账户的以太坊地址

```bash
cd frontier/template/utils

npm install

node . --evm-address 5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty
```
