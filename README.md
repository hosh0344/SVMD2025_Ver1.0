# SVMD2025_Ver1.0

Arduino Nano R3を用いたサーボモータ制御基板

この基板は自身が初めて設計した回路であり、思い出深いものとなっている。(とはいえ先輩にほとんど手伝ってもらった)

## 仕様

・5chのサーボを制御

・CAN対応

・DIPスイッチでCAN IDを直接指定できる

・5V 6A出力DCDCコンバータを搭載し、電源生成も兼ねている

## ※設計ミス
DCDCコンバータのON/OFFピンをUARTとして使用されているピンに割り当ててしまったため、配線をカットしGNDに落とす必要があります。

<br>
<img width="451" height="354" alt="{E35C0572-59B1-4EDC-8D91-D6B41932668A}" src="https://github.com/user-attachments/assets/860cdbe4-a4d5-4b64-ba69-0af22d9adc2b" />
