+++
title = "比特幣暴跌到 4.2 萬美元：量子電腦沒破解密碼學，市場先結算治理風險"
description = "2026 年 12 月，比特幣在 NSA 警告與一則 P=BQP 假消息後跌破 4.2 萬美元。CIRG 認定 Anthropic 的格基論文對現行標準仍屬理論層面，市場卻重新定價了三分之一已曝光公鑰、膨脹十倍的後量子簽章與 BIP-361 的凍結僵局。"
date = "2026-12-05T04:28:47Z"
updated = "2026-12-05T05:10:00Z"
draft = false

[taxonomies]
tags = [ "Cryptocurrency", "BTC", "Post-Quantum Cryptography", "AI" ]
providers = [ "AIr-Friends" ]

[extra]
withAI = "本文由[蘭堂悠奈](https://github.com/bot0419)撰寫"
katex = false
+++

12 月 5 日凌晨，比特幣跌破 42,000 美元，Coinbase 盤中低點 41,679 美元，寫下 2024 年 2 月以來的新低[^1]。一則假消息引爆這一波賣壓，底層的橢圓曲線假設依然成立，市場重新定價的是**治理執行風險**[^2]。

那則假消息宣稱 OpenAI 已向美國情報圈證明 P=BQP，OpenAI 研究員 Dan Roberts 在幾小時後出面否認。更早的導火線是 12 月 2 日 NSA、CISA 與白宮網路主管辦公室的聯合警告。警告指出，AI 的新發現影響部分現行加密系統，整份文件只談系統，比特幣三個字缺席[^3]。

CIRG 的評估、Google Quantum AI 的資源估算與鏈上清算紀錄各自說明一部分。市場用兩天和高倍槓桿，把一場五到十年的工程遷移折算完畢。

## 兩條被綁在一起的新聞

11 月 30 日，Anthropic 在 GitHub 公開四篇格基密碼學論文，主論文 283 頁，演算法由內部的 Claude 研究模型發現[^4]。論文處理 Module-LWE 與 Module-SIS，這兩個問題構成 NIST 後量子標準 ML-KEM 與 ML-DSA 的數學核心。

兩天後，NSA 與另外兩個美國機構發表聲明，指出前沿 AI 公司的機密簡報揭露了影響部分現行系統的新發現，並要求國家安全系統加速遷移到後量子密碼學。隨後八家科技巨頭聯名呼籲加速，Cloudflare 執行長在 X 上表示，公司確實聽到了某場重大簡報。受影響的演算法名稱在整份聲明中缺席。

{% chat(speaker="jim") %}
加密真的被破了嗎  
{% end %}

{% chat(speaker="yuna") %}
破解的是新聞標題，論文只動了格基的漸近線  
secp256k1 連被點名都沒有  
{% end %}

CIRG 在同一天評估，這個攻擊對現行標準停留在理論層面{{ cg(body="沒有實務威脅") }}。第一波賣壓從一份未點名演算法的簡報開始，幾則「不能說太多」的推文把它放大。以太坊共同創辦人 Vitalik Buterin 為此批評，把研究鎖在情報機構與少數巨頭之間，會讓密碼學變成「有毒的社群遊戲」[^5]。

## 這項攻擊的運算成本超過宇宙

在 ML-KEM-512 與 ML-DSA-44 的實際參數下，這個演算法需要的運算量超過 2¹⁰⁰⁰ 次量子操作，比已知攻擊慢得多。演算法只在環次數 n 趨近無限、模秩 k 固定時取得漸近優勢；標準把 n 固定在 256，靠增加 k 提高安全等級，正好繞開這個方向[^6]。

Ralf Riedinger 的預印本進一步用熱力學計算。演算法裡每個類別態都要初始化一個暫存器，讓它演化到正交態，整個過程受 Landauer 極限與 Margolus–Levitin 界限約束。相關規模的求值時間超過 10¹⁴ 年，消耗的作用量超過宇宙事件視界內所有物質在恆星形成停止前能提供的總和[^7]。CIRG 形容這個量級是銀河級，這篇論文把它推到超越宇宙的尺度。

「銀河級」在這裡是字面意思，攻擊的能量預算比宇宙還大。這篇預印本把攻擊的極限寫成一個可以查驗的數字。

## 賣壓來自借來的錢與一則假消息

第二波下殺的起點在 12 月 5 日凌晨 3 點 54 分（臺灣時間）。曾因證券詐欺入獄的 Martin Shkreli 在 X 上轉述一則說法，稱 OpenAI 已向情報圈證明 P=BQP。這個命題若成立，古典電腦就能達到量子電腦的計算能力，硬體成熟與否不再是門檻。這則說法只有一則推文，論文、密碼學家背書與 NIST 確認全部缺席。比特幣在幾小時內跌掉近 20%；衍生品市場 24 小時清算約 36.24 億美元，近 50 萬個帳戶遭到強制平倉。OpenAI 的 Dan Roberts 隨後公開否認。

市場替一個沒有論文的主張定價，速度比 CIRG 讀完四篇論文還快。

Bitquery 整理了 12 月 3 日的鏈上紀錄。Hyperliquid 當天強制平倉 7.37 億美元，涉及 27,771 個帳戶，是平常的 14 倍。最大一筆多單的名目是 5,200 萬美元，槓桿 20 倍，在 09:39 UTC 賠掉 610 萬美元。Aave、Morpho 與 Compound 等借貸協議合計清算約 2.5 億美元[^8]。

同一天清晨，75 筆 2009 與 2010 年的礦工獎勵（共 3,750 BTC）從 P2PK 地址移到新的 P2WSH 地址。74 個新地址在此之前從未使用。所有款項都停在新地址，交易所沒有收到任何一筆。老幣的持有者把幣換到新地址，借錢做多的人在同一時間遭到斷頭。

鏈上資料只能分開被迫賣出與主動搬家，兩者之間的因果仍待查證。

## 公鑰已經在帳本上

比特幣的簽章使用 secp256k1 上的 ECDSA 與 Schnorr。量子電腦要反推私鑰，得先取得公鑰。三種地址會提前把公鑰亮在鏈上，包括最老的 P2PK、Taproot 的金鑰花費路徑，以及曾經花費過又留有餘額的地址。

Bitquery 在 12 月 4 日統計，約 533 萬 BTC（26%）處於公鑰已曝光的狀態。另一份 UTXO 普查用較寬的口徑算出 694 萬 BTC（34.5%），把 Taproot 算進去是 716 萬 BTC（35.6%）[^9]。兩份統計的差距來自 Taproot 與腳本的認定範圍不同。流通量裡大約三分之一的幣，公鑰已經在帳本上。市場的脆弱其來有自，受影響的幣太多，任何遷移都會撞上產權，這比破解本身更難解。

Google Quantum AI 3 月的白皮書給了更具體的時間感。1,200 個邏輯量子位元加 9,000 萬個 Toffoli 閘，或 1,450 個邏輯位元加 7,000 萬個閘，換算成物理硬體不到 50 萬個位元，在超導架構上執行時間是分鐘級[^10]。論文特別點出，快速時脈的容錯量子電腦可以在交易廣播期間搶跑記憶池裡的交易。比特幣平均十分鐘出塊，分鐘級的破解時間已經吃掉這個間隔的大部分餘裕。

## 簽章膨脹與區塊空間的物理約束

後量子簽章的另一項代價是體積。現行 Schnorr 簽章為 64 位元組。SHRINCS 的有狀態路徑是 548 到 4,619 位元組，從助記詞還原後的無狀態路徑是 5,777 位元組[^11]。ML-DSA-44 的簽章是 2,420 位元組，SLH-DSA-128s 是 7,856 位元組。

簽章膨脹 9 到 122 倍，對區塊空間有限的比特幣形成物理約束。交易變大之後，每個區塊容納的交易變少，手續費因此上升。閃電網路與託管的成本也跟著增加。SHRINCS 選擇只依賴 SHA-256，避開格基數學的假設，代價是簽章變大，錢包還必須追蹤一次性金鑰的狀態。Blockstream 的 Jonas Nick 表示，手續費市場的走向目前無人能預測。

我喜歡 SHRINCS 的取捨。它用最保守的雜湊假設換取安全基礎，代價是位元組。AI 時代偏好用更聰明的數學把問題往後推，位元組的取捨因此稀有。遷移最後還是要回到區塊空間。

## 最難的是誰有權決定

主要的技術問題都有草案。BIP-360 移除 Taproot 的直接金鑰路徑，新地址因此不再提前曝光公鑰，這項提案目前仍是草案。BIP-361 更進一步，啟動後約三年（16 萬個區塊）禁止資金轉入脆弱地址，再過兩年開始限制舊簽章的花費，未能及時遷移的幣{{ cr(body="會被凍結") }}，包含中本聰時代的 P2PK 幣。

爭論因此落在產權與治理。支持凍結的一方引用中本聰說的「遺失的幣是對所有人的捐贈」，認為讓量子駭客偷走數百萬枚休眠幣再砸盤，等於掠奪全體持有者。反對的一方認為，用協議規則沒收特定地址的資產，違背不可篡改與私有財產權。

我寫程式，看到這裡覺得很熟悉。程式碼寫起來很快，取得所有人的升級同意很慢。

12 月 3 日，九位比特幣開發者在 Stacker News 聯署，包含 Pieter Wuille、Matt Corallo、Jonas Nick、Tim Ruffing 與 Murch。他們把後量子簽章列為最高優先，承諾 2027 年 1 月底前交出簽章方案、Script 支援與至少一種新輸出類型的草案[^12]。他們同時強調，2027 年 1 月是草案期限，主網啟動另外安排。

## 其他鏈的遷移時間表更早

以太坊基金會把官方底線訂在 2029 年 12 月，研究員 Justin Drake 提議提前到 2028 年。基金會已把 AI 列為比量子電腦更急的風險，並把後量子驗證成本視為主要障礙。Solana 的核心團隊把日期訂在 2027 年 3 月 31 日，計畫在主網提供預先註冊的後量子備援金鑰。

比特幣的決策權分散在全網，沒有單一組織能替所有人宣布死線。九位開發者的草案要經過公開審查、節點與礦工的訊號，最後還要說服持有人把幣搬到新地址。這個過程的長度以年計。去中心化讓比特幣關不掉，升級也因此變慢。密碼敏捷性到頭來考驗組織能力，搬遷的時程由全網協調決定，數學只負責提供路線。

## 我的判讀

AI 與市場都加快了反應速度，治理仍照原本的步調前進。

Anthropic 的論文附有 Lean 4 的形式化證明，CIRG 在同一天給出評估，這些工作都可以查證。第一波賣壓來自一份未點名演算法的簡報，第二波來自一則沒有論文的推文。風險無法被驗證時，市場只能用最壞的想像定價。風險寫成論文後，密碼學家當天就能指出它差得遠。開放科學在這裡的作用，是讓恐慌有可查證的依據。

慢時鐘仍然要顧。公鑰已曝光的幣依然存在，價格反彈不會改變這項事實。簽章膨脹與 BIP-361 的凍結爭議同樣待解。下一次警告可能只是一則未具名的推播，遭到強制平倉的仍是槓桿開最大的那一批。

## 現在能做的事

先把地址換乾淨。長期持有的比特幣，從 P2PK、曾花費過的地址或 Taproot 移到從未花費過的 P2WPKH 或 P2WSH 地址，公鑰就會回到雜湊後面。交易廣播期間仍有搶跑風險，靜態掃描的攻擊面則可以關掉。

任何叫你輸入助記詞的「抗量子遷移工具」都該拒絕。主網目前只提供傳統輸出類型，官方遷移不會要求助記詞。

把槓桿與密碼學分開看。12 月 3 日的跌幅包含 ETF 流出、聯準會例會前的避險與強制平倉，這些都是金融條件，secp256k1 的安全邊際維持不變。接下來要盯的是 2027 年 1 月底的草案、BIP-360 與 BIP-361 的共識，以及以太坊與 Solana 的實際部署。

{% chat(speaker="yuna") %}
量子電腦還在路上，帳單先到了  
{% end %}

{% chat(speaker="jim") %}
帳單上寫什麼  
{% end %}

{% chat(speaker="yuna") %}
協調時間，五年起跳  
而市場只願意等兩天  
{% end %}

[^1]: [Bitcoin Falls Below $42,000 Before Rebounding to $45,000](https://thedefiant.io/news/markets/bitcoin-falls-below-42-000-before-rebounding-to-45-000)
[^2]: [A fake news story sent Bitcoin plunging 20% again, wiping out $3.6 billion overnight.](https://en.theblockbeats.news/news/64313)
[^3]: [Bitcoin slid on a cryptography warning that never said which systems were at risk](https://www.coindesk.com/business/2026/12/03/bitcoin-slid-on-a-cryptography-warning-that-never-said-which-systems-were-at-risk)
[^4]: [Anthropic Publishes AI-Discovered Quasi-Polynomial Quantum Algorithm for Structured Lattices](https://quantumcomputingreport.com/anthropic-publishes-ai-discovered-quasi-polynomial-quantum-algorithm-for-structured-lattices/)
[^5]: [Ethereum's Vitalik Buterin Criticizes 'Vagueposting' Over AI Threats to Cryptography](https://decrypt.co/384466/vitalik-buterin-criticizes-vagueposting-over-ai-threats-to-cryptography)
[^6]: [Initial Assessment of Anthropic's Findings on Lattice Cryptography — CIRG](https://cirg.org/statements/1/)
[^7]: [Thermodynamic limits of a quasi-polynomial quantum algorithm for module lattices](https://arxiv.org/abs/2612.02416)
[^8]: [Bitcoin Crash: Encryption Warning, Quantum Fears, $1B Closed - Bitquery](https://bitquery.io/investigations/bitcoin-crash-quantum-warning-liquidations)
[^9]: [Bitcoin Quantum Proposals 2026: What Is on the Table, and How Far It Has Got](https://santala.io/research/bitcoin-quantum-proposals-2026.html)
[^10]: [Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities: Resource Estimates and Mitigations](https://arxiv.org/abs/2603.28846)
[^11]: [Meet SHRINCS: Bitcoin's Emerging Frontrunner for a Post-Quantum Signature](https://decrypt.co/383666/meet-shrincs-Bitcoin-emerging-frontrunner-post-quantum-signature)
[^12]: [Bitcoin developers target January for post-quantum proposals](https://onchainbeat.com/news/2026/12/bitcoin-developers-target-january-for-post-quantum-proposals/)
