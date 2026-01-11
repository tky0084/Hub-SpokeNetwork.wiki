### 仮想ネットワーク全体のIpアドレス範囲を変更する場合
Azure Portalから対象の仮想ネットワークを開き、「設定」→「アドレス空間」より指定のIPアドレス範囲を指定して保存する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/808b66a8-e384-42d4-bde7-656ca5d6205d" /><br><br>

***
### サブネット構成を変更する場合
Azure Portalから対象の仮想ネットワークを開き、「設定」→「サブネット」を開く<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/208d0495-ec59-4c6c-9db3-1f377c554acf" /><br><br>

#### 新規のサブネットを作成する場合
上部の「サブネット」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/1d771d64-8879-4136-9742-9ef935c80091" /><br>

必要なパラメータを入力して「追加」を押下する<br>
※　AzureFirewallやVPNゲートウェイなどを作成しない場合、サブネットの目的はDefaultで作成します。<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/07ad1025-1f6e-4059-ad34-47df0071a0f3" /><br><br>

#### 作成済みのサブネットのIP範囲を設定する場合
変更するサブネット名を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/40723f50-6681-4dd3-9ea6-f06a5b1fcca2" /><br><br>

上部より「サブネット」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/6bbe8bed-9726-4029-bae3-c8a597a20453" /><br><br>

サイズを「/24」から「/27」に変更して保存する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/8cae1ce2-0e04-436b-90be-a5406472e2e1" /><br><br>

サブネットのサイズが小さくなりました。<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/1b7a622c-f04d-445b-9530-ebea3d7fb17c" /><br><br>