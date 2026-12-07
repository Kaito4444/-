# 規約チェック (AI音楽の扱い)

最終確認日: 2026-11-04
注意: 今回 WebFetch が全ドメインで名前解決エラー(ENOTFOUND)となり、公式ページ本文を直接読めていない。以下は検索結果の要約(検索エンジン経由)に基づく。公式本文での再確認は「未確認」。

## DistroKid
- 公式ヘルプ記事が存在する(本文は未取得):
  - Can I Upload Music Made With AI Tools to DistroKid? https://support.distrokid.com/hc/en-us/articles/41182362733715-Can-I-Upload-Music-Made-With-AI-Tools-to-DistroKid
  - How to Fill Out AI Credits https://support.distrokid.com/hc/en-us/articles/50784709021971-How-to-Fill-Out-AI-Credits
  - What Are AI Credits? https://support.distrokid.com/hc/en-us/articles/50784235803411-What-Are-AI-Credits
- 検索要約による内容(公式ページの要約。原文引用は未確認):
  - アップロード時に「AIが使われたか」を尋ねられる。Yesの場合、歌詞/作曲/音声の全部/音声の一部を選択。「音声の全部」を選ぶとアーティストが人間かAIペルソナかも聞かれる。
  - 回答は配信先のクレジット表示に使われる。リリース後も distrokid.com/credits やアルバムページの「Credits」から編集可。
  - ピッチ補正、AI補助のミックス/マスタリングなど「単なるツール」利用ならAIクレジット不要。
  - アップロードする権利を100%保有していること。他者の声・肖像の無許可模倣は不可。
  - Spotifyの認証バッジ(Verified by Spotify)は、主にAI生成/AIペルソナのプロフィールは開始時点で対象外(https://support.distrokid.com/hc/en-us/articles/51650814153363-What-is-the-New-Verified-by-Spotify-Badge )。
- 第三者ブログ(二次情報): 5月14日にAI開示が導入されたとの記述あり。公式での日付は未確認。 https://jackrighteous.com/ja/blogs/ai-music-distribution-guide/ai-music-distribution-rules-distrokid-spotify-apple-deezer
- Sunoの商用利用権(有料プランか、生成時のプラン等)はDistroKid側ではなくSuno規約側の確認が必要。今回は未確認。

## Spotify
- 2025-09-25 のAIポリシー更新(TechCrunch報道): https://techcrunch.com/2025/09/25/spotify-updates-ai-policy-to-label-tracks-cut-down-on-spam
  - 無許可のボイスクローン/なりすまし禁止。
  - スパムフィルタ(大量アップロード、重複、メタデータのSEO操作、極端に短い曲)。直近12か月で7,500万曲超を削除したと報道。
  - DDEX規格によるAI利用のクレジット開示(ボーカル/楽器/ポスプロ)。透明性を理由にした順位下げはしないとされる。
- 公式ニュースルーム(newsroom.spotify.com)は取得不可。公式本文は未確認。
- DDEX展開状況は二次情報(Dynamoi等)で「2026年3月時点で配信事業者と連携中」とのみ。詳細は未確認。 https://dynamoi.com/learn/ai-music-distribution/spotify-ai-music-policy

## Apple Music / YouTube / TikTok / Deezer
- 未確認(二次情報のまとめ記事 https://jackrighteous.com/ja/blogs/ai-music-distribution-guide/ai-music-distribution-rules-distrokid-spotify-apple-deezer が存在するが、本文未読)。

## 運用への示唆
- アップロード時はAI開示を必ず正直に入力する(Suno全生成なら「音声の全部」に該当すると思われるが、選択肢の正確な文言は未確認)。
- 週1〜2曲までの厳選、重複・極端に短い曲を避ける、メタデータを盛らない。
- 人間タスク: アップロード前にDistroKid公式ヘルプとSuno規約を人が最終確認(tasks/human-todo.md 参照)。

## 追記 2026-10-19 (新規分のみ。WebFetchは引き続き不可、すべて二次情報・未確認)
- DistroKid: 10月時点の新たな方針変更の報道は検索で見つからず(未確認)。AI開示は新規アップロードのみ対象で遡及適用なし、自己申告制(検出ツールに依存しない)との要約あり。 https://www.musicinafrica.net/fr/node/391306
- 受理条件の要約: 権利を保有していれば受理、なりすまし・侵害・大量生成スパムは禁止(第三者ブログ要約、DistroKid公式文言は未確認)。 https://www.soundverse.ai/blog/article/does-distrokid-allow-ai-generated-music-1155
- 重要・要確認 Suno規約: 2026-09-03発効の規約で、商用利用は「有料プラン加入中にダウンロードした曲」に限られ、月間ダウンロード上限(Pro 20曲/Premier 60曲)があるとの記述。無料プラン生成曲は商用不可(権利はSuno側)、有料化後の遡及も不可で再生成が必要との記述。出典は二次情報であり、Suno公式は未確認。 https://aiagent-navi.com/?p=22067 , https://dynamoi.com/ja/learn/ai-music-distribution/how-to-distribute-suno-music
  - 運用上の示唆: Suno生成は有料プラン加入中に行いダウンロードする。月間上限を踏まえ、下書き生成のダウンロードを絞る。アップロード前に人がSuno公式規約を確認すること。
- 注意喚起(ベンダー記事、未検証): 「配信前に音声を加工すべき」とする業者ガイドがあるが、検出回避目的の加工は規約違反リスクがあるため推奨しない。 https://undetectr.com/blog/suno-to-spotify

## 追記 2026-10-30 (新規分のみ。WebFetchは musicbusinessworldwide.com で名前解決エラー。すべてWebSearch要約に基づく二次情報、公式本文は未確認)
- Spotify(2026-10-20発表): 今年「AIスロップ/スパム」とみなした5,000万曲超を推薦から除外(カタログ削除とは別。別途、重大/反復違反で7,500万曲超を削除との説明)。判定は単一シグナルでなく、エンゲージメント、アップロードパターン、メタデータ、第三者AI検出の組み合わせ。AI生成の可能性が高い曲は年間1,000再生のしきい値を下回る確率が10倍(会社申告)。AI生成とされるアーティストIDは既定で推薦から除外・ラベル付けされているとの報道。AI Credits(2026年4月開始)は1日数万件提出。5,000万曲のうちAI生成の数は不明。 https://thenextweb.com/news/spotify-50-million-ai-slop-tracks-recommendations , https://au.variety.com/2026/music/news/spotify-removes-50-million-ai-slop-tracks-recommendations-41607/ , https://www.1news.co.nz/2026/10/21/spotify-removes-more-than-50-million-ai-slop-tracks/
  - 運用上の示唆: AI開示(DistroKidのAIクレジット)を正直に入力し、大量・類似曲・メタデータ盛りを避ける。推薦除外の対象にならない運用(厳選リリース)が重要。
- DistroKid/UMG訴訟(新規・重要): 2026-09-15、UMGがDistroKidを米デラウェア連邦地裁に提訴。UMG録音物を模倣した1,000作品の著作権侵害等を主張。訴状は「明示的に開示されたAI音楽の配信自体が対象ではない」と記載との報道。DistroKidは争う姿勢で、請求を受けたトラックを削除したと確認、アーティストへ事前警告がなかったとの苦情あり。 https://www.digitalmusicnews.com/2026/09/15/universal-music-distrokid-lawsuit/ , https://www.musicbusinessworldwide.com/universal-music-group-sues-distrokid/ , https://www.musicbusinessworldwide.com/distrokid-confirms-it-has-removed-tracks-in-response-to-umg-claims/
  - 運用上の示唆: 既存曲に似た楽曲は削除・アカウント影響のリスク。実在曲・アーティストの模倣禁止(CLAUDE.md)を厳守。アップロード前の類似チェックを人が実施。
- DistroKid: 10月の公式なAI方針変更は検索で見つからず(未確認)。「遡及適用・再スキャン」とする業者記事(undetectr)があるが、他に裏付けなく未確認。 https://undetectr.com/blog/distrokid-ai-policy-2026
- Suno: 2026-08-10発表・09-03施行の上限(無料は通算7回、Pro月20、Premier月60)を複数報道で再確認。既存ライブラリにも適用との報道あり、未使用分の繰り越しなしとの記述あり。10月の追加変更は見つからず。Suno公式は未確認。 https://www.musicbusinessworldwide.com/suno-limits-pro-subscribers-to-20-song-downloads-per-month , https://forklog.com/en/news/suno-imposes-music-download-limits-amid-legal-and-content-concerns

## 追記 2026-11-03 (新規分のみ。WebFetch未使用、すべてWebSearch要約に基づく二次情報、公式本文は未確認)
- DistroKid公式のAI方針変更: 変更見つからず(未確認)。DistroKidのAIクレジットはリリース後も追加・更新可との第三者ブログ記述(2026-10-25更新)のみ。 https://jackrighteous.com/en-gb/blogs/ai-music-distribution-guide/spotify-ai-credits-distrokid-ai-music-uploads
- UMG対DistroKid訴訟の続報: 新たな判決・和解は見つからず(最新の裁判所記録は未確認)。訴状は明示的にAI開示された音楽は対象外と記載との報道を再確認。侵害録音の件数は報道により「1,000」(10-30記載)と「約2,000」で食い違い、要確認。DistroKidは削除は「ごく少数」と説明し申立てを争う姿勢。DistroKidはIFPIのStreaming Integrity Initiativeの署名者に含まれないとの報道。 https://www.musicbusinessworldwide.com/distrokid-confirms-it-has-removed-tracks-in-response-to-umg-claims/ , https://www.hypebot.com/umg-sues-distrokid-for-alleged-ai-slop-and-copyright-theft/ , https://www.musicbusinessworldwide.com/over-50-of-a-major-streaming-services-tracks-come-from-distrokid-and-other-revelations-from-umgs-lawsuit/
- Suno(新規): 2026-09-18 UMG・Sonyが第二訴訟(ボストン、60,202録音、v6の学習が対象)。09-22 Sunoはv6がWarner/BMG/Believeのライセンスコンテンツで学習と説明。10-06 イタリア競争当局がSuno利用規約(09-03発効版)の不公正条項の恐れで調査開始(最終判断ではない)。09-03版規約の許諾範囲にはユーザー入力と出力がモデル改善目的で含まれるとの報道。第一訴訟は12-01に審問予定。 https://thenextweb.com/news/universal-sony-second-lawsuit-suno-60202-recordings , https://www.musicbusinessworldwide.com/suno-faces-investigation-in-italy-over-its-terms-of-service/
  - 注意: 一部の要約に「UMGがSunoと和解」とあるが、別の最新報道ではUMG/Sonyは訴訟継続中。UMG-Suno和解は未確認(Udioとの和解は別件)。
  - 運用上の示唆: Sunoの訴訟・規約は流動的。商用利用権の根拠(有料期間中のダウンロード)を日付付きで保存し、人がSuno公式規約を再確認する。

## 追記 2026-11-04 (新規分のみ。WebFetchは hypebot.com / suno.com / support.distrokid.com で名前解決エラー。すべてWebSearch要約に基づき、公式本文は未確認)
- 件数の食い違い(整理): 訴状は録音1,000件を名指し、調査での累計は約2,000件とも記載との要約。別の数字であり矛盾ではない可能性が高いが、訴状原文は未確認。請求は著作権侵害4カウント+デラウェア州不当取引慣行法1カウント、侵害トラック削除と反復侵害者アカウント停止を求める。 https://www.unite.ai/umg-sues-distrokid-over-ai-slop-and-copyright-infringement/ , https://www.musicweek.com/labels/read/universal-music-group-sues-distrokid-over-alleged-copyright-infringement/094995
- 12-01審問(訂正): Appleの召喚状無効化申立て(Suno訴訟の証拠開示)の審問との要約。和解審問ではない。UMG/Sony対Sunoの和解は確認できず、2026-04に交渉行き詰まりとの報道。WarnerはSunoと和解済み、UMGが和解したのはUdio。 https://musicbusinessworldwide.com/suno-fights-to-make-apple-testify-on-whether-apple-music-could-survive-without-umg-and-sony-claiming-the-majors-use-their-catalogs-as-a-cudgel-to-win-anti-ai-concessions/ , https://www.digitalmusicnews.com/2026/04/09/suno-universal-music-lawsuit-settlement-impasse/
- Suno商用利用(公式ページの検索要約、確認日 2026-11-04、本文は未取得): 無料プランの曲はSuno所有で非商用のみ(help.suno.com)。公式ブログ(2026-08-10付)は有料購読者がダウンロードした曲に商用権、トライアルのダウンロードは個人利用のみ。所有権の文言はWarner提携後に改定との報道。 https://help.suno.com/en/articles/2416769 , https://blog.suno.com/blog/suno-updates-tos , https://www.musicinafrica.net/magazine/suno-adjusts-ai-music-ownership-terms-after-warner-music-partnership
  - 運用上の示唆: 「所有」ではなく「商用ライセンス」の枠組みに変わった可能性があるため、09-03版規約本文を人が読み、確認日付きで保存する。有料期間中のダウンロード分のみ配信対象にする。
- DistroKid公式ヘルプ3記事の本文: 今回も取得不可(未確認)。公式のAI方針変更の報道は見つからず。

## 追記 2026-11-22
- 今回も公式本文は取得不可(support.distrokid.com でWebFetch名前解決失敗)。新規の規約確認はなし。11-09以降の動向(Suno関連の新規訴訟報道、DL上限の再確認など)は research/2026-11-22.md に二次情報・未確認として記載。公式本文での確認は引き続き「未確認」。

## 追記 2026-11-23
- 今回も公式本文は取得不可(support.distrokid.com でWebFetch名前解決失敗)。公式での新規確認はなし。
- 以下はすべて二次情報・未確認(詳細は research/2026-11-23.md): Sunoが11/2付書面で「特定アーティスト・著作物を指定するプロンプトは許可していない」と主張との報道(原文未確認)。2026-11-10時点のDistroKidヘルプ記述を引用する記事に「AI楽曲は100%権利保有が条件」「他人の声の模倣・大量スパム禁止」(ヘルプ本文は未確認)。
- 運用への影響なし: プロンプトはジャンル用語のみ、AI開示は正直に入力、アップロードは厳選、の方針を維持。

## 追記 2026-11-26
- 今回も公式本文は取得不可(support.distrokid.com でWebFetch名前解決失敗)。公式での新規確認はなし。詳細は research/2026-11-26.md。以下はすべて二次情報・未確認。
- DistroKid: ACRCloudがAI生成の可能性ありと判定した曲にタグが付く、とする2026-11-02付ヘルプ記事があるとの記述(単一ソース、該当URL特定不可)。人がアップロード画面・公式ヘルプで有無を確認する。
- Suno: DL上限(2026-09-03開始、Free通算7曲/Pro月20曲/Premier月60曲)を複数報道で再確認。ただし「無料プランはDL不可」とする記事もあり不一致。11-25の「DLは有料限定」の記述は不正確の可能性があるため、人が自分のプランで公式確認する。
- Spotify AI Persona(2026-08)、UMG v. DistroKid(2026-09-15)は変更報道なし・引き続き未確認。
- 運用への影響なし: ジャンル用語のみのプロンプト、正直なAI開示、厳選アップロード、検出回避の加工をしない方針を維持。

## 2026-11-29 追記(確認日: 2026-11-29)
- 公式本文は今回も未取得(support.distrokid.com は WebFetch で ENOTFOUND)。新規の確認事項なし。
- 以下は二次情報・未確認(research/2026-11-29.md 参照): DistroKid の ACRCloud による「AI生成の可能性」タグ(単一ソース・URL未特定)/ UMG v. DistroKid(続報なし)/ Suno のDL上限(Free通算7曲・Pro月20曲、Premierの扱いは報道間で不一致。11-25の「DLは有料限定」は訂正候補)。
- 公式で確認し次第、確認日・版付きで更新すること。

## 追記 2026-12-02
- 公式本文は今回も未取得(www.phileweb.com は WebFetch で ENOTFOUND。DistroKid/Suno/Spotify公式は今回試行せず、前回まで不可のため未確認のまま)。新規の規約確認なし。詳細は research/2026-12-02.md。以下はすべて二次情報・未確認。
- DistroKid: 12月の方針変更報道なし。ACRCloudタグ説は引き続き裏付けなし。
- Suno訴訟: 12-01のApple召喚状審問(別件 5:26-mc-80303、北カリフォルニア)の結果は報道未確認。Apple申立日は報道間で 10/13 と 10/27 の不一致あり。
- Suno規約(再確認のみ): 有料購読中の生成分のみ商用権、無料プラン生成分は商用不可との要約(https://www.musicinafrica.net/magazine/suno-adjusts-ai-music-ownership-terms-after-warner-music-partnership )。
- Spotify: 新規AI方針の報道なし。
- 運用への影響なし。

## 2026-12-03
- 公式本文は取得不可で、新規の規約確認はなし(公式本文は未確認のまま)。詳細は research/2026-12-03.md。以下はすべて二次情報・未確認。
- Apple召喚状の事件番号表記が報道間で割れている: 「3:26-MC-80303-VKD」と「5:26-mc-80303」(12-02記載)。どちらが正しいか未確認。docket原文での確認が必要。
- ある比較表が「DistroKidは部分生成を含めAI不可」としているが、DistroKidはAI楽曲を受け付け、AI開示の仕組みがあるとする多数の記事と矛盾する。外れ値として採用せず、未確認。
- 確認候補(本文は未読): https://newsroom.spotify.com/2025-09-25/spotify-strengthens-ai-protections/
- 運用への影響なし。

## 2026-12-08 (確認日: 2026-12-08 JST。実行環境の日付表示は 2026-12-07)
- 一次情報は未取得・未確認。今回の WebFetch は www.phileweb.com と mubert.com が ENOTFOUND(各1回のみ)。DistroKid/Suno/Spotify の公式本文は今回試行せず、前回まで不可のため未確認のまま。以下はすべて二次情報(検索要約)で、詳細は research/2026-12-08.md。
- DistroKid: 12月の方針変更報道は見つからず(未確認)。従来どおり、権利保有ならAI可、AI Credits で開示、なりすまし・侵害・スパム不可との要約。AI Credits が必須かは未確認。 https://www.digitalmusicnews.com/2026/05/14/distrokid-ai-credit-disclosure-what-it-looks-like/ , https://dynamoi.com/learn/faqs/does-distrokid-accept-ai-music
- UMG v. DistroKid: DistroKid が 12/04 に却下を申立、「UMGが特定したのは数千万リリースのうち5トラックのみ」と主張との報道。出典は Mubert ブログで、原文(Hollywood Reporter)は未確認。UMGの応答期限(2027年1月中旬)、再抗弁(2月上旬)も同ブログのみで未確認。判決・和解なし。訴状側は「明示されたAI音楽の配信自体を問うものではない」とする(二次情報)。 https://mubert.com/blog/distrokid-umg-lawsuit-motion-to-dismiss , https://www.digitalmusicnews.com/2026/09/15/universal-music-distrokid-lawsuit/ , https://www.musicbusinessworldwide.com/files/2026/09/Stamped-Complaint-UMG-DistroKid.pdf
- Apple召喚状(Suno訴訟): 12-01審問の結果は報道未確認。「11/04に申立がマサチューセッツへ移送」とする記述があるが日付が混在し矛盾、移送の有無は未確認。docket番号の表記割れ(5:26-mc-80303 / 3:26-MC-80303)も未解決。 https://www.digitalmusicnews.com/2026/11/04/suno-apple-subpoena-opposition/ , https://musicbusinessworldwide.com/suno-fights-to-make-apple-testify-on-whether-apple-music-could-survive-without-umg-and-sony-claiming-the-majors-use-their-catalogs-as-a-cudgel-to-win-anti-ai-concessions/
- Spotify: 12月の新規方針なし。AIクレジット開示は任意/ベータ、スパムフィルタ・なりすまし規制との要約(二次情報)。公式本文は未確認。 https://newsroom.spotify.com/2025-09-25/spotify-strengthens-ai-protections/ , https://digitalmusicnews.com/2026/03/06/ai-rules-at-major-streaming-platforms
- Suno: 12月の方針変更報道なし。9/3のDL枠組み変更は配信側規約を自動で変えるものではないとのガイド記述(二次情報)。商用条件・DL上限は公式未確認のまま、人が自プランで確認する。 https://jackrighteous.com/ja/blogs/guides-using-suno-ai-music-creation/distribute-suno-music-after-september-3-spotify-distrokid-youtube
- 他社比較(TuneCoreは許諾データ学習モデルのみ、CD Babyは一部AIトラックも不可との記述)は二次情報・未確認。DistroKid利用のため参考のみ。
- 運用への影響なし: ジャンル用語のみのプロンプト、正直なAI開示、週1〜2曲までの厳選、検出回避の加工をしない方針を維持。却下申立の報道を理由にした方針変更や急ぎのアップロードはしない。
