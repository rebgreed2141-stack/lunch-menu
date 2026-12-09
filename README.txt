給食献立アプリ v1.1.0
1. ZIPを解凍し、index.html等があるフォルダーの中身をGitHubリポジトリのルートに配置。
2. Settings → Pages → Deploy from a branch → main / (root) → Save。
3. 公開URLをスマホ・タブレットで開く。Androidはメニューからインストール／ホーム画面に追加。iPhone/iPadはSafariの共有→ホーム画面に追加。
4. 今日・前日・翌日・今月の献立を閲覧できます。園名表示なし。
5. 月別Excelはdata/YYYY-MM.xlsxに配置。Menuシートの列はdate,lunch,snack,status,note。日付は文字列、献立はセル内改行。statusはmealまたはclosed。原本は公開しない。
12月分のみ収録。日曜は原本に記載がないため未登録、29〜31日は年末休みとして登録。19日のクリスマス会は原本通り。
Excel読取は外部ライブラリではなくブラウザー標準のZIP展開・XML解析を使用。最新のAndroid/iOSを対象。実機・GitHub公開試験は未実施。
