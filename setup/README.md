# SYNC_Morphing の配布パッケージ

`make_release_zip.bat` を実行すると、カタログ末尾のバージョンに対応する `SYNC_Morphing.auf2` を案内書・ライセンス・作例と一緒に梱包し、カタログに本体の XXH3-128 を記録します。

## 入力

- `SYNC_Morphing.auf2` の Release 版。既定ではプロジェクトの `Win64\Release` を探し、そのファイルがなければ `%ProgramData%\aviutl2\Plugin\SYNC_Morphing` を使います。
- `xxhsum.exe`。PATH またはプロジェクトの `Win64\Dependencies\xxHash-0.8.4` に置くか、`-XxhsumPath` で指定します。
- `SYNC_Morphing.catalog.json` の末尾に追加した新バージョンの `version` と `release_date`。AUF2 と README のバージョン、実際の公開日に合わせてから梱包します。

別の場所にある入力を指定する例です。

```bat
setup\make_release_zip.bat -ReleaseDirectory "D:\Release\SYNC_Morphing" -XxhsumPath "D:\Tools\xxhsum.exe"
```

## 出力

- `SYNC_Morphing.zip` — `SYNC_Morphing/` 以下に本体、利用者向け README、ライセンス、作例を格納します。
- `SYNC_Morphing.catalog.json` — 設置先、アンインストール対象、バージョンとハッシュを含む AviUtl2 カタログの登録用データです。

GitHub Releases ではカタログ末尾の `version` をタグに指定し、この2ファイルを添付します。
