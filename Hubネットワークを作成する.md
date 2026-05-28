## Hub環境用のリソースグループの作成
<details><summary>詳細を見る</summary><div>

Azure Portalから「リソース グループ」と検索し、「作成」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/0df90f7d-fd46-4b96-b001-b76bd2fbdab0" /><br><br>

サブスクリプション名、リソースグループ名、作成するリージョンを入力して、作成する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/74c2206a-fd2f-4fa3-a590-f3e4d640bc5f" /><br><br>

</div></details>

***
## 仮想ネットワークの作製<br>

<details><summary>詳細を見る</summary><div>

Azure Portalから、「仮想ネットワーク」を検索し、作成を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/5a7f87d9-8ca9-40b1-8b81-3e5bb1dde679" /><br><br>

先ほど作成したリソースグループを指定し、任意の仮想ネットワーク名と、リソースグループと同じリージョンを選択する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/49c91a8d-ca8b-48d0-b700-542b55c01314" /><br><br>

IPアドレスタブにて、作成する仮想ネットワークのIP範囲を設定する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/b8cad40f-0f4a-4716-bf0c-6b9279c65968" /><br><br>

レビューと作成タブにて、内容に問題なければ「作成」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/26702d00-5c45-465b-a528-eff33ed219c0" /><br><br>

デプロイが完了すると、このような画面が出てきます<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/d238edf9-85b1-4496-b052-c45790cbd73b" /><br><br>

</div></details>

***
## サブネットの整理
※　仮想ネットワークの作製時も設定できる内容です。<br>

<details><summary>詳細を見る</summary><div>

作製した仮想ネットワークを検索し、「設定」→「サブネット」を押下する<br>
<img width="961" height="516" alt="image" src="https://github.com/user-attachments/assets/1234041d-0f1b-41e0-935a-0b617143e32d" /><br><br>

既存の「default」サブネットを削除する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/c2762577-0a1d-4e9a-b5ef-301cdabcc558" /><br><br>

ここから必要なサブネットを作成していきます
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/859cf6ab-1cb4-4fcb-a8c1-60672fbf5a3a" /><br><br>

</div></details>

***
## AzureFirewallのデプロイ
### AzureFirewallSubnetの作製

<details><summary>詳細を見る</summary><div>

サブネットメニューから、「サブネット」を押下する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/4e6cbdd6-ad71-4cfb-a314-5ca8c985e013" /><br><br>

サブネットの目的を、「AzureFirewall」にセットして追加する<br>
※　自動的にサブネット名「AzureFirewallSubnet」と、サイズ「/26」がセットされます<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/eb17d070-8a09-447c-8b76-d6517deb37a5" /><br><br>

作製されたことを確認する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/8869b352-4bcf-4dde-80f8-6e1cbc4ebca2" /><br><br>

</div></details>

***
### AzureFireallのデプロイ

<details><summary>詳細を見る</summary><div>

Azure Portalで、「Firewalls」と検索する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/0f936461-19f8-4d38-86f8-7c54221b95bb" /><br><br>

「Azure Firewall」であることを確認して、作成を押下する<br>
<img width="962" height="516" alt="image" src="https://github.com/user-attachments/assets/60e98a5a-5823-4a05-91f6-7d8ec5f0e2e2" /><br><br>

基本タブにて、次のように入力する

| 項目 | 入力方法 |
|:---------|:---------|
| サブスクリプション | Hubのリソースグループが存在するサブスクリプション |
| リソース グループ | Hubのネットワークが存在するリソースグループ |
| 名前 | Azure Firewallの名前 |
| リージョン | 仮想ネットワークと同じリージョン |
| 可用性ゾーン | なし |
| ファイアウォール SKU | StandardかPremium |
| Firewall policy | 「Add new」で新規作成し、ポリシー名とAzureFirewallと同じSKUを選択する |
| 仮想ネットワークの選択 | 既存のものを使用 |
| 仮想ネットワーク | Hubのネットワーク |
| パブリック IP アドレス | 新規作成し、パブリックIPアドレス名を入力する|
| Firewall Management NIC | チェックを外す |<br>

<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/183a3e39-f58d-4820-8527-bbc744331689" /><br><br>

確認及び作成で作成する<br>
<img width="960" height="516" alt="image" src="https://github.com/user-attachments/assets/a6c45ea3-aadc-4cf8-b78a-c31ae059002a" />

</div></details>

## 次の手順へ
[Spokeネットワークを作成する](https://github.com/tky0084/Hub-SpokeNetwork/wiki/Spoke%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
