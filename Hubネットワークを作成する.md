## Hub環境用のリソースグループの作成
Azure Portalから「リソース グループ」と検索し、「作成」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/0df90f7d-fd46-4b96-b001-b76bd2fbdab0" /><br><br>

サブスクリプション名、リソースグループ名、作成するリージョンを入力して、作成する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/74c2206a-fd2f-4fa3-a590-f3e4d640bc5f" /><br><br>

## 仮想ネットワークの作製<br>
Azure Portalから、「仮想ネットワーク」を検索し、作成を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/5a7f87d9-8ca9-40b1-8b81-3e5bb1dde679" /><br><br>

先ほど作成したリソースグループを指定し、任意の仮想ネットワーク名と、リソースグループと同じリージョンを選択する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/49c91a8d-ca8b-48d0-b700-542b55c01314" /><br><br>

セキュリティタブにて、「Azure Firewall を有効にする」にチェックを入れる<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/9c3fcea1-b77c-4d57-812a-3939bcff5cdd" /><br><br>

AzureFirewallポリシーを作成するため、新規作成を押下し、名前を付けてOKを押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/18a0dc38-f73b-414b-8821-eefa2bfa4a52" /><br><br>

IPアドレスタブにて、作成する仮想ネットワークのIP範囲を設定する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/5b6a4592-d886-4e22-9817-9340ff07b17d" /><br><br>

レビューと作成タブにて、内容に問題なければ「作成」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/5886b1d1-ba1e-4c6f-9d30-e4b8675ad1b8" /><br><br>

このように、デプロイ進行中の画面が作成される。<br>
※　AzureFirewallはデプロイに時間がかかるため、別タブでAzure Portalを開いて作業をするといいでしょう。<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/2b63d43d-d2dd-443a-9595-b3fadd2b8acd" /><br><br>

デプロイが完了すると、このような画面が出てきます<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/d238edf9-85b1-4496-b052-c45790cbd73b" /><br><br>


***
Spokeネットワーク作成<br>
## Spoke環境用のリソースグループの作成<br>
Azure Portalから「リソース グループ」と検索し、「作成」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/0df90f7d-fd46-4b96-b001-b76bd2fbdab0" /><br><br>

サブスクリプション名、リソースグループ名、作成するリージョンを入力して、作成する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/5d1a16a0-b7e0-43a3-a563-2afa3b9edb3c" /><br><br>

## 仮想ネットワークの作製
Azure Portalから、「仮想ネットワーク」を検索し、作成を押下する
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/5a7f87d9-8ca9-40b1-8b81-3e5bb1dde679" />

先ほど作成したリソースグループを指定し、任意の仮想ネットワーク名と、リソースグループと同じリージョンを選択する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/89958c9f-172d-4453-a1ed-3809ac4100f9" />
><br><br>

IPアドレスタブにて、作成する仮想ネットワークのIP範囲を設定する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/e9c60389-cab2-4722-82d0-1a032efa7414" /><br><br>

レビューと作成タブにて、内容に問題なければ「作成」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/174c95e8-72bd-4f5b-bf34-1f74ba446391" /><br><br>

このように、デプロイ進行中の画面が作成される。<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/b88ec8b8-2e56-4269-b617-9ed063771794" /><br><br>

デプロイが完了すると、このような画面が出てきます<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/c257275a-5b0a-42ba-8e20-36783b06d7cd" /><br><br>

作製したリソース一覧を開く
Azure Portalの左上のハンバーガーメニューから、リソースグループを押下する
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/226f8999-97a4-44b9-a5d6-adc3e3b92eb9" />

作製したリソースグループが存在するサブスクリプションをフィルターする
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/444d72ca-64c7-46f8-ada7-cb868f291f68" />

作製したリソースグループが一覧表示されます。
※　「NetworkWatcherRG」はサブスクリプション内に仮想ネットワークが作成されると、必ず自動で作成されます。
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/13ceb4c8-c4a5-40dc-a210-0a21eef0167e" />

Hubのリソースグループに作成されたリソースです。
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/cdd477ec-13d7-4670-bfc9-5f6d531dd212" />

Spokeのリソースグループに作成されたリソースです。
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/1eed163d-20ba-4c4a-8837-ff97a6a9bb74" />







