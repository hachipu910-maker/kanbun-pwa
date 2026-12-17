# 漢文攻略 PWA v1.0.0

## 利用開始
1. ZIPを展開する。
2. GitHubでリポジトリを作成し、このフォルダ内の全ファイル（index.html、sw.js、manifest.webmanifest、PNG等）をリポジトリ直下にアップロードする。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。表示されるHTTPSのURLを開く。
4. iPhoneではSafariで公開URLを開き、共有 → ホーム画面に追加 →（表示される場合）Webアプリとして開く → 追加。
5. 初回はオンラインで起動する。Service Workerの準備完了後はオフラインで利用可能。

index.html単体も一般的なブラウザで試用可能。ただしfile://ではPWAとしてのインストールや更新、オフラインキャッシュは使えない。iOSのファイルプレビューではJavaScript実行が制限されることがある。

## 更新
同じリポジトリ・同じURLのファイルを差し替える。sw.jsのCACHE名とindex.htmlの表示バージョンを更新し、教材のID（分野:表記）を可能な限り維持する。公開後、起動時または記録・設定の更新確認で新バージョンを検出し、「最新版に更新」を押す。旧キャッシュを削除するが、学習記録はlocalStorageに保持する。別URLやブラウザデータ消去時はバックアップJSONを復元する。自動公開やアプリストア配布は未設定。

## 学習内容と基準
高校漢文の句形・重要副詞を収録。S/A/Bは公開教材の重点分野と読解上の重要性に基づく推定優先度。個別の出題頻度を集計した統計ではない。例文は学習用作例。
参考: https://www.obunsha.co.jp/product/detail/035108 、https://www.eigo-duke.com/exam/kanbunindex.html

## ローカル開発
`python -m http.server 8000` をこのフォルダで実行して http://localhost:8000/ を開く。localhostではService Workerが動作する。
Kanbun PWA
