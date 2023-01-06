# RISC-V 處理器
## 什麼是RISC-V
* 一般我們將中央處理器CPU分為RISC(精簡指令集電腦)和CISC(複雜指令集電腦)兩種。
* RISC中的指令數量和功能都不多，因此需要較多指令才能相同的工作。
* 和大多數指令集相比，RISC-V可自由地用於任何目的，允許任何人設計、製造和銷售，並且無須支付專利費用。

![image](https://user-images.githubusercontent.com/99935739/210859221-80289b25-1d17-45b6-a8e0-0423db8c3475.png)
`此圖為RISC和CISC優缺點對照表`

## RISC-V的優點
### 指令集精簡
* 因架構簡單，因此面積小且功耗低，且資料運作的時間越短，每秒可做的運算越多。
* 因每個功能都需事先寫好刻成電路，所以指令格式越一致，執行pipeline(線路管線化)的效果就愈好，也就可以節省更多的時間。
### 開源指令集
任何人都可任意使用，資源容易取得。
* RISC-V 官網 -- https://riscv.org
* 軟體 -- https://riscv.org/exchange/software
* 開發板 -- https://riscv.org/exchange
* 處理器原始碼 -- https://riscv.org/exchange/cores-socs
* 技術手冊 -- https://riscv.org/technical/specifications
### 彈性較大
預留了客製指令的擴充空間，可以根據不同需求做出相對應設計。

## RISC-V 處理器的架構
* RISC-V處理器內含32個整數暫存器，若掛上浮點運算單元，則會再多出 32 個浮點暫存器。
![image](https://user-images.githubusercontent.com/99935739/210938369-5df52b11-7767-491a-aee9-b147a0ab051b.png)
* 尚有一個獨立的暫存器PC沒有被列入上表，想讀取指令時得用auipc。
* 除基本暫存器外，RISC-V還定義一群控制暫存器CSR。
* 尚有許多暫存器
![image](https://user-images.githubusercontent.com/99935739/210941327-33925b60-ada5-47e8-a9c9-bcc25cc3a0e0.png)


## RISC-V 指令集

## RISC-V 指令格式

## 壓縮指令集

## 浮點指令集

## 原子指令集

## 64 位元指令集

## 假指令

## 結語

## 參考資料
* https://github.com/riscv2os/riscv2os/wiki/riscvOverview
* https://weikaiwei.com/riscv/riscv-1/
* https://zh.wikipedia.org/wiki/RISC-V