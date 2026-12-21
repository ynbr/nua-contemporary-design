# 第14回 技術多様性とAI時代のデザイン

!!! abstract "この回の位置づけ"
    **対応する到達目標**：3（人間像・社会像・技術観を批判的に読み解ける）、4（包摂・排除・権力・環境・文化に関わる実践であることを指摘できる）、5（身近なデザインを複数の視点から論じられる）
    **今日の問い**：AI で何かが「できた」とき、私たちは何をつくったのか。AI がつくり方を一つにそろえていくとき、ほかのつくり方は、どこに残せるのか。
    **AI に任せられること**：たくさんの例から「らしい」形をすばやく出すこと。
    **任せられないこと**：何を基準にそろえるか、そろえたことで何を落としたかを、自分の制作の中で確かめること。

!!! abstract "今日の年表"
    | 年 | 場所 | できごと | 節 |
    |---|---|---|---|
    | 1951 | アメリカ | ケージが、易の占いで音を決めて《易の音楽》を書く | 4 |
    | 1956 | アメリカ | ニューウェル、ショー、サイモンが、定理を証明するプログラムをつくる | 3 |
    | 1958 | アメリカ | 神経細胞をまねて学習する仕組み（パーセプトロン）が発表される | 3 |
    | 1959 | アメリカ | サミュエルが「機械学習」という言葉を使う（第1回） | 3 |
    | 1966 | ドイツ | ナーケが、確率で線を選ぶプログラムで《Walk Through Raster》を描く | 3 |
    | 1969 | アメリカ | サイモン『システムの科学』（第1回・第7回） | 3 |
    | 2012 | カナダ | トロント大学のチームの深層学習が、画像を見分ける競技で大差をつけて勝つ | 3 |
    | 2017 | 研究 | グーグルの研究者たちが、トランスフォーマーの論文を発表する | 3 |
    | 2016 | 思想 | ホイが「宇宙技芸」を論じる本を出す（邦訳2022） | 5 |
    | 2018 | 東京 | Synflux が、型紙を自動でつくる Algorithmic Couture β を試作する | 4 |
    | 2018 | モントリオール | バサンタが、二台のスキャナーで画像を生む作品を発表する | 4 |
    | 2023 | 京都 | johnsmith と吉川歩が《Drawing 機械の手と人の手》を発表する | 4 |
    | 2023 | アフリカ各地 | Masakhane が Prix Ars Electronica の賞を受ける | 5 |
    | 2024 | 研究 | ドーシとハウザーが、AI の手を借りた短編小説の実験を発表する | 2 |
    | 2024 | セネガル・フランス | セスキュティが、織機の計算機《Nosukaay》で最高賞を受ける | 5 |
    | 2025 | 中国・湖南 | スンが《AI Nüshu》を発表する | 5 |
    | 2026 | 日本 | 久保田暢《AI's Silent Omissions》、Data Workers' Inquiry が受賞する | 2・3 |

    今日は、AI の仕組みを、これまでの回で見てきたデザインの歴史の続きとして読みます。そのため、節の順と年の順が入れ替わります。

## 0. 前回のミニレポートから（10分）

前回のミニレポートは80件でした。

!!! info "問1　いちばん分かりにくかったもの"
    「特になし」が66%でした。分かりにくかったものは、自治＝自律的デザイン18%、モア・ザン・ヒューマン・デザイン10%、多元世界6%です。
    自治＝自律的デザインを、レジュメの言い方でもう一度置いておきます。**外の専門家ではなく、共同体が、自分たちの暮らし方とその先をデザインしていくこと**です。オアハカの村が、携帯電話の網を自分たちで選び、運営していたのがその例でした。今日の節5で、同じことを AI について考えます。

**1｜素材の向こうにいる人**（問2、80件）

問2では、自分の専攻で使う素材を一つ選び、それに関わる人間以外のものと人を挙げてもらいました。植物から来る素材（木・紙・繊維・染料）を選んだ人がいちばん多く、80件のうち32件です。人間以外のものを具体的に挙げたのは77件でした。

一方で、**人を具体的に挙げたのは52件**です。残りの28件は、植物や土や動物は書いてあるのに、それを育てた人、運んだ人、加工した人が抜けていました。素材を「相手」として見ようとすると、まず人間以外のものに目が向きます。それは前回のねらいどおりです。ただ、素材の向こうには、たいてい人もいます。

今日の AI の話にも、同じ形があります。AI が出す文章や絵の向こうには、それを書いたり描いたりした大勢の人がいます。節2で、その人たちがどこへ行ったのかを考えます。

**2｜何が変わるか**（問2、80件）

素材を相手として見たとき、何が変わるか。**つくり方と、つくったものの説明の仕方の両方**を挙げたのが41件で、いちばん多くなりました。変わり方を具体的に書けていたのは80件のうち61件です。「大切にする」「感謝する」で止まった答えは、わずかでした。

**3｜モア・ザン・ヒューマン・デザインを、もっと聞きたい**（問3、2件）

前回は、節7の「誰が代わりに話し、誰が直せるか」を、時間内に話しきれませんでした。前回のレジュメの節7を読んでおいてください。席に座れない相手の代わりに誰が話すのかという問いは、第15回でもう一度扱います。

## 1. 今日の問い

画像を出す AI に「夕暮れの港町、水彩」と打ち込むと、数秒で、それらしい絵が出てきます。何度か押せば、少しずつ違う絵が並びます。どれも上手です。

それでも、並んだ絵を見ていると、どこかで見たことがある気がしてきます。夕暮れの空の色も、港の舟の描き方も、「水彩らしい」にじみも、よくあるものに落ち着いている。初めて見るはずなのに、知っている絵です。

第1回で、生成 AI の多くが「会話」の形をしていることに触れました。検索窓でもフォームでもありえたのに、会話の形が選ばれた。その結果、私たちは画面の向こうに、考えて答えてくれる誰かを思い浮かべやすくなっています。絵も同じで、画面の向こうに「描いてくれた誰か」がいるように感じます。

けれども、その「誰か」は、何をしているのでしょうか。今日はそれを、これまでの回で見てきたデザインの歴史の続きとして読みます。

**今日の問い**：AI で何かが「できた」とき、私たちは何をつくったのか。AI がつくり方を一つにそろえていくとき、ほかのつくり方は、どこに残せるのか。

## 2. 生成ではなく、複製

生成 AI の「生成」は、何もないところから新しいものを生むような響きを持っています。実際には、AI は大量の例から学んだ関係を使って、新しい出力をつくっています。今日はそれを、あえて**すでにある大量の例から型を取り出し、その型の変種をつくること**として読んでみます。

ここで第2回と第3回を思い出してください。第2回では、手仕事が分業と機械の量産に置き換わっていく過程を見ました。名前の残らない職人がつくってきた型が、工場で同じ形のまま大量につくられるようになります。第3回では、その量産を支える**規格化**（テュピジールング, Typisierung）と標準を見ました。そこで出した答えは、よい量産品とは「誰の体と誰の手間を基準にしたのかを、つくった人が言えるもの」でした。

生成 AI も、型から量産する技術として読めます。違うのは、型の決まり方です。工場の規格は、誰かが寸法を決め、図面に書きました。生成 AI の型は、誰も図面に書いていません。何億もの文章や画像から学んだ、**平均のようなもの**から出てきます。

メディアアーティストで研究者の徳井直生は、新しい本で、生成 AI を「生成」よりも複製に近い技術として捉え直しています（「さらに調べるなら」に挙げた本）。複製といっても、一枚の絵をそのまま写すコピーではありません。大量の例に共通する型を取り出して、そこから少しずつ違うものをいくつもつくる。今日はこの見方を借りて、話を進めます。

型が平均から出てくると、何が起きるでしょうか。出てくるものは、平均に引き寄せられることがあります。

!!! example "見てみる：AI の手を借りた短編小説"
    経営学の研究者アニル・ドーシ（Anil R. Doshi）とオリバー・ハウザー（Oliver P. Hauser）は、オンラインで人を集めて、短い小説を書いてもらう実験をしました[^doshi]。AI から話のアイデアをもらえる人と、もらえない人に分けます。
    AI のアイデアを借りた小説は、一つずつ読むと、より創造的で、よく書けていて、楽しめると評価されました。とくに、書く前のテストで創造性の得点が低かった人ほど、よくなりました。
    ところが、AI を借りた小説どうしを比べると、互いに**似ていました**。この実験の条件（数行の短い小説を書く課題）では、一人ひとりの出来は上がったのに、集まった小説全体の幅は狭くなったのです。

この結果は、二つのことを示しています。

一つは、底上げです。書くのが苦手な人も、AI の手を借りれば、それなりの小説を書けます。ただし、その「それなり」の基準は、自分で決めたものではありません。大量の小説の平均から来ています。第3回の言い方を借りれば、**誰の手間を基準にしたのかが、つくった本人にも言えない**量産品です。

もう一つは、熟達です。この実験では、創造性の得点が高かった人には、AI のアイデアはあまり効きませんでした。ここから先は実験の外の問いです。手間をかけて身につけた力が、平均からはみ出すところにあるのだとすれば、誰もが AI を使って平均のあたりに集まったとき、はみ出すことの価値は、かえって見えにくくなるのではないでしょうか。

では、その平均は、誰の文章や絵からできているのでしょうか。素材の向こうに人がいたのと同じように、AI の型の向こうにも、文章を書いた記者や、絵を描いた画家がいます。アメリカでは、新聞社や画家が AI の会社を相手に、自分たちの仕事が無断で学習に使われたと訴える裁判を起こしています。この講義の時点で、無断で学習に使ってよいかどうかの判断は、まだどの裁判でも出ていません。それでも、**平均の材料になった人たちは、自分の仕事がどう使われるかを決める席に座っていなかった**。その事実は、判決を待たずに確かめられます。

平均の材料をそろえる手前にも、人がいます。集めた画像に「これは手」「これは犬」と名前を付けたり、AI に見せてはいけない投稿をふるい分けたりする人たちです。

!!! example "見てみる：AI をつくる人たちの職場"
    研究者のミラグロス・ミセリ（Milagros Miceli）が率いる [Data Workers' Inquiry](https://data-workers.org/) では、データにラベルを付けたり投稿を審査したりして AI を支えている労働者自身が、研究者として自分の職場を調べます。調べた結果は、映像やジン（小冊子）にして公開されています。Prix Ars Electronica 2026 のデジタル・ヒューマニティ部門で、優秀賞を受けました（[作品ページ](https://archive.aec.at/prix/319125/)、[紹介の映像](https://www.youtube.com/watch?v=tAMqrXlEPDI)）。

## 3. 規則を書くか、確率を学ぶか

AI は、どうやって型を取り出しているのでしょうか。ここで、第1回と第7回に戻ります。

第1回では、1959年にアーサー・サミュエル（Arthur Samuel）が「機械学習」という言葉を使ったことを見ました。サミュエルは、チェッカー（西洋のボードゲーム）のプログラムに、対局を重ねるほど強くなる仕組みを入れました。勝ち方を人が一つずつ書き込むのではなく、プログラムが自分で覚えていく。名前はそこから来ています。

第7回では、ハーバート・サイモン（Herbert A. Simon）が『システムの科学』で、デザインを問題解決として定めたことを見ました。サイモンは、デザインの理論家である前に、人工知能の研究を始めた一人でもあります。『システムの科学』より十年以上前に、アレン・ニューウェル（Allen Newell）、クリフ・ショー（Cliff Shaw）と組んで、数学の定理を証明するプログラムをつくっています。「問題はうまく分ければ解ける」という第7回の考え方は、コンピュータに考えさせる研究と、同じところから育ちました。

ここから、コンピュータに何かをつくらせる道が、大きく二つに分かれていきます。

一つめは、**人が規則を書く**道です。こういうときはこう描く、という手順を、人が一つずつプログラムに書き込みます。

二つめは、**データから確率を学ぶ**道です。今の生成 AI はこちらに当たります。仕組みの骨組みと、何を学ばせるかの目的は人が設計しますが、こういうときはこう書く、という規則を一つずつ書く人はいません。たとえば文章を書く AI は、それまでの文の流れから、次に来そうな語を確率で選び、選んだ語を足して、また次を選ぶ、ということを繰り返しています。どの語が来やすいかは、人が書いたのではなく、大量の文章から学んだものです。

では、「データから学ぶ」とは、具体的に何をしているのでしょうか。これが**機械学習**の中身です。手書きの数字を読むプログラムで考えます。人が「7は、上に横線があって、右上から斜めに下りる」と規則を書く代わりに、「これは7」と答えの付いた手書きの数字を何万枚も見せます。プログラムの中には、調整できる数がたくさん並んでいて、最初はでたらめです。一枚ごとに答え合わせをし、外れたら、外れが少し小さくなる方向へ中の数を少しずつ直す。これを何万回も繰り返すと、初めて見る手書きの7も当てられるようになります。規則はどこにも書かれていません。たくさんの数の並び方として、プログラムの中に残るだけです。

<figure style="margin:1.5em auto;width:100%;max-width:720px"><svg id="f14-ml" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" role="img" aria-labelledby="f14-ml-t f14-ml-d" style="width:100%;max-width:720px;height:auto;display:block;margin:0 auto;font-family:inherit"><title id="f14-ml-t">機械学習の答え合わせの繰り返し</title><desc id="f14-ml-d">四つの箱が輪になっている。一、答えの付いた例を見せる（手書きの7の画像と、答え「7」）。二、プログラムが中の数を使って予想する（例：「1」）。三、答え合わせをして、どれだけ外れたかを測る。四、外れが少し小さくなる方向へ、中の数を少しずつ直す。そして一に戻る。これを何万回も繰り返す。中央には、調整できる数が並んだ格子があり、規則は書かれず、数の並び方として残ることを示す。</desc><style>@media screen and (prefers-reduced-motion: no-preference){#f14-ml .k0{animation:f14k0 8s infinite}@keyframes f14k0{0%,0%{stroke:#222;stroke-width:1.5px}2%,23%{stroke:#3f51b5;stroke-width:3px}25%,100%{stroke:#222;stroke-width:1.5px}}#f14-ml .k1{animation:f14k1 8s infinite}@keyframes f14k1{0%,25%{stroke:#222;stroke-width:1.5px}27%,48%{stroke:#3f51b5;stroke-width:3px}50%,100%{stroke:#222;stroke-width:1.5px}}#f14-ml .k2{animation:f14k2 8s infinite}@keyframes f14k2{0%,50%{stroke:#222;stroke-width:1.5px}52%,73%{stroke:#3f51b5;stroke-width:3px}75%,100%{stroke:#222;stroke-width:1.5px}}#f14-ml .k3{animation:f14k3 8s infinite}@keyframes f14k3{0%,75%{stroke:#222;stroke-width:1.5px}77%,98%{stroke:#3f51b5;stroke-width:3px}100%,100%{stroke:#222;stroke-width:1.5px}}}</style><rect width="800" height="600" rx="12" fill="#fff"/><g data-center="1" transform="translate(0 0)"><rect class="k0" x="70" y="70" width="280" height="130" rx="10" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="210.0" y="120" font-size="17" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">① 答えの付いた例を見せる</text><text x="210.0" y="158" font-size="14" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">手書きの数字の画像と、答え「7」</text><rect class="k1" x="450" y="70" width="280" height="130" rx="10" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="590.0" y="120" font-size="17" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">② 中の数を使って予想する</text><text x="590.0" y="158" font-size="14" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">最初はでたらめ（例：「1」）</text><rect class="k2" x="450" y="400" width="280" height="130" rx="10" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="590.0" y="450" font-size="17" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">③ 答え合わせをする</text><text x="590.0" y="488" font-size="14" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">どれだけ外れたかを測る</text><rect class="k3" x="70" y="400" width="280" height="130" rx="10" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="210.0" y="450" font-size="17" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">④ 中の数を少し直す</text><text x="210.0" y="488" font-size="14" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">外れが小さくなる方向へ</text><path d="M350 135 L448 135 M436.0 128.0 L448 135 L436.0 142.0" fill="none" stroke="#222" stroke-width="2" stroke-linejoin="round"/><path d="M590 200 L590 398 M597.0 386.0 L590 398 L583.0 386.0" fill="none" stroke="#222" stroke-width="2" stroke-linejoin="round"/><path d="M450 465 L352 465 M364.0 472.0 L352 465 L364.0 458.0" fill="none" stroke="#222" stroke-width="2" stroke-linejoin="round"/><path d="M210 400 L210 202 M203.0 214.0 L210 202 L217.0 214.0" fill="none" stroke="#222" stroke-width="2" stroke-linejoin="round"/><text x="400" y="238" font-size="14" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">プログラムの中の数</text><rect x="300" y="260" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="317" y="272" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.3</text><rect x="340" y="260" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="357" y="272" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">-1.2</text><rect x="380" y="260" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="397" y="272" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.8</text><rect x="420" y="260" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="437" y="272" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">2.1</text><rect x="460" y="260" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="477" y="272" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">-0.4</text><rect x="300" y="290" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="317" y="302" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">1.5</text><rect x="340" y="290" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="357" y="302" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.0</text><rect x="380" y="290" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="397" y="302" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">-0.7</text><rect x="420" y="290" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="437" y="302" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.9</text><rect x="460" y="290" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="477" y="302" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.2</text><rect x="300" y="320" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="317" y="332" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">-2.0</text><rect x="340" y="320" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="357" y="332" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.6</text><rect x="380" y="320" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="397" y="332" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">1.1</text><rect x="420" y="320" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="437" y="332" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">-0.3</text><rect x="460" y="320" width="34" height="24" rx="3" fill="#eef0fa" stroke="#3f51b5" stroke-width="1"/><text x="477" y="332" font-size="11" font-weight="normal" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">0.5</text><text x="400" y="368" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">何万回も繰り返すと、規則を書かなくても当たるようになる</text></g></svg><figcaption style="font-size:.85em;text-align:center;margin-top:.5em">図　機械学習の答え合わせの繰り返し（Wolfram 2023 を元に、要素を減らして筆者作成。中の数は説明のための仮のもの）</figcaption></figure>

文章を書く AI も、同じやり方で学びます。違うのは、答えを付けるのが人ではなく、文章そのものだという点です。大量の文章の続きを隠して次の語を当てる練習を繰り返し、外れるたびに中の数を直します。一方、画像に「これは手」と名前を付けるような答えは、人が付けています。節2で見たデータの労働者の仕事は、ここで使われます。サミュエルのチェッカーのプログラムも、対局の結果をもとに中の数を直していく点で、この考え方の早い例でした。

ただし、いまの AI で直される数は、何十億にもなります。これだけの数を扱えるのは、ニューラルネットワーク（neural network）と呼ばれる仕組みを使っているからです。脳の神経細胞のつながりを手本に考えられた仕組みで、小さな計算の単位が、網の目のようにつながっています。一つひとつの単位は、前から届いた数に、それぞれの「重み」をかけて足し合わせ、その結果を次の単位へ渡すだけです。先の図の「プログラムの中の数」は、この重みのことです。単位を縦に並べた列を層と呼び、層を何段も重ねるほど、細かな違いを見分けられるようになります。

<figure style="margin:1.5em auto;width:100%;max-width:720px"><svg id="f14-nn" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" role="img" aria-labelledby="f14-nn-t f14-nn-d" style="width:100%;max-width:720px;height:auto;display:block;margin:0 auto;font-family:inherit"><title id="f14-nn-t">ニューラルネットワークの層と重み</title><desc id="f14-nn-d">左から右へ、4つの層が並ぶ。左端の入力の層は、手書きの数字の点の明るさを受け取る。中の二つの層では、小さな計算の単位が前の層のすべての単位と線でつながり、線の太さが重みの大きさを表す。各単位は届いた数に重みをかけて足し、次の層へ渡す。右端の出力の層には「1」「7」「9」の三つの答えの候補があり、「7」の確率がいちばん高い。答え合わせで直されるのは、この線の重みである。</desc><style>@media screen and (prefers-reduced-motion: no-preference){#f14-nn .n0{animation:f14n0 8s infinite}@keyframes f14n0{0%,0%{fill:#fff}3%,44%{fill:#dfe3f7}50%,100%{fill:#fff}}#f14-nn .e0{animation:f14e0 8s infinite}@keyframes f14e0{0%,8%{stroke:#bbb}11%,48%{stroke:#3f51b5}54%,100%{stroke:#bbb}}#f14-nn .n1{animation:f14n1 8s infinite}@keyframes f14n1{0%,18%{fill:#fff}21%,62%{fill:#dfe3f7}68%,100%{fill:#fff}}#f14-nn .e1{animation:f14e1 8s infinite}@keyframes f14e1{0%,26%{stroke:#bbb}29%,66%{stroke:#3f51b5}72%,100%{stroke:#bbb}}#f14-nn .n2{animation:f14n2 8s infinite}@keyframes f14n2{0%,36%{fill:#fff}39%,80%{fill:#dfe3f7}86%,100%{fill:#fff}}#f14-nn .e2{animation:f14e2 8s infinite}@keyframes f14e2{0%,44%{stroke:#bbb}47%,84%{stroke:#3f51b5}90%,100%{stroke:#bbb}}#f14-nn .n3{animation:f14n3 8s infinite}@keyframes f14n3{0%,54%{fill:#fff}57%,98%{fill:#dfe3f7}104%,100%{fill:#fff}}}</style><rect width="800" height="600" rx="12" fill="#fff"/><g data-center="1" transform="translate(-43 -10)"><g class="e0" stroke="#bbb" fill="none"><line x1="150" y1="195" x2="330" y2="160" stroke-width="1"/><line x1="150" y1="195" x2="330" y2="230" stroke-width="0.6"/><line x1="150" y1="195" x2="330" y2="300" stroke-width="1.5"/><line x1="150" y1="195" x2="330" y2="370" stroke-width="3.6"/><line x1="150" y1="195" x2="330" y2="440" stroke-width="0.6"/><line x1="150" y1="265" x2="330" y2="160" stroke-width="0.6"/><line x1="150" y1="265" x2="330" y2="230" stroke-width="2.6"/><line x1="150" y1="265" x2="330" y2="300" stroke-width="0.6"/><line x1="150" y1="265" x2="330" y2="370" stroke-width="1"/><line x1="150" y1="265" x2="330" y2="440" stroke-width="2.6"/><line x1="150" y1="335" x2="330" y2="160" stroke-width="0.6"/><line x1="150" y1="335" x2="330" y2="230" stroke-width="2.6"/><line x1="150" y1="335" x2="330" y2="300" stroke-width="0.6"/><line x1="150" y1="335" x2="330" y2="370" stroke-width="0.6"/><line x1="150" y1="335" x2="330" y2="440" stroke-width="0.6"/><line x1="150" y1="405" x2="330" y2="160" stroke-width="1.5"/><line x1="150" y1="405" x2="330" y2="230" stroke-width="1.5"/><line x1="150" y1="405" x2="330" y2="300" stroke-width="0.6"/><line x1="150" y1="405" x2="330" y2="370" stroke-width="0.6"/><line x1="150" y1="405" x2="330" y2="440" stroke-width="0.6"/></g><g class="e1" stroke="#bbb" fill="none"><line x1="330" y1="160" x2="510" y2="160" stroke-width="2.6"/><line x1="330" y1="160" x2="510" y2="230" stroke-width="1.5"/><line x1="330" y1="160" x2="510" y2="300" stroke-width="0.6"/><line x1="330" y1="160" x2="510" y2="370" stroke-width="2.6"/><line x1="330" y1="160" x2="510" y2="440" stroke-width="0.6"/><line x1="330" y1="230" x2="510" y2="160" stroke-width="0.6"/><line x1="330" y1="230" x2="510" y2="230" stroke-width="3.6"/><line x1="330" y1="230" x2="510" y2="300" stroke-width="3.6"/><line x1="330" y1="230" x2="510" y2="370" stroke-width="2.6"/><line x1="330" y1="230" x2="510" y2="440" stroke-width="0.6"/><line x1="330" y1="300" x2="510" y2="160" stroke-width="2.6"/><line x1="330" y1="300" x2="510" y2="230" stroke-width="2.6"/><line x1="330" y1="300" x2="510" y2="300" stroke-width="1.5"/><line x1="330" y1="300" x2="510" y2="370" stroke-width="0.6"/><line x1="330" y1="300" x2="510" y2="440" stroke-width="0.6"/><line x1="330" y1="370" x2="510" y2="160" stroke-width="0.6"/><line x1="330" y1="370" x2="510" y2="230" stroke-width="2.6"/><line x1="330" y1="370" x2="510" y2="300" stroke-width="0.6"/><line x1="330" y1="370" x2="510" y2="370" stroke-width="1"/><line x1="330" y1="370" x2="510" y2="440" stroke-width="1.5"/><line x1="330" y1="440" x2="510" y2="160" stroke-width="0.6"/><line x1="330" y1="440" x2="510" y2="230" stroke-width="2.6"/><line x1="330" y1="440" x2="510" y2="300" stroke-width="0.6"/><line x1="330" y1="440" x2="510" y2="370" stroke-width="2.6"/><line x1="330" y1="440" x2="510" y2="440" stroke-width="1"/></g><g class="e2" stroke="#bbb" fill="none"><line x1="510" y1="160" x2="670" y2="230" stroke-width="2.6"/><line x1="510" y1="160" x2="670" y2="300" stroke-width="3.6"/><line x1="510" y1="160" x2="670" y2="370" stroke-width="0.6"/><line x1="510" y1="230" x2="670" y2="230" stroke-width="0.6"/><line x1="510" y1="230" x2="670" y2="300" stroke-width="2.6"/><line x1="510" y1="230" x2="670" y2="370" stroke-width="2.6"/><line x1="510" y1="300" x2="670" y2="230" stroke-width="3.6"/><line x1="510" y1="300" x2="670" y2="300" stroke-width="0.6"/><line x1="510" y1="300" x2="670" y2="370" stroke-width="1"/><line x1="510" y1="370" x2="670" y2="230" stroke-width="0.6"/><line x1="510" y1="370" x2="670" y2="300" stroke-width="2.6"/><line x1="510" y1="370" x2="670" y2="370" stroke-width="3.6"/><line x1="510" y1="440" x2="670" y2="230" stroke-width="0.6"/><line x1="510" y1="440" x2="670" y2="300" stroke-width="2.6"/><line x1="510" y1="440" x2="670" y2="370" stroke-width="0.6"/></g><circle class="n0" cx="150" cy="195" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n0" cx="150" cy="265" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n0" cx="150" cy="335" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n0" cx="150" cy="405" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n1" cx="330" cy="160" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n1" cx="330" cy="230" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n1" cx="330" cy="300" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n1" cx="330" cy="370" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n1" cx="330" cy="440" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n2" cx="510" cy="160" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n2" cx="510" cy="230" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n2" cx="510" cy="300" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n2" cx="510" cy="370" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n2" cx="510" cy="440" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n3" cx="670" cy="230" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><circle class="n3" cx="670" cy="300" r="17" fill="#fff" stroke="#3f51b5" stroke-width="3"/><circle class="n3" cx="670" cy="370" r="17" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="670" y="230.0" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">1</text><text x="700" y="230.0" font-size="14" font-weight="normal" fill="#666" text-anchor="start" dominant-baseline="middle">確率 0.08</text><text x="670" y="300.0" font-size="16" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">7</text><text x="700" y="300.0" font-size="14" font-weight="bold" fill="#3f51b5" text-anchor="start" dominant-baseline="middle">確率 0.85</text><text x="670" y="370.0" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">9</text><text x="700" y="370.0" font-size="14" font-weight="normal" fill="#666" text-anchor="start" dominant-baseline="middle">確率 0.07</text><text x="150" y="92" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">入力の層</text><text x="150" y="116" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">点の明るさ</text><text x="330" y="92" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">隠れた層</text><text x="330" y="116" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">重みをかけて足す</text><text x="510" y="92" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">隠れた層</text><text x="510" y="116" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">重みをかけて足す</text><text x="670" y="92" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">出力の層</text><text x="670" y="116" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">答えの候補</text><text x="410" y="505" font-size="14" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">線の太さ ＝ 重みの大きさ。答え合わせで直されるのは、この重み</text><text x="410" y="532" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">層を何段も深く重ねたものが、深層学習</text></g></svg><figcaption style="font-size:.85em;text-align:center;margin-top:.5em">図　ニューラルネットワークの層と重み（Rosenblatt 1958、Wolfram 2023 を元に、要素を減らして筆者作成。線の太さと確率の数字は説明のための仮のもの）</figcaption></figure>

層を深く重ねたものを、深層学習（ディープラーニング, deep learning）と呼びます。ここ十数年で、画像や音声を見分ける精度が急に上がったのは、この深層学習によってです。このあと見るトランスフォーマーも、深層学習の仕組みの一つです。

いまの文章の AI の多くは、トランスフォーマー（transformer）と呼ばれる仕組みを使っています。次の語を選ぶたびに、それまでの語のどれにどれだけ注目するかを計算し、その結果から候補ごとの確率を出します。選ぶときは確率にしたがってくじを引くので、いつも1位が選ばれるとは限りません。同じ言葉を打ち込んでも、押すたびに少し違う答えや絵が出てくるのは、このためです。

<figure style="margin:1.5em auto;width:100%;max-width:720px"><svg id="f14-next" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" role="img" aria-labelledby="f14-next-t f14-next-d" style="width:100%;max-width:720px;height:auto;display:block;margin:0 auto;font-family:inherit"><title id="f14-next-t">次の語を確率で選ぶ（トランスフォーマーのしくみを、ごく簡単にしたもの）</title><desc id="f14-next-d">「夕暮れ の 港町 に」の次に来る語を選ぶ流れを三段で示す。一段目：次の語の位置から、それまでの四つの語に線が出ていて、線の太さは、どの語にどれだけ注目したかを表す。港町への線がいちばん太い。二段目：次の語の候補と確率の棒。小さな30％、古い24％、静かな18％、赤い6％、その他22％（数字は説明のための仮のもの）。三段目：確率にしたがって一つを選ぶ。ここではいちばん上ではない「古い」が選ばれ、文の後ろに足されて「夕暮れ の 港町 に 古い」になる。この流れを一語ずつ繰り返す。</desc><style>@media screen and (prefers-reduced-motion: no-preference){#f14-next .s1{animation:f14a1 12s infinite}#f14-next .s2{animation:f14a2 12s infinite}#f14-next .s3{animation:f14a3 12s infinite}@keyframes f14a1{0%{opacity:0}8%,100%{opacity:1}}@keyframes f14a2{0%,25%{opacity:0}35%,100%{opacity:1}}@keyframes f14a3{0%,55%{opacity:0}65%,100%{opacity:1}}}</style><rect width="800" height="600" rx="12" fill="#fff"/><g data-center="1" transform="translate(66 12)"><text x="40" y="40" font-size="15" font-weight="bold" fill="#222" text-anchor="start" dominant-baseline="middle">① それまでの語の、どれにどれだけ注目するかを計算する（線の太さ）</text><g class="s1"><path d="M437.0 150 Q277.5 30.679999999999993 118.0 150" fill="none" stroke="#3f51b5" stroke-width="3.5" stroke-linecap="round" opacity="0.85"/><path d="M459.0 150 Q332.5 49.16 206.0 150" fill="none" stroke="#3f51b5" stroke-width="1.2" stroke-linecap="round" opacity="0.85"/><path d="M481.0 150 Q387.5 67.63999999999999 294.0 150" fill="none" stroke="#3f51b5" stroke-width="7" stroke-linecap="round" opacity="0.85"/><path d="M503.0 150 Q442.5 86.12 382.0 150" fill="none" stroke="#3f51b5" stroke-width="1.5" stroke-linecap="round" opacity="0.85"/></g><rect x="70" y="150" width="96" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="118.0" y="172.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">夕暮れ</text><rect x="180" y="150" width="52" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="206.0" y="172.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">の</text><rect x="246" y="150" width="96" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="294.0" y="172.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">港町</text><rect x="356" y="150" width="52" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="382.0" y="172.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">に</text><rect class="q" x="422" y="150" width="96" height="44" rx="8" fill="#fff" stroke="#3f51b5" stroke-width="2" stroke-dasharray="5 4"/><text class="q" x="470.0" y="172.0" font-size="18" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">？</text><g class="s2"><text x="40" y="248" font-size="15" font-weight="bold" fill="#222" text-anchor="start" dominant-baseline="middle">② 次に来る語の候補と、その確率（数字は説明のための仮のもの）</text><text x="150" y="290" font-size="15" font-weight="normal" fill="#222" text-anchor="end" dominant-baseline="middle">小さな</text><rect x="165" y="278" width="390" height="24" rx="3" fill="#bbb"/><text x="565" y="290" font-size="14" font-weight="normal" fill="#222" text-anchor="start" dominant-baseline="middle">30%</text><text x="150" y="324" font-size="15" font-weight="bold" fill="#3f51b5" text-anchor="end" dominant-baseline="middle">古い</text><rect x="165" y="312" width="312" height="24" rx="3" fill="#3f51b5"/><text x="487" y="324" font-size="14" font-weight="normal" fill="#222" text-anchor="start" dominant-baseline="middle">24%</text><text x="150" y="358" font-size="15" font-weight="normal" fill="#222" text-anchor="end" dominant-baseline="middle">静かな</text><rect x="165" y="346" width="234" height="24" rx="3" fill="#bbb"/><text x="409" y="358" font-size="14" font-weight="normal" fill="#222" text-anchor="start" dominant-baseline="middle">18%</text><text x="150" y="392" font-size="15" font-weight="normal" fill="#222" text-anchor="end" dominant-baseline="middle">赤い</text><rect x="165" y="380" width="78" height="24" rx="3" fill="#bbb"/><text x="253" y="392" font-size="14" font-weight="normal" fill="#222" text-anchor="start" dominant-baseline="middle">6%</text><text x="150" y="426" font-size="15" font-weight="normal" fill="#222" text-anchor="end" dominant-baseline="middle">その他</text><rect x="165" y="414" width="286" height="24" rx="3" fill="#bbb"/><text x="461" y="426" font-size="14" font-weight="normal" fill="#222" text-anchor="start" dominant-baseline="middle">22%</text></g><g class="s3"><text x="40" y="470" font-size="15" font-weight="bold" fill="#222" text-anchor="start" dominant-baseline="middle">③ 確率にしたがって一つ選び（いつも1位とは限らない）、文の後ろに足す → ①に戻る</text><rect x="70" y="500" width="96" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="118.0" y="522.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">夕暮れ</text><rect x="180" y="500" width="52" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="206.0" y="522.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">の</text><rect x="246" y="500" width="96" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="294.0" y="522.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">港町</text><rect x="356" y="500" width="52" height="44" rx="8" fill="#fff" stroke="#222" stroke-width="1.5"/><text x="382.0" y="522.0" font-size="17" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">に</text><rect x="422" y="500" width="96" height="44" rx="8" fill="#fff" stroke="#3f51b5" stroke-width="2.5"/><text x="470.0" y="522.0" font-size="17" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">古い</text></g></g></svg><figcaption style="font-size:.85em;text-align:center;margin-top:.5em">図　次の語を確率で選ぶ流れ（Vaswani ほか 2017、Wolfram 2023 を元に、要素を減らして筆者作成。確率の数字は説明のための仮のもの）</figcaption></figure>

!!! example "見てみる：動きで追う、ニューラルネットワークとトランスフォーマー"
    数学の解説動画で知られる 3Blue1Brown の日本語版が、この節の話を動く図で見せています。[ニューラルネットワークの仕組み](https://www.youtube.com/watch?v=tc8RTtwvd5U)では、手書きの数字を読む網の目と重みを、[GPTとは何か](https://www.youtube.com/watch?v=KlZ-QmPteqM)では、次の語を確率で選ぶ仕組みを扱います（どちらも公式の日本語チャンネル）。

この二つを、「規則で決まる古い AI」と「確率で動く新しい AI」と分けたくなります。けれども、そう単純ではありません。

!!! example "見てみる：規則と確率で描く線（1966年）"
    数学者でコンピュータ・アートの先駆けの一人、フリーダー・ナーケ（Frieder Nake）は、1966年に《Walk Through Raster》というドローイングをプログラムで描きました[^nake]。格子の上に短い線の記号を並べていくのですが、次にどの記号を置くかは、前の記号に応じて決めた**確率**で選ばれます。
    規則を書いたのはナーケです。確率の幅を決めたのも、ナーケです。

ナーケの作品には、規則も確率もあります。1970年代からハロルド・コーエン（Harold Cohen）が育てた絵を描くプログラム AARON も、描き方の規則に、偶然の出来事を組み合わせていました。

だとすると、違いは「確率を使うかどうか」ではありません。**規則と確率を、どこから得るか**です。ナーケやコーエンは、規則を自分で書き、偶然の幅も自分で決めました。今の生成 AI は、人が組んだ仕組みのもとで、どの語や形が来やすいかを大量のデータから学びます。言いかえると、**判断がどこで、誰によって、どれだけ見える形で行われているか**が違うのです。

<figure style="margin:1.5em auto;width:100%;max-width:720px"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 600" role="img" aria-labelledby="f14-rules-t f14-rules-d" style="width:100%;max-width:720px;height:auto;display:block;margin:0 auto;font-family:inherit"><title id="f14-rules-t">規則と確率を、どこから得るか</title><desc id="f14-rules-d">左右二つの流れを並べた図。左は、人が規則と偶然の幅を書き、プログラムがそれにしたがって線を描く（ナーケの1966年の作品の考え方）。右は、大量の文章や画像からプログラムが、どの語や形が来やすいかを学び、それにしたがって出力する（今の生成AI）。右でも、仕組みの骨組みと学ばせる目的は人が設計する。違うのは、規則と確率の出どころだけで、図ではその箱を青で示している。</desc><rect width="800" height="600" rx="12" fill="#fff"/><g data-center="1" transform="translate(0 8)"><text x="205" y="62" font-size="20" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">人が規則を書く</text><text x="205" y="92" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">例：ナーケ《Walk Through Raster》1966</text><rect x="45" y="120" width="320" height="120" rx="8" fill="none" stroke="#3f51b5" stroke-width="2.5"/><text x="205" y="150" font-size="16" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">人が書いた手順</text><text x="205" y="182" font-size="14" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">「次の記号は、前の記号に</text><text x="205" y="206" font-size="14" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">応じた確率で選ぶ」</text><path d="M205 240 L205 282 M199 280 L205 290 L211 280" fill="none" stroke="#222" stroke-width="1.8" stroke-linejoin="round"/><rect x="45" y="290" width="320" height="80" rx="8" fill="none" stroke="#222" stroke-width="1.5"/><text x="205" y="318" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">プログラム</text><text x="205" y="345" font-size="14" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">手順と、人が決めた偶然の幅で選ぶ</text><path d="M205 370 L205 412 M199 410 L205 420 L211 410" fill="none" stroke="#222" stroke-width="1.8" stroke-linejoin="round"/><rect x="45" y="420" width="320" height="80" rx="8" fill="none" stroke="#222" stroke-width="1.5"/><text x="205" y="460" font-size="16" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">線や文章や絵が出てくる</text><text x="595" y="62" font-size="20" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">データから確率を学ぶ</text><text x="595" y="92" font-size="13" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">例：今の生成 AI</text><rect x="435" y="120" width="320" height="120" rx="8" fill="none" stroke="#3f51b5" stroke-width="2.5"/><rect x="455" y="140" width="56" height="70" rx="3" fill="#fff" stroke="#222" stroke-width="1.2"/><rect x="462" y="147" width="56" height="70" rx="3" fill="#fff" stroke="#222" stroke-width="1.2"/><rect x="469" y="154" width="56" height="70" rx="3" fill="#fff" stroke="#222" stroke-width="1.2"/><rect x="476" y="161" width="56" height="70" rx="3" fill="#fff" stroke="#222" stroke-width="1.2"/><line x1="486" y1="165" x2="522" y2="165" stroke="#666" stroke-width="1"/><line x1="486" y1="175" x2="522" y2="175" stroke="#666" stroke-width="1"/><line x1="486" y1="185" x2="522" y2="185" stroke="#666" stroke-width="1"/><line x1="486" y1="195" x2="522" y2="195" stroke="#666" stroke-width="1"/><text x="635" y="158" font-size="16" font-weight="bold" fill="#3f51b5" text-anchor="middle" dominant-baseline="middle">大量の文章や画像</text><text x="635" y="190" font-size="14" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">から、どの語や形が</text><text x="635" y="214" font-size="14" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">来やすいかを学ぶ</text><path d="M595 240 L595 282 M589 280 L595 290 L601 280" fill="none" stroke="#222" stroke-width="1.8" stroke-linejoin="round"/><rect x="435" y="290" width="320" height="80" rx="8" fill="none" stroke="#222" stroke-width="1.5"/><text x="595" y="318" font-size="16" font-weight="bold" fill="#222" text-anchor="middle" dominant-baseline="middle">プログラム</text><text x="595" y="345" font-size="14" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">学んだ確率で選ぶ</text><path d="M595 370 L595 412 M589 410 L595 420 L601 410" fill="none" stroke="#222" stroke-width="1.8" stroke-linejoin="round"/><rect x="435" y="420" width="320" height="80" rx="8" fill="none" stroke="#222" stroke-width="1.5"/><text x="595" y="460" font-size="16" font-weight="normal" fill="#222" text-anchor="middle" dominant-baseline="middle">線や文章や絵が出てくる</text><text x="595" y="530" font-size="12" font-weight="normal" fill="#666" text-anchor="middle" dominant-baseline="middle">※ 仕組みの骨組みと、何を学ばせるかの目的は人が設計する</text><line x1="400" y1="50" x2="400" y2="510" stroke="#ccc" stroke-width="1"/></g></svg><figcaption style="font-size:.85em;text-align:center;margin-top:.5em">図　規則と確率を、どこから得るか（Nake 1966 の作品解説と Wolfram 2023 を元に筆者作成）</figcaption></figure>

この違いは、つくる人にとって大きな意味を持ちます。規則を自分で書くなら、その規則は作者の判断です。どこに偶然を入れ、どこを固めるかも、作者が選んだことです。データから学んだ確率は、そうはいきません。学び方や出し方の設定にもよりますが、**データの中でよく現れた表現ほど、選ばれやすくなる**ことがあります。確率でつくると聞くと、予測のつかない、自由なものが出てきそうに思えます。けれども、データから学んだ確率で出やすいのは、むしろ見慣れたもののほうです。節2の短編小説が似ていった理由も、ここにあります。

見慣れたものが選ばれやすいとき、見慣れないものはどうなるのでしょうか。

!!! example "見てみる：AI が消し去る手"
    画像を出す AI は、5本の指を持つ手を「正しい手」として描こうとし、そうでない手を誤りとして捨てがちです。久保田暢が監督したドキュメンタリー《AI's Silent Omissions》では、AI のエンジニアが、生まれつき手の指の形が違う「裂手」の人やその家族、医療者に話を聞いていきます。そのなかで、エンジニア自身が持っていた「ふつうの体」の思い込みが見えてきます。Prix Ars Electronica 2026 のデジタル・ヒューマニティ部門で、入賞（Honorary Mention）しました（[作品ページ](https://archive.aec.at/prix/319686/)、[予告編](https://vimeo.com/1139619987/684e3d513d)）。

確率でつくる仕組みは、少ないものを「ノイズ」として落としやすい。第3回で、基準にした体から外れた人が、量産品から外されていくのを見ました。同じことが、データの平均でも起きます。

## 4. 再構築とは何か

規則も確率もデータに任せたとき、作者はどこへ行くのでしょうか。

作者が手を離すこと自体は、新しくありません。年表にある1951年、作曲家のジョン・ケージ（John Cage）は、古代中国の占いの本『易経』を使い、音の高さや長さ、強弱などを偶然の操作で決めて、ピアノ曲《易の音楽》を書きました。決めた結果は細かい楽譜に書き留められていて、弾く人が自由に弾くわけではありません。偶然に任せたのは、作曲の途中の選択です。芸術は、AI よりずっと前から、作者の好みや癖から離れようとしてきました。

メディアアーティストの johnsmith は、作ることを一度ばらばらにして、組み直す、という言い方で、このことを論じています。手を離すことは、終わりではありません。手を離したあとで、何をどう組み直すのか。そこに、つくることの中身が移ってきた、という見方です。

AI も、ばらばらにしたものを組み直しています。大量の文章や絵を細かくほどき、確率にしたがって組み直す。その意味では、AI の出力も**再構築**です。けれども、二つの再構築は同じではありません。次の二つの作品で比べてみます。

!!! example "見てみる：二台のスキャナーが生んだ画像（2018年）"
    モントリオールで活動するアーティストのアダム・バサンタ（Adam Basanta）は、2018年に《All We'd Ever Need Is One Another》という作品を発表しました[^basanta]。二台のスキャナーを向かい合わせ、互いを読み取らせると、偶然の画像が次々に生まれます。プログラムが、その画像を既存の美術作品のデータベースと照らし合わせ、ある作品との照合の点数が、作者の決めた83%を超えたものだけを公開します。
    この作品で、ある画家の作品に似ていると判定された画像が公開され、その画家に著作権と商標の侵害で訴えられました。裁判は判決まで行かず、和解で終わったと報告されています[^basanta]。

スキャナーが生んだ画像そのものは、誰の手も通っていません。それでも、装置を組んだのも、何をもって「似ている」とするかの基準を決めたのも、作者でした。公開は自動でも、その手前に判断がいくつも重なっています。**複製と再構築の境目は、描く手よりも、装置と基準を組む側にありました**。

!!! example "見てみる：機械の手と人の手（2023年）"
    johnsmith と吉川歩は、2023年に《Drawing 機械の手と人の手》を発表しました[^drawing]。ロボットアームと抽象画家に、同じ描き方の規則を渡して線を描かせ、どちらが描いたかを明かさずに並べます。
    見る人は、線のかすれや揺れに、つい「人の意図」を読み取ろうとします。けれども、その線を描いたのが機械か人かは、見ても分かりません。

この作品は、意味がどこで生まれるのかを問い直します。線に込められた意図を読み取っているのは、描いた側ではなく、見ている側かもしれない。そうだとすれば、AI の絵を「人が描いたものと見分けられない」と驚くことは、AI の力より、私たちの見方について多くを語っています。

もう一つ、再構築で落ちるものがあります。前回、藍で染めた服の話をしました。「この布は藍で染めた」と書くことは、AI にもすぐにできます。けれども、そう書いても、布は一枚も染まりません。藍を育てる畑も、発酵させる甕も、染める人の手も、文の中には出てきません。**言葉で「ある」と言えることと、ものがそこにあることは違います**。画面の上の言葉や画像だけでは、布を染める工程の代わりにはなりません。ただし、AI を使う制作にも、もの側の工程はあります。電力、計算機、それを冷やす水、出力を選んで直す人の手です。その話は節5で見ます。

アルゴリズムを、もの側の工程に向けた例もあります。

!!! example "見てみる：型紙をつくるアルゴリズム"
    東京のファッションの研究所 Synflux（シンフラックス）が試作した [Algorithmic Couture β](https://synflux.io/projects/ac_beta) は、着る人の体の3Dデータから、その人の寸法に合う型紙を自動でつくる仕組みです。できた型紙は、四角い布の上にテトリスのように隙間なく並べられ、裁断くずを出しません。これまでパタンナー（型紙をつくる職人）が担ってきた工程を機械が受け持ち、着る人は、用意された部品の組み合わせから形や素材、色を選びます（[映像](https://www.youtube.com/watch?v=Zrz0PrTvNzM)）。

ここでアルゴリズムが相手にしているのは、画面の上の「らしさ」ではなく、布の形と体の寸法です。その一方で、型紙を引く判断は機械に移り、着る人の判断は「選ぶこと」に絞られます。どの判断を誰が持つかは、ここでも設計の問題です。

まとめると、ここでは再構築を二つに分けて呼びます。データから「らしさ」を並べ直す AI の再構築と、素材や身体を通して、ものを立ち上げる作り手の再構築です。どちらにも、組み直す規則と、選ぶ判断があります。違うのは、**その規則と判断を、誰が持っているか**です。第9回で見たように、コンピュータの導入は、技術の問題である前に、誰が何を決めるかの問題でした。AI でも同じです。

## 5. こぼれ落ちるものと、技術多様性

節2から節4までを、一つの流れとして見直します。生成 AI は、大量のデータをならした平均から型を取り出し、確率にしたがって組み直します。その平均を決めるのは、どの言語で書かれた文章が多いか、どの国の画像が多いか、どれだけ大きな計算機を動かせるか、です。

その物差しは、ほぼ一つです。データと計算機の偏りは、AI の得意と不得意を分ける大きな理由の一つで、ネット上の文章が多い言語ほど、AI はうまく扱いやすくなります。データの少ない言語や、ネットに載っていない暮らし方は、平均に入る前にこぼれ落ちやすくなります。これは、AI の負の影響として挙げられる**バイアスと公平性**の問題でもあります。

物差しが一つであることは、地球の側にも跡を残します。国際エネルギー機関（IEA）の推計では、世界のデータセンター全体で使う電力は2024年に約415テラワット時で、2030年には約945テラワット時に増える見込みです。AI だけの数字ではありませんが、増える分の大きな理由に AI が挙げられています。同じ巨大な計算機を、どこでも同じように動かす。その前提が、**環境への負荷**として返ってきます。

ここで、前回の最後に少しだけ触れた、哲学者のユク・ホイ（Yuk Hui）の考えを紹介します。

ホイは、技術を一本の進歩の線の上に並べる見方を問い直しました。私たちは、技術といえば、ヨーロッパの近代から生まれた技術が世界中に広がり、どの国もそれを追いかけている、という絵を思い浮かべがちです。ホイは、そうではないと言います。技術は、それぞれの歴史の中で、自然の捉え方や、何をよいとするかの考えと結びついて形をとってきた。ホイは、**技術的な活動を通じて、宇宙の秩序と人の道徳の秩序を結びつけること**を、**宇宙技芸**（コスモテクニクス, cosmotechnics）と呼びました。ここでの「宇宙」は、宇宙開発のことではありません。自然や世界がどう成り立っているかという、**世界の秩序**のことです。この結びつきは、土地に生まれつき備わっているものではなく、歴史の中で変わり、いまも組み直せるものです。

技術がそれぞれの世界の秩序と結びついているなら、技術はもともと一つではありません。ホイは、生きものの多様性と並べて、**技術多様性**（テクノダイバーシティ, technodiversity）を論じています。昔の技術をそのまま守ることではありません。それぞれの歴史の違いを手がかりに、いまの条件の中で、**別の方向の技術を新しくつくり出す**ことです。第13回で見た多元世界が、技術の側にもある、という考え方です。

技術多様性は、AI を捨てて手仕事に戻れ、という話ではありません。いろいろな画風の AI が増えれば多様になる、という話でもありません。画風がいくら変わっても、データを集めて平均をとるという物差しが一つなら、同じことです。問われているのは、**どんな世界の秩序のもとで、誰のために、誰と技術を組むか**です。

!!! example "見てみる：織機でできた計算機"
    アーティストのディアン・セスキュティ（Diane Cescutti）の《Nosukaay》（ウォロフ語で「コンピュータ」の意味）は、西アフリカのマンジャク（Manjak）の人々の織機と、コンピュータの画面を組み合わせたインスタレーションです。見る人は、セネガルのダカールで手織りした布を、キーボードの代わりになでたり触れたりして、コンピュータのもう一つの歴史を語る物語を進めます。織りの知恵を軽んじる選び方をすると、最初からやり直しになります。Prix Ars Electronica 2024 のインタラクティブ・アート部門で、最高賞のゴールデン・ニカを受けました（[作品ページ](https://archive.aec.at/prix/290626/)、[展示の映像](https://www.youtube.com/watch?v=939QlKGURoI)）。

織る技術と計算する技術を一つの流れとして見直すと、計算機の歴史は一本の線ではなくなります。技術多様性を、手と素材で確かめようとする作品です。

!!! example "見てみる：女書を学ぶ AI"
    女書（にょしょ, Nüshu）は、中国の湖南省で、正式な教育から締め出された女性たちが何百年も使い続けた文字です。ユーチエン・スン（Yuqian Sun）の《AI Nüshu（AI女书）》では、二つの AI が、その女性たちのふるまいをまねながら、新しい言葉のしくみをつくり出していきます。Prix Ars Electronica 2025 のデジタル・ヒューマニティ部門で、入賞（Honorary Mention）しました（[作品ページ](https://archive.aec.at/prix/300791/)、[映像](https://www.youtube.com/watch?v=Iyrh_OPA2L0)）。

ここで AI は、平均をとるためではなく、平均の外で生まれた言葉のでき方をたどるために使われています。ただし、AI が女性たちを「まねる」ことが、その人たちの経験を代わりに語ることになっていないか。第13回で残した「誰が代わりに話すのか」という問いは、ここにも当てはまります。

!!! example "見てみる：マオリ語の声を、マオリの手で（ニュージーランド）"
    テ・ヒク・メディア（Te Hiku Media）は、ニュージーランド北部で、マオリ語のラジオ放送を続けてきた団体です。マオリ語を話す人々に呼びかけて声を録音してもらい、マオリ語を文字にする音声認識をつくってきました[^tehiku]。
    大きな AI の会社なら、もっと速く、もっと大量のデータでつくれたかもしれません。テ・ヒク・メディアは、大きな会社がマオリ語の声を条件なしに集めて使うことに、異を唱えてきました。そして自分たちのサービスでは、データを何に使ってよいか、誰が使えるか、誰が責任を持つかを、**カイティアキタンガ・ライセンス**（Kaitiakitanga License）という形で書いています[^tehiku]。カイティアキタンガは、マオリ語で、何かを預かり、守り育てる務めを指す言葉です。

テ・ヒク・メディアがつくったのも、確率で動く音声認識です。技術そのものは、大きな会社のものと大きくは違いません。違うのは、**データを誰が持ち、何のために使うかを、誰が決めるか**です。節0で見た自治＝自律的デザインの、AI 版と言えます。オアハカの村が携帯電話の網を自分たちで運営したように、ここでは AI のデータを、言葉を話す人々が預かっています。

平均からこぼれ落ちたマオリ語は、平均の中に入れてもらうのを待ったわけではありません。別の物差しで、自分たちの技術を組み直しました。

同じ動きは、ほかの地域にもあります。

!!! example "見てみる：アフリカの言語を、アフリカの人々の手で"
    世界の言語のおよそ2,000はアフリカの言語ですが、技術の中にはほとんど表れていません。[Masakhane](https://www.masakhane.io/)（マサカネ）は、アフリカの言語を扱う研究とデータづくりを、アフリカの人々自身が参加して進める草の根の集まりです。植民地の歴史の中で言語が支えられてこなかったことを、問題の出発点に置いています。Prix Ars Electronica 2023 のデジタル・ヒューマニティ部門で、部門賞を受けました（[作品ページ](https://archive.aec.at/prix/277004/)。約8分の紹介映像が見られます）。

## 6. 今日の問いに答える

AI で何かが「できた」とき、私たちは何をつくったのか。

節2から節4で見たように、AI がしているのは、大量の例の平均から型を取り出し、確率にしたがって組み直すことでした。AI で「できた」ものは、その型の変種です。そこで私たちがつくったものがあるとすれば、それは出力そのものより、**何を打ち込み、出てきたものから何を選び、何を捨てたか**という判断のほうです。バサンタの作品で、境目が装置と基準を組む側にあったのと同じです。そうであれば、問われるのは、**どの判断を自分で行い、どの判断を装置やほかの人に任せたかを、説明できるか**です。

AI がつくり方を一つにそろえていくとき、ほかのつくり方は、どこに残せるのか。答えの手がかりは三つあります。

一つめは、**平均からはみ出すところ**です。短編小説の実験で、もともと書ける人に AI が効かなかったのは、その人の力が平均の外にあったからでした。

二つめは、**素材と身体の側**です。「藍で染めた」と書けても、布は染まりません。ものがそこにあるための手間は、言葉や画像の再構築の外に残ります。

三つめは、**別の物差しで技術を組むこと**です。テ・ヒク・メディアは、AI を捨てずに、データの持ち方と使い方を自分たちで決めました。

第2回からずっと、私たちは「よい量産品とは何か」「誰を基準にしたか」を問うてきました。AI は、その問いを、いちばん見えにくい形で突きつけています。基準が、誰の手でも書かれていない平均だからです。だからこそ、**何を基準にそろえたかを言えること**が、AI の時代のデザインの仕事になります。何をデザインと呼ぶかは、次回、第15回で考えます。

## 7. 期末レポートの説明

何を基準にそろえたかを言えるかどうかは、期末レポートで、皆さん自身の文章を使って確かめてもらいます。課題は Google Classroom に出しています（締め切り：2027年1月12日（火））。全文は Classroom で読んでください。レポートは4つのステップで書きます。

1. 各回のキーワードを選び、なぜ重要かを自分の言葉で書く（AI は使わない）
2. その文章をもとに、Gemini で問いを文章にしてもらう
3. Gemini の文章のうち、自分の考えとずれている箇所を選び、何がどう違うかを書く（AI は使わない）
4. 自分の問いを書き出す（AI は誤字の確認だけ）

節2で見たように、AI の文章は平均に引き寄せられることがあります。ステップ1の引っかかりも、Gemini を通すと、よくある問いの形に整えられるかもしれません。ステップ3では、自分の経験や専攻の話がどこで消えたか、**平均からはみ出していたものは何か**を書きます。今日の問いを、自分の手で確かめる作業です。

Gemini の文章の出来は採点しません。AI 検出ツールも使いません。ステップ2のほかに AI を使ったときは、何にどう使ったかを書いてください。申告しても減点はしません。

## 8. 今日のキーワード

- **機械学習**：人が規則を一つずつ書く代わりに、答えの付いた例や大量の文章で練習を繰り返し、外れが小さくなるようにプログラムの中の数を少しずつ直していく方法。1959年にサミュエルがこの名前を使った
- **トランスフォーマー**（transformer）：今の文章の AI の多くが使う仕組み。次の語を選ぶたびに、それまでの語のどれにどれだけ注目するかを計算し、候補ごとの確率を出す
- **技術多様性**（technodiversity）：技術は、それぞれの歴史の中で、自然の捉え方や何をよいとするかと結びついて形をとってきた（宇宙技芸, cosmotechnics）ので、もともと一つではない。その違いを手がかりに、別の方向の技術を新しくつくろうとする考え方（ユク・ホイ）

## 9. ミニレポート

授業時間内に、Google Classroom から配信されるフォームに回答してください。

**問1**（選択式）今日のキーワードのうち、いちばん分かりにくかったものはどれですか。

- 機械学習
- トランスフォーマー
- 技術多様性
- 特に分かりにくいものはなかった

**問2**（200字程度）自分の制作や課題で、生成 AI を使った場面（使っていなければ、使うかもしれない場面）を一つ挙げてください。その場面で、AI に任せたくないこと（自分で決めたい基準）は何か、それはなぜかを書いてください。

**問3**（任意）今日の話で、いちばん引っかかったところ（納得できなかった／もっと聞きたい）を書いてください。質問でもかまいません。

!!! warning "ミニレポートについて"
    問2は、その場で自分が考えたことを書いてもらうための設問です。生成AIに本文を書かせないでください。理由は[はじめに](../index.md#生成aiの利用について)に書いています。

## 10. 次回予告

次回は最終回です。第15回「これから何をデザインと呼ぶのか」。第1回で、デザインという言葉も職能もなかった時代から話を始めました。15回で歩いてきた道を、回の順ではなく、いくつかの筋にまとめ直して振り返ります。第5回で「第15回でもう一度この問いに戻ります」と約束した問い、誰をデザイナーと呼ぶのか、にも戻ります。

## 11. さらに調べるなら

- 徳井直生『[つくることとAI──生成と複製のあいだで](https://bnn.co.jp/products/9784802513555)』ビー・エヌ・エヌ、2026 — 節2の下敷きにした本。前著『[創るためのAI](https://bnn.co.jp/products/9784802512008)』（2021）は、AI が人の創造性をどう広げるかを論じている
- ユク・ホイ『[中国における技術への問い──宇宙技芸試論](https://ndlsearch.ndl.go.jp/books/R100000002-I032321081)』伊勢康平訳、ゲンロン、2022 — 節5の宇宙技芸の本
- ユク・ホイ『[芸術と宇宙技芸](https://ndlsearch.ndl.go.jp/books/R100000002-I033602555)』伊勢康平訳、春秋社、2024 — 芸術の側から技術を考える。デザインや美術を学ぶ人にはこちらが入りやすい
- テッド・チャン「[ChatGPT Is a Blurry JPEG of the Web](https://www.newyorker.com/tech/annals-of-technology/chatgpt-is-a-blurry-jpeg-of-the-web)」*The New Yorker*, 2023 — 生成 AI を、細部の失われた写しにたとえた論考（英語）

本文では扱わなかった事例も挙げておきます。

- Neutone「[Morpho](https://neutone.jp/morpho)」— 自分で用意した音から、自分用の音色を変える AI を学習できる道具。AI を、完成品を出す装置ではなく、自分でつくる楽器として使う例
- Holly Herndon & Mat Dryhurst「[The Call](https://www.serpentinegalleries.org/whats-on/holly-herndon-mat-dryhurst-the-call/)」（Serpentine North、2024〜2025）— イギリス各地の合唱団の声で合唱の AI をつくり、学習データの扱いを参加者と決める仕組みも展示した（英語）
- Local Contexts「[Traditional Knowledge Labels](https://localcontexts.org/labels/traditional-knowledge-labels/)」— 先住民の共同体が、自分たちの知識や資料の使い方の条件を、ラベルで示す仕組み（英語）
- Glaze Project「[Glaze](https://glaze.cs.uchicago.edu/what-is-glaze.html)」— 画家の作品画像に小さな加工をして、画風の学習を妨げようとする道具（英語）

## 12. 参考文献

[^doshi]: Doshi, A. R., & Hauser, O. P. (2024). Generative AI enhances individual creativity but reduces the collective diversity of novel content. *Science Advances*, 10(28), eadn5290. <https://doi.org/10.1126/sciadv.adn5290>
[^nake]: Digital Art Museum. Frieder Nake, *Walk Through Raster* (1966). <https://dam.org/museum/artists_ui/artists/nake-frieder/walk-through-raster/>
[^basanta]: Basanta, A. (2018). *All We'd Ever Need Is One Another*. <https://adambasanta.com/allwedeverneed.php> ／ Craig, C., & Kerr, I. (2021). The Death of the AI Author. *Ottawa Law Review*, 52(1), 33–86. <https://rdo-olr.org/the-death-of-the-ai-author/>（訴えと和解）
[^drawing]: johnsmith・吉川歩 (2023).《Drawing 機械の手と人の手》Artists Fair Kyoto 2023. <https://johnsmithstudios.com/works/drawing-machine-hand/>
[^tehiku]: Te Hiku Media. Papa Reo. <https://papareo.nz/> ／ Kaitiakitanga License. <https://kaituhi.nz/kaitiakitanga> ／ A Practical Guide to Creating Your Own Stewardship License (2024). <https://blog.papareo.nz/a-practical-guide-to-creating-your-own-stewardship-license/>

- 徳井直生 (2026).『つくることとAI──生成と複製のあいだで』ビー・エヌ・エヌ. ISBN 978-4-8025-1355-5. <https://bnn.co.jp/products/9784802513555>（節2の下敷き）
- *The New York Times Company v. Microsoft Corporation et al.*, No. 1:23-cv-11195 (S.D.N.Y., filed Dec. 27, 2023). <https://www.courthousenews.com/wp-content/uploads/2023/12/new-york-times-microsoft-open-ai-complaint.pdf> ／ *Andersen et al. v. Stability AI Ltd. et al.*, No. 3:23-cv-00201 (N.D. Cal.). Order of Aug. 12, 2024. <https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00201/pdf/USCOURTS-cand-3_23-cv-00201-2.pdf>
- Samuel, A. L. (1959). Some Studies in Machine Learning Using the Game of Checkers. *IBM Journal of Research and Development*, 3(3), 210–229. <https://doi.org/10.1147/rd.33.0210>
- Newell, A., & Simon, H. A. (1956). The logic theory machine: A complex information processing system. *IRE Transactions on Information Theory*, 2(3), 61–79. <https://doi.org/10.1109/TIT.1956.1056797>
- Rosenblatt, F. (1958). The perceptron: A probabilistic model for information storage and organization in the brain. *Psychological Review*, 65(6), 386–408. https://doi.org/10.1037/h0042519
- Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2017). ImageNet classification with deep convolutional neural networks. *Communications of the ACM*, 60(6), 84–90. https://doi.org/10.1145/3065386 （初出は NeurIPS 2012）
- Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). Attention Is All You Need. *Advances in Neural Information Processing Systems 30*. <https://arxiv.org/abs/1706.03762>
- Wolfram, S. (2023, February 14). What Is ChatGPT Doing … and Why Does It Work? *Stephen Wolfram Writings*. <https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/>
- Whitney Museum of American Art. *Harold Cohen: AARON* (2024年2月3日〜5月19日). <https://whitney.org/exhibitions/harold-cohen-aaron>
- John Cage Trust. *Music of Changes* (1951). <https://www.data-johncage.org/pp/John-Cage-Work-Detail.cfm?work_ID=134>
- johnsmith「作ることを解体する。再構築する。」講演、makers Unlearn 2026「AIと社会Ⅱ」、2026年11月28日（節4の下敷き。言い回しは使っていない）
- International Energy Agency (2025). *Energy and AI*. <https://www.iea.org/reports/energy-and-ai>
- Hui, Y. (2016). *The Question Concerning Technology in China: An Essay in Cosmotechnics*. Urbanomic. <https://www.urbanomic.com/book/question-concerning-technology-china/>（邦訳：ユク・ホイ『中国における技術への問い──宇宙技芸試論』伊勢康平訳、ゲンロン、2022）
- Hui, Y. (2020). For a Planetary Thinking. *e-flux journal*, 114. <https://www.e-flux.com/journal/114/366703/for-a-planetary-thinking>

- Simon, H. A. (1969). *The Sciences of the Artificial*. MIT Press.（第7回）
- Boden, M. A. (1998). Creativity and artificial intelligence. *Artificial Intelligence*, 103(1–2), 347–356. <https://doi.org/10.1016/S0004-3702(98)00055-1>
- Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the Dangers of Stochastic Parrots: Can Language Models Be Too Big? *Proceedings of FAccT '21*, 610–623. <https://doi.org/10.1145/3442188.3445922>
- Hui, Y. (2023). ChatGPT, or the Eschatology of Machines. *e-flux journal*, 137. <https://www.e-flux.com/journal/137/544816/chatgpt-or-the-eschatology-of-machines>

---

!!! note "このレジュメの制作について"
    調べもの、出典の確認、下書き、日本語の校正にAI（Claude、Gemini、Codex）を使いました。AIの調べもので、講演のまとめに書かれていた作品名や論文の著者名・年に誤りが見つかったので、作品の公式ページと論文に当たって直しました。どの流れで話し、どの事例を選ぶかは浅野が決めています。
