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
* 尚有許多暫存器未列在下表中，預留上限為4096個。

![image](https://user-images.githubusercontent.com/99935739/210941327-33925b60-ada5-47e8-a9c9-bcc25cc3a0e0.png)
`此圖為固定下來的 CSR 暫存器`

## RISC-V 指令集
* 基本指令集規範了指令跟他們的編碼、控制流程、暫存器數目、記憶體、定址方式、邏輯運算等。
* 只用基本指令集就可以製作一個簡單的通用型的電腦。
* 標準的擴充指令集可以搭配所有的基本指令集以及其他擴充指令集，而不會發生衝突。

![image](https://user-images.githubusercontent.com/99935739/211004770-10ed5ce1-601d-44ad-9892-4555174a5749.png)

`此圖為RISC-V所有指令集`

## RISC-V 指令格式
* 立即值有時會被分散成幾區，而B，J等指令則因相容性與擴充性因素被imm分為更多部分。

![image](https://user-images.githubusercontent.com/99935739/211005597-40322452-ac23-4cea-adcc-33299a325772.png)
`此圖為RISC-V的六種指令格式`

* 有號數的乘法分為MUL和MULH兩種，後者的結果為高半部，放入rd暫存器中。
* 無號數的乘除法指令最後都會以U結尾。

![image](https://user-images.githubusercontent.com/99935739/211006015-9b225700-fd97-463f-a374-acd001786f84.png)
`此圖為RV32M的乘除法指令格式`

## 壓縮指令集

* 很多指令都可以被壓縮表達為16位元模式，只要最低的兩個位元aa不是11，就是壓縮的16位元指令。
* 若aa=11，且bb不是111，此為32bit指令。
* RV32C壓縮指令集為縮減長度到16bit，除縮減立imm的長度外，也將 rd/rs1 用同一個欄位表示，代表 rd/rs1 必須是同一個暫存器。

![image](https://user-images.githubusercontent.com/99935739/211006881-241f58af-63b6-46b8-8802-02946f61805b.png)
`此圖解釋了RISC-V可有16，32，48，64等格式的指令`

## 浮點指令集

* 浮點指令分為單精度(32位元浮點數)與雙精度指令。

![image](https://user-images.githubusercontent.com/99935739/211008071-3a2a3571-c084-4962-9c1b-218b5c312d80.png)
`此圖為單精度浮點指令RV32F的格式表`

![image](https://user-images.githubusercontent.com/99935739/211008278-a2276e30-97d7-470b-babf-44d86ead97e1.png)
`此圖為雙精度RV32D的格式`

## 原子指令集

* 作業系統為了讓thread或process能共享變數卻不產生「競爭情況」，必須創造出同步鎖定之類的運算。
* 這邊的原子指原子性，為不可分割的最小操作確保Hart一定不會被中斷的處理完這條指令。

![image](https://user-images.githubusercontent.com/99935739/211009602-cdcbdb28-2aba-4fcf-940b-02e406633dd5.png)

* 為了避免管線處裡器的錯序執行所造成的問題，RISC-V提供了Fence.i指令。

![image](https://user-images.githubusercontent.com/99935739/211010270-99231b97-980d-48b3-ae1a-33c5e2beb99c.png)
`此圖解釋為了存取控制暫存器，則可用CSR的專用存取指令。`

## 64位元指令集

* 64位元的sub指令是將兩個64位元的暫存器相減。
* 為了可以存取32位元的資料，64位元指令必須擴充。

![image](https://user-images.githubusercontent.com/99935739/211011757-f9953fec-6796-4201-a601-c5856c3f9b81.png)
`此圖解釋word代表32位元整數，doubleword代表64位元整數。`

## 假指令

* 由於RISC-V的指令集相當精簡，因此其他處理器上具備的指令，在RISC-V不見得有對應的指令。

![image](https://user-images.githubusercontent.com/99935739/211014179-f439bcc4-4a85-4b8e-aed0-5353f95db53d.png)
`此圖解釋可透過技巧創造出對應的假指令，使在RISC-V的組合語言裡也可寫出這些指令。`

## 心得感想
RISC-V最大的優點，就是允許任何人設計、製造和銷售晶片而不需支付任何費用，因此非常適合一般人自行實現一個CPU，並加以應用，在理解完RISC-V的相關知識後才知道原來他具有很大的潛力和競爭力，雖說目前尚無法完全取代ARM，但在未來RISC-V的商業發展必定是無可限量。因為這次的期末作業，我才有機會認識RISC-V這個語言，起初甚至連這個名詞都感到非常陌生，第一次看完老師所推薦的網頁後還是一知半解，對於許多的專有名詞都不是很熟悉，因此對於內容可說是懵懵懂懂，為了能更進一步的認識這個語言，我瀏覽了許多網頁，最後選出下面幾個比較看得懂的網頁來完成我的筆記內容，唯一遺憾的是，由於是自學，所以所能吸收到的知識無法到非常深入或完善，希望日後有機會能更深入的了解到RISC-V。
## 參考資料
* https://github.com/riscv2os/riscv2os/wiki/riscvOverview
* https://weikaiwei.com/riscv/riscv-1/
* https://zh.wikipedia.org/wiki/RISC-V