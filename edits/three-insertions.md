# 官網三篇文章：插入段落（可直接貼進 WordPress「程式碼編輯器」）

貼法：文章編輯頁右上「⋮」→「程式碼編輯器」，找到「插入位置」那句，把下面的 HTML 貼在指定位置，再切回「視覺編輯器」確認。

---

## 1. 皮蛇是什麼？ （文章 ID 1304）
https://fmsischun.com/shingles-herpes-zoster/

**插入位置**：「長在臉上、眼睛附近，為什麼特別危險？」整個區塊的最後，
也就是「所以疹子長在額頭、眼睛周圍或鼻尖，或出現視力模糊、眼睛紅痛，請當天就醫。」那一段**之後**、`</section>` 之前。

```html
<!-- wp:paragraph -->
<p>皮蛇長在耳朵附近，同樣不能拖。耳鼻喉頭頸外科專科醫師張益豪（沐橙診所院長、白袍人生學院創辦人）在〈<a href="https://drhao33.com/articles/ear-shingles-ramsay-hunt-facial-palsy-hearing-loss/" target="_blank" rel="noopener">耳朵長水泡、耳朵痛，臉開始歪？耳帶狀疱疹</a>〉裡，整理了三個警訊：</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>一邊耳朵劇痛</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>耳殼或耳道長水泡</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>同一側的臉抬不起眉毛，或眼睛閉不緊</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>只要出現其中一個，當天就要就醫。這種皮蛇會影響聽力和平衡，所以水泡好了以後，也要再回耳鼻喉科做聽力檢查。</p>
<!-- /wp:paragraph -->
```

---

## 2. 爸媽最近吃少、變瘦 （文章 ID 1296）
https://fmsischun.com/elderly-poor-appetite-weight-loss/

**插入位置**：「在家可以先觀察哪些事？」清單裡，「**牙口和吞嚥**」那一條之後、「**排便和腸胃**」那一條之前，
新增一個清單項目（在視覺編輯器裡：點到「牙口和吞嚥」那行結尾，按 Enter，貼上內容）。

```html
<li><strong>嗅覺和口乾</strong>：聞不到味道、嘴巴太乾，也會讓長輩越吃越少。耳鼻喉頭頸外科專科醫師張益豪（沐橙診所院長、白袍人生學院創辦人）和吳映澄營養師合寫了〈<a href="https://drhao33.com/articles/elderly-eating-less-smell-chew-swallow/" target="_blank" rel="noopener">長輩吃得越來越少，不一定是老了胃口差</a>〉，把一口飯要過的關卡分成聞、嚼、嚥三道：聞不到，容易不自覺多加鹽和糖；嘴巴乾會同時拖累咀嚼和吞嚥，常見原因之一是正在吃的藥。醫師也提醒，先不要急著把菜都煮軟煮爛，文章後半還有營養師示範三餐怎麼調整。</li>
```

---

## 3. 血壓、膽固醇正常了，可以自己停藥嗎？ （文章 ID 865）
https://fmsischun.com/stop-blood-pressure-cholesterol-medication/

**插入位置**：「為什麼高血壓、高血脂最容易讓人自行停藥？」區塊的最後，
也就是「這也是為什麼：**身體沒有不舒服，不等於慢性病不存在。**」那一段**之後**、`</section>` 之前。

```html
<!-- wp:paragraph -->
<p>現在又多了一個原因：有人去問 AI，得到一句「可以慢慢停」。耳鼻喉頭頸外科專科醫師張益豪（沐橙診所院長、白袍人生學院創辦人）在〈<a href="https://drhao33.com/articles/ai-medication-stop-advice/" target="_blank" rel="noopener">AI 叫我減藥、停藥，可以照做嗎？</a>〉裡提醒，AI 可以幫你整理問題、看懂醫囑，但不能替你決定減藥或停藥。如果 AI 的回答出現下面三種話，就先停下來：</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>「你可以自己慢慢停」</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>「不用告訴醫師」</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>「這是正常反應，不用就醫」</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>這時候，請把你想停藥的理由和 AI 的回答一起帶去，問開藥的醫師。</p>
<!-- /wp:paragraph -->
```
