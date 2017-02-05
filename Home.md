## Welcome to the JizoProject wiki!

![](https://raw.githubusercontent.com/code4nara/JizoProject/master/jizo_project_logo.png)

奈良市の道端の地蔵堂や小祠、石仏などをオープンデータ化するプロジェクトです。データストアとしては[Wikimedia](https://commons.wikimedia.org/wiki/Category:Wayside_Place_of_Worship_in_Nara)に蓄積しつつ、半自動でGeoJson化してこちらに随時公開します。  
2016年11月6日現在**175**POI。

![](https://upload.wikimedia.org/wikipedia/commons/thumb/2/28/Nara_Kidera_Jizo_in_Mansion.jpg/320px-Nara_Kidera_Jizo_in_Mansion.jpg) 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4b/Nara_Nouin-cho_Hachioji_shrine.jpg/180px-Nara_Nouin-cho_Hachioji_shrine.jpg)

* [プロジェクトページ(ここ)](https://github.com/code4nara/JizoProject/wiki)
* [配布レポジトリ(GeoJson:github)](https://github.com/code4nara/JizoProject/)
* [配布レポジトリ(写真:Wikimedia)](https://commons.wikimedia.org/wiki/Category:Wayside_Place_of_Worship_in_Nara)
* [CARTOビジュアライズ](https://kochizufan.carto.com/viz/619dd090-8cdf-11e6-91a7-0e05a8b3e3d7/embed_map)

## これは何？

奈良市の街角の地蔵や石仏、小祠をまとめる活動です。  
まだ全然狭い地域しか集められていません...。  
位置情報もGPSベースでクリーニングしてないのであきらかにズレているところありますし、複数画像がある場所での代表画像選定も単に1番目のを選んだだけなのでふさわしくないものがありますし、Wikipediaや文献等に資料があるものへのリンクもつけられていないですし、まだまだこれからですが、徐々に進めていきたいと思います。

ビジュアライズは[CARTO](https://kochizufan.carto.com/viz/619dd090-8cdf-11e6-91a7-0e05a8b3e3d7/embed_map)で行い、データそのものはオープンデータとして[Wikimedia](https://commons.wikimedia.org/wiki/Category:Wayside_Place_of_Worship_in_Nara)に集約しています。  
自動化されてないのでビジュアライズ含め手動反映ですが、GeoJsonというアプリなどでも呼びやすいデータ形式のデータはこの[githubリポジトリ](https://github.com/code4nara/JizoProject/)で公開しています。

他の方からの情報追加も歓迎します。  
新規だけでなく、私はスマホカメラしか持っておらずよいカメラがないので、写真のよくない既存情報への追加もありがたいです。  
Wikimediaが分かる方は自身で追加いただいたのちに連絡いただいても構いませんし（プロジェクトとしての適切なカテゴリつけはこちらで行います）、位置情報付き写真を送っていただいても構いません。ただし、オープンデータ化する事が目的なので、Creative Commonsという万人が自由にデータ利用できるライセンスで、写真をWikimediaに代理投稿する事を同意いただける前提でお願いします。

# Collaboration demo with Maplat
Code 4 NaraからUrban data challenge 2016に応募中の[Maplat](https://github.com/code4nara/Maplat)と地蔵プロジェクトをコラボレーションさせたデモを作りました。
* https://code4nara.github.io/Maplat/?appid=jizoapp&overlay=true

## License

* Data: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ja)
* Helper Tools: MIT