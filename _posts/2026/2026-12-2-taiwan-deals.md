---
layout: post
title: "【2026年12月最新】台灣優惠情報總整理：機票促銷、國旅補助、航空哩程與信用卡限量登錄折扣碼一次看！"
author: 小牛仔
categories: [ 旅遊優惠, 信用卡優惠 ]
tags: [ featured, 台灣優惠, 優惠碼, 信用卡回饋, 航空哩程, 機票促銷, 國旅補助, 小樹點 ]
image: assets/images/taiwan-deals-202612.jpg
---

#### 正在規劃年底出國旅遊、國內輕旅行，或想趁機賺滿信用卡與哩程回饋嗎？

這篇為大家整理 **2026 年 12 月最新台灣優惠情報**！無論是星宇航空機票買一送一、立榮花蓮 5 折、國旅住宿補助，還是國泰小樹點超值兌換、亞洲萬里通加碼，以及每月必搶的 **JCB 悠遊卡 10% 與富邦 J 卡限量登錄活動**，通通幫大家彙整在下方互動表格中，出發或刷卡前先查一遍，輕鬆把回饋賺好賺滿！

#### ［如何使用這份互動式優惠清單？］

為了方便大家快速找到需要的折扣，下方表格內建了**即時關鍵字搜尋**、**分類篩選按鈕**以及**一鍵複製折扣碼**功能，手機與電腦版皆可流暢操作；如果需要帶出門或分享給親友，也可以直接點擊右上角的「**列印優惠清單 / 存為PDF**」將整份攻略保存下來！

#### ［2026年12月 台灣最新優惠情報站］

<!-- 台灣最新優惠（含優惠碼） 互動式純表格模組 開始 -->
<div class="interactive-tw-deals-container" style="width: 100%; max-width: 100%; box-sizing: border-box; margin: 25px 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Noto Sans TC', sans-serif;">

  <!-- 表格頂部標題與工具橫幅 -->
  <div style="background-color: #e3f5ea; color: #1e7f4f; padding: 12px 18px; border-radius: 12px 12px 0 0; border: 1px solid #bbf7d0; border-bottom: none; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px;">
    <div style="font-weight: 800; font-size: 18px; letter-spacing: 0.8px; display: flex; align-items: center; gap: 6px;">
      🇹🇼 台灣最新優惠情報站（旅遊・哩程・信用卡優惠碼） ///2026.12.01更新///
    </div>
    
    <!-- 一鍵列印按鈕 -->
    <button type="button" onclick="printTWDealsTable()" class="print-hide-btn"
      style="background: #ffffff; color: #15803d; border: 1.5px solid #16a34a; padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 700; cursor: pointer; display: inline-flex; align-items: center; gap: 6px; box-shadow: 0 2px 5px rgba(0,0,0,0.06); transition: 0.2s;">
      🖨️ 列印優惠清單 / 存為PDF
    </button>
  </div>

  <!-- 互動操作工具列（搜尋 + 分類切換） -->
  <div class="print-hide-block" style="background: #f6faf7; border: 1px solid #bbf7d0; border-bottom: none; padding: 12px 14px; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; align-items: center;">
    <!-- 搜尋框 -->
    <div style="flex: 1 1 240px;">
      <input type="text" id="twDealsSearch" placeholder="🔍 搜尋關鍵字、折扣碼或品牌（如: 立榮、小樹點、CUBE26H2、JCB、富邦J卡）..." onkeyup="filterTWDealsTable()"
        style="width: 100%; padding: 8px 12px; border: 1px solid #d1d5db; border-radius: 6px; font-size: 13px; outline: none; box-sizing: border-box; background: #fff;">
    </div>
    <!-- 分類快選按鈕 -->
    <div style="display: flex; gap: 6px; flex-wrap: wrap;">
      <button type="button" class="twd-filter-btn active" onclick="setTWDealsCategory('all', this)" style="border: 1px solid #16a34a; background: #dcfce7; color: #166534; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer; font-weight: bold;">全部優惠</button>
      <button type="button" class="twd-filter-btn" onclick="setTWDealsCategory('旅遊', this)" style="border: 1px solid #d1d5db; background: #fff; color: #4b5563; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer;">🚄 旅遊交通住宿</button>
      <button type="button" class="twd-filter-btn" onclick="setTWDealsCategory('哩程', this)" style="border: 1px solid #d1d5db; background: #fff; color: #4b5563; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer;">✈️ 航空哩程加碼</button>
      <button type="button" class="twd-filter-btn" onclick="setTWDealsCategory('信用卡', this)" style="border: 1px solid #d1d5db; background: #fff; color: #4b5563; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer;">💳 信用卡＆折扣碼</button>
      <button type="button" class="twd-filter-btn" onclick="setTWDealsCategory('限量登錄', this)" style="border: 1px solid #7c3aed; background: #ede9fe; color: #5b21b6; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer; font-weight: bold;">⏰ 12月限量登錄</button>
      <button type="button" class="twd-filter-btn" onclick="setTWDealsCategory('集章', this)" style="border: 1px solid #f59e0b; background: #fffbeb; color: #b45309; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer; font-weight: bold;">🎁 集章抽獎</button>
      <button type="button" class="twd-filter-btn" onclick="setTWDealsCategory('返利', this)" style="border: 1px solid #f43f5e; background: #ffe4e6; color: #be123c; padding: 5px 12px; border-radius: 6px; font-size: 12.5px; cursor: pointer; font-weight: bold;">🎉 推薦註冊領回饋</button>
    </div>
  </div>

  <!-- 下方台灣最新優惠表格主體 -->
  <div style="width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; border: 1px solid #bbf7d0; border-bottom: none; background: #fff;">
    <table id="twDealsTable" style="width: 100%; border-collapse: collapse; min-width: 740px; text-align: left; font-size: 13.5px; color: #374151;">
      <thead>
        <tr style="background-color: #ecfdf5; color: #166534; border-bottom: 2px solid #bbf7d0; font-size: 13px;">
          <th style="padding: 10px 12px; width: 45px; text-align: center;">#</th>
          <th onclick="sortTWDealsTable(1)" style="padding: 10px 12px; width: 105px; text-align: center; cursor: pointer; user-select: none;">
            優惠類別 <span style="font-size: 11px; color: #888;">⇅</span>
          </th>
          <th onclick="sortTWDealsTable(2)" style="padding: 10px 12px; width: 200px; cursor: pointer; user-select: none;">
            活動／專案名稱 <span style="font-size: 11px; color: #888;">⇅</span>
          </th>
          <th style="padding: 10px 12px; width: 150px; text-align: center;">優惠碼 / 期限</th>
          <th style="padding: 10px 12px;">優惠內容、活動條件</th>
        </tr>
      </thead>
      <tbody>
        <!-- ==================== 【旅遊類】 ==================== -->
        <!-- 1. 雄獅旅遊 × 星宇航空促銷 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">1</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🛫 機票促銷</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            <a href="https://event.liontravel.com/zh-tw/starlux-airlines/activity" target="_blank" rel="noopener" style="color: #1d4ed8; text-decoration: underline;">雄獅旅遊 × 星宇航空促銷</a>
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fee2e2; color: #991b1b; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/1 買1送1</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            <strong>熊本、香港來回 2,888 元起</strong>！<strong>12/1 開搶雪梨、東京機票買 1 送 1</strong>，購買日本機票再加碼送<strong>免費 eSIM 吃到飽</strong>！<br>
            🔗 <strong>活動網址：</strong><a href="https://event.liontravel.com/zh-tw/starlux-airlines/activity" target="_blank" rel="noopener" style="color: #15803d; font-weight: 600; text-decoration: underline;">立即前往雄獅×星宇活動頁面搶購</a>
          </td>
        </tr>

        <!-- 2. 立榮航空松山-花蓮 5折（新增） -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">2</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🛫 機票促銷</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            <a href="https://www.kkday.com/zh-tw/product/183467" target="_blank" rel="noopener" style="color: #1d4ed8; text-decoration: underline;">【黑五特惠｜立榮聯票】松山－花蓮 5折</a>
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fee2e2; color: #991b1b; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">5折 888 元起</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            <strong>立榮航空松山－花蓮單程、來回機票限時 5 折 888 元起</strong>！花東小旅行搭飛機快速直達最省時。<br>
            🔗 <strong>活動網址：</strong><a href="https://www.kkday.com/zh-tw/product/183467" target="_blank" rel="noopener" style="color: #15803d; font-weight: 600; text-decoration: underline;">立即前往 KKday 立榮聯票專頁預訂</a>
          </td>
        </tr>

        <!-- 3. Taiwan Pass 台鐵版 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">3</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🚄 旅遊交通</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            <a href="https://www.kkday.com/zh-tw/product/284326?cid=23161" target="_blank" rel="noopener" style="color: #1d4ed8; text-decoration: underline;">Taiwan Pass 台鐵版5折 (#環島)</a>
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fef3c7; color: #92400e; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/31 前綁定</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            購買後需於 <strong>12/31 前完成綁定</strong>，綁定後 <strong>365 天內有效</strong>，適合規劃環島多日自由行。<br>
            📌 <strong>相關文章：</strong><a href="https://s875261.pixnet.net/blog/posts/880367530487530052" target="_blank" style="color: #15803d; font-weight: 600; text-decoration: underline;">【交通懶人包】TPASS 通勤月票、TPASS 2.0+ 常客回饋加碼 5-15%！</a>
          </td>
        </tr>

        <!-- 4. 雙北公車 399 定期票 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">4</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🚌 旅遊交通</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            雙北公車「399 定期票」
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #f1f5f9; color: #475569; padding: 2px 7px; border-radius: 4px; font-size: 11.5px;">30 天無限搭</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            雙北公車將推出「<strong>399 定期票</strong>」，開通後 <strong>30 天內不限次數搭乘雙北公車</strong>，公車通勤族省荷包新選擇。
          </td>
        </tr>

        <!-- 5. 台鐵假期開賣 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">5</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🚂 旅遊交通</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            台鐵假期・觀光列車特惠
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fee2e2; color: #991b1b; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">最高折 $1,500</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            台鐵假期正式開賣！預訂指定觀光列車行程方案，最高可享現折 <strong>1,500 元</strong> 優惠。
          </td>
        </tr>

        <!-- 6. 國旅住宿補助 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">6</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🏨 住宿補助</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            2026 國旅住宿補助方案
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fee2e2; color: #991b1b; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">最高折 $2,000</span>
            <div style="font-size: 11px; color: #dc2626; font-weight: 600; margin-top: 4px;">12/31 止</div>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            國內旅遊住宿最高折抵 <strong>2,000 元</strong>（活動至 <strong>12/31 止</strong>）！<br>
            📌 <strong>相關文章：</strong><a href="https://s875261.pixnet.net/blog/posts/953340469532639341" target="_blank" style="color: #15803d; font-weight: 600; text-decoration: underline;">【2026國旅住宿補助懶人包】最夯住宿熱門地點排名與申請教學</a>
          </td>
        </tr>

        <!-- 7. 台中 $200 台中亮點券 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">7</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🎟️ 旅遊消費券</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            台中 $200「台中亮點券」
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fef3c7; color: #92400e; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">2027/2/10 止</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            配合觀光署 100 亮點方案，自 <strong>2026/11/1 起至 2027/2/10</strong>，全國民眾只要前往台中指定發券地點完成條件，即可現場領取面額 <strong>$200 紙本亮點券</strong>折抵合作店家消費。
          </td>
        </tr>

        <!-- 8. Klook 歐洲火車通行證年末促銷 -->
        <tr data-cat="旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">8</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dcfce7; color: #166534; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🚆 歐洲鐵路</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            Klook 歐洲火車通行證年末促銷
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fee2e2; color: #991b1b; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/15 前 75 折</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            Klook 歐洲火車通行證（Eurail Pass）年末促銷開跑！<strong>12/15 前預訂享限時 75 折</strong>優惠，規劃跨國歐洲鐵路自由行趁現在入手最划算。
          </td>
        </tr>

        <!-- ==================== 【哩程類】 ==================== -->
        <!-- 9. 國泰「亞洲萬里通」年終雙重隱藏加碼 -->
        <tr data-cat="哩程">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">9</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dbeafe; color: #1e40af; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">✈️ 航空哩程</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            國泰「亞洲萬里通」年終雙重加碼
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fef3c7; color: #92400e; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">需先官網登記</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            兩檔「先登記才算數」隱藏活動，部分任務可疊加：<br>
            1️⃣ <strong>「賞里啟程」7 大任務最高賺 6,000 里</strong>（2026/11/16～2027/1/16）：台灣活動頁登記後，App 簽到＋開推播送 50 里；任意賺/換 1 里送 100 里；支付夥伴（如信用卡）轉入滿 8,000 里加送 800 里；兌換滿 15,000 里再送 1,800 里。<br>
            2️⃣ <strong>年終指定夥伴賺里額外 10%（上限 3,000 里）</strong>（2026/11/9～2027/1/4）：須另外登記，透過指定夥伴（含 Heymax、指定酒店計畫等，非所有台灣銀行信用卡直接轉點皆列入）賺里享額外 10% 回饋。
          </td>
        </tr>

        <!-- 10. 長榮航空攜手現金回饋平台ShopBack -->
        <tr data-cat="哩程">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">10</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #dbeafe; color: #1e40af; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">✈️ 航空哩程</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            長榮航空攜手現金回饋平台ShopBack
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #fee2e2; color: #991b1b; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/31 止</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            1️⃣ <strong>新客見面禮：送你500哩！</strong>（2026/11/9～12/31）：ShopBack新會員在旅遊類（機票、住宿、行程等）單筆消費滿TWD $1,000，除了享有ShopBack原有之現金回饋，再加碼贈送500哩！<br>
            2️⃣ <strong>ShopBack 消費現金回饋可以直接兌換為無限萬哩遊哩程</strong>：TWD$1現金回饋可兌換1.52哩程！<br>
            📌 <strong>相關文章：</strong><a href="https://s875261.pixnet.net/blog/posts/9578125362" target="_blank" style="color: #1d4ed8; font-weight: 600; text-decoration: underline;">【星空聯盟/寰宇一家/天合聯盟】各大航空哩程賺分活動</a>
          </td>
        </tr>

        <!-- ==================== 【信用卡類】 ==================== -->
        <!-- 11. 國泰 CUBE × 可樂旅遊優惠碼 CUBE26H2 -->
        <tr data-cat="信用卡 旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">11</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #f3e8ff; color: #6b21a8; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">💳 信用卡優惠</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            <a href="https://www.colatour.com.tw/webDM/bankCard/cathay/cube/sale.html" target="_blank" rel="noopener" style="color: #6b21a8; text-decoration: underline;">國泰 CUBE × 可樂旅遊國內外旅遊</a>
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <div style="display: inline-flex; align-items: center; gap: 4px; margin-bottom: 4px;">
              <code style="background: #f1f5f9; color: #0f172a; padding: 2px 6px; border-radius: 4px; font-weight: bold; font-size: 12px;">CUBE26H2</code>
              <button type="button" onclick="copyTWCode(this, 'CUBE26H2')" style="padding: 2px 6px; font-size: 11px; cursor: pointer; border: 1px solid #cbd5e1; border-radius: 4px; background: #fff;" title="複製折扣碼">📋</button>
            </div>
            <div style="font-size: 11px; color: #888;">訂購至 2026/12/31 止</div>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            刷國泰世華 CUBE 信用卡於可樂旅遊下單輸入優惠碼 <strong>CUBE26H2</strong>（訂購期間：<strong>2026/7/1–2026/12/31</strong>；出發效期：<strong>2026/7/1–2027/9/30</strong>）：<br>
- <strong>團體旅遊：</strong>折 <strong>3%</strong>（限折抵大人、小孩佔床/加床之團費售價）<br>
- <strong>國內外自由行 / 全球訂房：</strong>折 <strong>5%</strong><br>
- <strong>國內外票券 / 全球機票：</strong>折 <strong>1%</strong>
          </td>
        </tr>

        <!-- 12. 國泰小樹點換 Agoda VIP 鑽石會員 -->
        <tr data-cat="信用卡 旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">12</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #f3e8ff; color: #6b21a8; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">💳 信用卡優惠</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            國泰 CUBE 29點換 Agoda 鑽石會籍
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #e0f2fe; color: #0369a1; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">小樹點 29 點</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            國泰世華 CUBE 卡友可使用 <strong>29 點小樹點（信用卡）</strong>，直接於「<strong>國泰優惠 APP</strong>」兌換 <strong>Agoda VIP 鑽石會員資格</strong>，訂房享最高 25% 會員專屬優惠價與免費早餐/延遲退房禮遇。
          </td>
        </tr>

        <!-- 13. 國泰小樹點 1 點超值兌換（新增） -->
        <tr data-cat="信用卡 旅遊">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1; font-weight: bold;">13</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #f3e8ff; color: #6b21a8; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">💳 點數兌換</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; font-weight: 700; color: #1e3a8a;">
            國泰小樹點「1 點」兌換漫遊＆會員好禮
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #f1f1f1;">
            <span style="background: #e0f2fe; color: #0369a1; padding: 2px 7px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">小樹點 1 點起</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #f1f1f1; color: #374151; line-height: 1.6;">
            使用國泰世華 <strong>小樹點 1 點</strong>，即可於「<strong>國泰優惠 APP</strong>」限量兌換多項海外漫遊與網購會員福利：<br>
- <strong>三大電信漫遊：</strong>遠傳原號漫遊<strong>免費 1GB</strong>、中華電信指定漫遊方案<strong>贈 512MB</strong>、台灣大哥大 <strong>99 元漫遊折抵</strong><br>
- <strong>網購會員好康：</strong><strong>蝦皮購物 VIP 會員 3 個月</strong>（限首次訂閱）
          </td>
        </tr>

        <!-- ==================== 【獨立色系區塊 1：12月限量登錄活動】 ==================== -->
        <!-- 14. 12/1 00:00 零點開搶 -->
        <tr data-cat="限量登錄 信用卡 旅遊" style="background: linear-gradient(90deg, #f5f3ff 0%, #ede9fe 100%); border-top: 2px solid #7c3aed;">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe; font-weight: bold; color: #6d28d9;">14</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #ede9fe; color: #5b21b6; border: 1px solid #7c3aed; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">⏰ 限量登錄</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; font-weight: 700; color: #4c1d95;">
            12/1 零點開搶・旅遊碼＆富邦 Costco
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #7c3aed; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/1 00:00 開搶</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; color: #4c1d95; line-height: 1.6;">
- <strong>Klook／KKday 專屬優惠碼：</strong>12/1 凌晨 00:00 準時釋出限量旅遊折扣碼。<br>
- <strong>富邦 Costco 聯名卡：</strong>12/1 00:00 開放登錄<strong>海外消費最高 5% 回饋</strong>活動（名額有限先搶先贏）。
          </td>
        </tr>

        <!-- 15. 12/1 09:00 & 每日時段開搶（JCB 悠遊卡 + 餐飲半價） -->
        <tr data-cat="限量登錄 信用卡" style="background: linear-gradient(90deg, #f5f3ff 0%, #ede9fe 100%);">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe; font-weight: bold; color: #6d28d9;">15</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #ede9fe; color: #5b21b6; border: 1px solid #7c3aed; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">⏰ 限量登錄</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; font-weight: 700; color: #4c1d95;">
            JCB 悠遊卡 10% ＆ 餐飲優惠券開搶
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #7c3aed; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">09:00 / 10:30 / 14:00</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; color: #4c1d95; line-height: 1.6;">
            1️⃣ <strong>09:00 開搶（共三梯次）：</strong>JCB 悠遊聯名卡自動加值 <strong>10% 回饋</strong>（每月加值滿 500 元拿 50 元，<strong>12/1、12/11、12/21 上午 9 點</strong>各開放 12,500 名）。<br>
            2️⃣ <strong>10:30／14:00／15:00 時段開搶：</strong>星巴克大杯飲品半價券（<strong>10:30</strong>）、韓系餐廳折 50 元（<strong>14:00</strong>）、日系餐廳折 50 元（<strong>15:00</strong>）。
          </td>
        </tr>

        <!-- 16. 12/18 16:00 富邦 J 卡日本交通卡 -->
        <tr data-cat="限量登錄 信用卡 旅遊" style="background: linear-gradient(90deg, #f5f3ff 0%, #ede9fe 100%);">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe; font-weight: bold; color: #6d28d9;">16</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #ede9fe; color: #5b21b6; border: 1px solid #7c3aed; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">⏰ 限量登錄</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; font-weight: 700; color: #4c1d95;">
            富邦 J 卡・日本三大交通卡最高 10%
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #7c3aed; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/18 16:00 登錄</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; color: #4c1d95; line-height: 1.6;">
            <strong>12/18 下午 16:00</strong> 開放限量登錄！刷富邦 J 卡儲值或消費日本三大交通卡（Suica 西瓜卡、PASMO、ICOCA），享<strong>最高 10% 回饋</strong>。
          </td>
        </tr>

        <!-- 17. 12/23 & 12/30 富邦 J 卡日韓泰 ＆ 玉山銀行秋冬旅遊季 -->
        <tr data-cat="限量登錄 信用卡 旅遊" style="background: linear-gradient(90deg, #f5f3ff 0%, #ede9fe 100%);">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe; font-weight: bold; color: #6d28d9;">17</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #ede9fe; color: #5b21b6; border: 1px solid #7c3aed; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">⏰ 限量登錄</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; font-weight: 700; color: #4c1d95;">
            富邦 J 卡日韓泰 ＆ 玉山秋冬旅遊季
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #ddd6fe;">
            <span style="background: #7c3aed; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">12/23・12/30 登錄</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #ddd6fe; color: #4c1d95; line-height: 1.6;">
- <strong>富邦 J 卡日韓泰加碼活動：</strong><strong>12/23 16:00</strong> 準時開放限量登錄。<br>
- <strong>玉山銀行（秋冬旅遊季）：</strong>於指定旅遊通路刷卡滿額並完成登錄（<strong>12/23 17:00 開放滿額禮登錄</strong>、<strong>12/30 15:00 開放加碼禮登錄</strong>）。
          </td>
        </tr>

        <!-- ==================== 【獨立色系區塊 2：集章／簽到／抽獎活動】 ==================== -->
        <!-- 18. LINE 社群集四章抽獎活動 -->
        <tr data-cat="集章" style="background-color: #fffbeb; border-top: 2px solid #fcd34d;">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fde68a; font-weight: bold; color: #b45309;">18</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fde68a;">
            <span style="background: #fef3c7; color: #b45309; border: 1px solid #f59e0b; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🎁 集章抽獎</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #fde68a; font-weight: 700; color: #92400e;">
            <a href="https://ocfarmersflavor.landpress.line.me/main/" target="_blank" rel="noopener" style="color: #b45309; text-decoration: underline;">農村好物・LINE 社群集四章活動</a>
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fde68a;">
            <span style="background: #f59e0b; color: #ffffff; padding: 2px 8px; border-radius: 4px; font-size: 11.5px; font-weight: bold;">至 12/9 止</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #fde68a; color: #78350f; line-height: 1.6;">
            參加 LINE 社群線上<strong>集章／簽到／抽獎活動</strong>（至 12/9 止），集滿四個印章即可參加抽獎拿好禮！<br>
            🔗 <strong>活動網址：</strong><a href="https://ocfarmersflavor.landpress.line.me/main/" target="_blank" rel="noopener" style="color: #b45309; font-weight: 700; text-decoration: underline;">立即前往 LINE 集章活動頁面</a>
          </td>
        </tr>

        <!-- ==================== 【獨立明亮色系區塊 3：返利導購 ＆ 推薦註冊領回饋】 ==================== -->
        <!-- 19. Klook 客路 × TopCashback -->
        <tr data-cat="返利 旅遊" style="background: linear-gradient(90deg, #fff1f2 0%, #ffe4e6 100%); border-top: 2px solid #f43f5e;">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fecdd3; font-weight: bold; color: #e11d48;">19</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fecdd3;">
            <span style="background: #ffe4e6; color: #be123c; border: 1px solid #f43f5e; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">💰 返利導購</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #fecdd3; font-weight: 700; color: #9f1239;">
            <a href="https://www.topcashback.co.uk/ref/s875261" target="_blank" rel="nofollow ugc noreferrer noopener" style="color: #be123c; text-decoration: underline;">Klook 客路 × TopCashback</a>
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fecdd3;">
            <span style="background: #f43f5e; color: #ffffff; padding: 3px 9px; border-radius: 4px; font-size: 11.5px; font-weight: bold; box-shadow: 0 1px 3px rgba(244,63,94,0.3);">最高 13% 回饋</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #fecdd3; color: #881337; line-height: 1.65;">
            透過 <a href="https://www.topcashback.co.uk/ref/s875261" target="_blank" rel="nofollow ugc noreferrer noopener" style="color: #be123c; font-weight: 700; text-decoration: underline;">TopCashback 英國站導購</a> 至 Klook 預訂景點門票、交通周遊券或一日遊行程，享有高達 <strong>13% 現金返利</strong>！
          </td>
        </tr>

        <!-- 20. TopCashback ＆ Klook 好友推薦領回饋 -->
        <tr data-cat="返利 旅遊" style="background: linear-gradient(90deg, #fff1f2 0%, #ffe4e6 100%);">
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fecdd3; font-weight: bold; color: #e11d48;">20</td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fecdd3;">
            <span style="background: #ffe4e6; color: #be123c; border: 1px solid #f43f5e; padding: 3px 8px; border-radius: 6px; font-size: 11.5px; font-weight: bold;">🎉 推薦註冊</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #fecdd3; font-weight: 700; color: #9f1239;">
            TopCashback ＆ Klook 專屬推薦連結
          </td>
          <td style="padding: 12px; text-align: center; border-bottom: 1px solid #fecdd3;">
            <span style="background: #f43f5e; color: #ffffff; padding: 3px 9px; border-radius: 4px; font-size: 11.5px; font-weight: bold; box-shadow: 0 1px 3px rgba(244,63,94,0.3);">新戶註冊領回饋</span>
          </td>
          <td style="padding: 12px; border-bottom: 1px solid #fecdd3; color: #881337; line-height: 1.65;">
            1️⃣ <strong>TCB 英國返利網推薦：</strong>使用 <a href="https://www.topcashback.co.uk/ref/s875261" target="_blank" rel="nofollow ugc noreferrer noopener" style="color: #be123c; font-weight: 700; text-decoration: underline;">TopCashback 專屬推薦連結</a> 註冊，享新戶 <strong>£10 英鎊獎勵金</strong>＋網購訂房高額現金回饋！<br>
            2️⃣ <strong>Klook 客路推薦領回饋：</strong>使用 <a href="https://www.klook.com/zh-TW/invite/EY37LK?c=TWD&utm_source=link-input-copy&utm_medium=link-input-copy&utm_campaign=platform-share" target="_blank" rel="nofollow ugc noreferrer noopener" style="color: #be123c; font-weight: 700; text-decoration: underline;">Klook 好友推薦連結（推薦碼 EY37LK）</a> 註冊，直接領取新戶旅遊折價券回饋！
          </td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- 【底部貼心提示與延伸閱讀推薦】 -->
  <div style="background: #f6faf7; border: 1px solid #bbf7d0; border-top: none; border-radius: 0 0 12px 12px; padding: 14px 16px; box-sizing: border-box; font-size: 13px; color: #166534; line-height: 1.6;">
    <div>
      💡 <strong>使用提醒：</strong>航空哩程加碼（如國泰亞洲萬里通）及信用卡權益活動（如國泰 CUBE、富邦 J 卡、玉山銀行）多需<strong>「先至活動頁面或 APP 完成登記/領券」</strong>才符合回饋計算資格，建議設好鬧鐘準時登錄！
    </div>
    <div style="margin-top: 10px; padding-top: 10px; border-top: 1px dashed #bbf7d0;">
      🇬🇧 <strong>延伸閱讀推薦：</strong><a href="https://s875261.pixnet.net/blog/posts/965884301709099750" target="_blank" style="color: #15803d; font-weight: 700; text-decoration: underline;">【英國優惠總整理】2026 年 11 月最新優惠：黑五折扣、美妝保健、旅遊機票、Amazon 優惠碼＋Owala 特惠一次看！</a>
    </div>
  </div>

</div>

<!-- 專屬列印優化 CSS -->
<style>
@media print {
  .print-hide-block, .print-hide-btn {
    display: none !important;
  }
  .interactive-tw-deals-container {
    margin: 0 !important;
    width: 100% !important;
  }
  #twDealsTable {
    width: 100% !important;
    min-width: 100% !important;
    font-size: 12px !important;
  }
  #twDealsTable th, #twDealsTable td {
    border: 1px solid #ddd !important;
    padding: 6px 8px !important;
    color: #000 !important;
  }
}
</style>

<!-- 互動、篩選、複製與列印控制腳本 -->
<script>
let activeTWDealsCat = 'all';
let sortTWDealsDir = { 1: 1, 2: 1 };

// 列印功能
function printTWDealsTable() {
  window.print();
}

// 一鍵複製折扣碼
function copyTWCode(btn, code) {
  navigator.clipboard.writeText(code).then(() => {
    const oldText = btn.innerText;
    btn.innerText = "已複製！";
    btn.style.background = "#dcfce7";
    btn.style.color = "#166534";
    btn.style.borderColor = "#86efac";
    setTimeout(() => {
      btn.innerText = oldText;
      btn.style.background = "#fff";
      btn.style.color = "#000";
      btn.style.borderColor = "#cbd5e1";
    }, 1800);
  }).catch(() => {
    prompt("請手動複製折扣碼：", code);
  });
}

// 分類切換
function setTWDealsCategory(cat, el) {
  activeTWDealsCat = cat;
  document.querySelectorAll('.twd-filter-btn').forEach(btn => {
    btn.style.background = '#fff';
    btn.style.color = '#4b5563';
    btn.style.fontWeight = 'normal';
    btn.style.borderColor = '#d1d5db';
  });
  if (cat === '限量登錄') {
    el.style.background = '#ede9fe';
    el.style.color = '#5b21b6';
    el.style.fontWeight = 'bold';
    el.style.borderColor = '#7c3aed';
  } else if (cat === '集章') {
    el.style.background = '#fef3c7';
    el.style.color = '#b45309';
    el.style.fontWeight = 'bold';
    el.style.borderColor = '#f59e0b';
  } else if (cat === '返利') {
    el.style.background = '#ffe4e6';
    el.style.color = '#be123c';
    el.style.fontWeight = 'bold';
    el.style.borderColor = '#f43f5e';
  } else {
    el.style.background = '#dcfce7';
    el.style.color = '#166534';
    el.style.fontWeight = 'bold';
    el.style.borderColor = '#16a34a';
  }
  filterTWDealsTable();
}

// 關鍵字搜尋過濾
function filterTWDealsTable() {
  const keyword = document.getElementById('twDealsSearch').value.trim().toLowerCase();
  const rows = document.querySelectorAll('#twDealsTable tbody tr');

  rows.forEach(row => {
    const text = row.innerText.toLowerCase();
    const rowCat = row.getAttribute('data-cat') || '';
    const matchCat = (activeTWDealsCat === 'all') || rowCat.includes(activeTWDealsCat);
    const matchKeyword = text.includes(keyword);

    if (matchCat && matchKeyword) {
      row.style.display = '';
    } else {
      row.style.display = 'none';
    }
  });
}

// 點擊表頭排序
function sortTWDealsTable(colIndex) {
  const table = document.getElementById('twDealsTable');
  const tbody = table.querySelector('tbody');
  const rows = Array.from(tbody.querySelectorAll('tr'));
  const currentDir = sortTWDealsDir[colIndex] || 1;
  const newDir = -currentDir;
  sortTWDealsDir[colIndex] = newDir;

  rows.sort((a, b) => {
    const valA = a.children[colIndex].innerText.trim();
    const valB = b.children[colIndex].innerText.trim();
    return valA.localeCompare(valB, 'zh-Hant') * newDir;
  });

  rows.forEach(row => tbody.appendChild(row));
}
</script>
<!-- 台灣最新優惠（含優惠碼） 互動式純表格模組 結束 -->

**延伸閱讀：**

* [【交通懶人包】TPASS 通勤月票、TPASS 2.0+ 常客回饋加碼 5-15%！](https://s875261.pixnet.net/blog/posts/880367530487530052)
* [【2026國旅住宿補助懶人包】最夯住宿熱門地點排名與申請教學](https://s875261.pixnet.net/blog/posts/953340469532639341)
* [【各大航空哩程】星空聯盟/寰宇一家/天合聯盟 哩程賺分活動](https://s875261.pixnet.net/blog/posts/9578125362)
* [【桃園機場熱門貴賓室】東方宇逸貴賓室最新資訊與優惠全攻略！](https://littlecowboyuk.github.io/%E8%B2%B4%E8%B3%93%E5%AE%A4/%E6%A9%9F%E5%A0%B4%E8%B2%B4%E8%B3%93%E5%AE%A4/2026/07/18/taoyuan-oriental-club-lounge.html)
* [2026高鐵訂票刷卡優惠整理，信用卡付款最高10%回饋！](https://littlecowboyuk.github.io/%E6%97%85%E9%81%8A%E5%84%AA%E6%83%A0/%E4%BA%A4%E9%80%9A%E5%84%AA%E6%83%A0/2026/07/14/taiwan-transportation-offers.html)
* [【台鐵刷卡回饋推薦】高回饋信用卡排行，火車票省錢攻略必看!](https://littlecowboyuk.github.io/%E4%BA%A4%E9%80%9A%E5%84%AA%E6%83%A0/%E6%97%85%E9%81%8A%E5%84%AA%E6%83%A0/2026/11/11/taiwan-railway-credit-card-rewards.html)

##### ［總結］

年底正是規劃旅遊與集中消費的旺季，建議大家先把這篇文章加入書籤，特別留意 **12/1、12/11、12/18、12/21、12/23 與 12/30** 這幾個限量登錄與開搶時段，出發訂票或刷卡前先領券登記，才能把機票折扣、信用卡回饋與航空哩程最大化！祝大家旅遊順心、省錢愉快 ✈

*(如果文章有一點幫助，邀請您 按讚+訂閱 [小牛仔YouTube頻道](https://www.youtube.com/@%E5%B0%8F%E7%89%9B%E4%BB%94UK-q5j) ３Ｑ )*
