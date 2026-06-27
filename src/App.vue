<template>
  <header class="site-header" aria-label="测试导航">
    <a class="brand" href="#top" aria-label="禾庭餐厅测试首页">
      <span class="brand-mark">禾</span>
      <span>禾庭餐厅</span>
    </a>
    <nav class="nav-links" aria-label="页面导航">
      <a href="#menu">菜单</a>
      <a href="#space">空间</a>
      <a href="#booking">预订</a>
    </nav>
    <a class="nav-action" href="tel:+8613800000000">电话订位</a>
  </header>

  <main id="top">
    <section class="hero" aria-label="餐厅首屏">
      <div class="hero-media" role="img" aria-label="温暖精致的餐厅空间与餐桌"></div>
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <p class="eyebrow">Seasonal Chinese Bistro</p>
        <h1>城市里的四季温馨餐桌</h1>
        <p class="hero-copy">
          禾庭用当季食材、炭火香气和松弛的服务，做一顿更适合认真吃、慢慢聊的好饭。
        </p>
        <div class="hero-actions">
          <a class="primary-button" href="#booking">预订座位</a>
          <a class="secondary-button" href="#menu">查看菜单</a>
        </div>
      </div>
      <aside class="hero-note" aria-label="今日信息">
        <span>今日推荐</span>
        <strong>桂花酒酿烤鸭胸</strong>
      </aside>
    </section>

    <section class="intro section-band">
      <div>
        <p class="section-kicker">About</p>
        <h2>一间靠近烟火，也讲究风味的餐厅</h2>
      </div>
      <p>
        我们把江南家常的柔和、现代小馆的轻盈和开放厨房的热度放在同一张桌上。
        午餐利落，晚餐从容，适合朋友小聚、约会和小型庆祝。
      </p>
    </section>

    <section id="menu" class="menu-section">
      <div class="section-heading">
        <p class="section-kicker">Menu</p>
        <h2>本季精选</h2>
      </div>
      <div class="menu-grid">
        <article class="dish-card">
          <span class="dish-tag">招牌</span>
          <h3>桂花酒酿烤鸭胸</h3>
          <p>鸭皮炙到微脆，配桂花酒酿酱汁、烤小胡萝卜与一抹米醋清香。</p>
          <strong>¥98</strong>
        </article>
        <article class="dish-card">
          <span class="dish-tag">时令</span>
          <h3>春笋雪菜黄鱼汤</h3>
          <p>黄鱼骨小火吊出清汤，春笋脆嫩，雪菜提鲜，入口清亮回甘。</p>
          <strong>¥96</strong>
        </article>
        <article class="dish-card">
          <span class="dish-tag">素食</span>
          <h3>炭烤菌菇饭</h3>
          <p>多种云南菌菇炭火烘香，拌锅巴米饭、葱油和陈皮酱油，层次丰厚。</p>
          <strong>¥78</strong>
        </article>
      </div>
    </section>

    <section id="space" class="space-section">
      <div class="space-copy">
        <p class="section-kicker">Space</p>
        <h2>开放厨房、木质餐桌和刚刚好的灯光</h2>
        <p>
          36 个室内座位，另有一间可容纳 8 人的小包间。桌距舒展，音乐克制，
          晚餐时段建议提前预订。
        </p>
      </div>
      <div class="feature-list" aria-label="餐厅特色">
        <div>
          <span>01</span>
          <strong>开放厨房</strong>
          <p>可以看见炭火、汤锅和出餐节奏。</p>
        </div>
        <div>
          <span>02</span>
          <strong>季节酒单</strong>
          <p>自然酒、黄酒特调和无酒精饮品。</p>
        </div>
        <div>
          <span>03</span>
          <strong>小型聚会</strong>
          <p>生日、团队晚餐和家庭纪念日都合适。</p>
        </div>
      </div>
    </section>

    <section id="booking" class="booking-section">
      <div>
        <p class="section-kicker">Booking</p>
        <h2>今晚留一张好桌</h2>
        <p>营业时间：周二至周日 11:30-14:30，17:30-22:00</p>
      </div>
      <div class="booking-actions">
        <a class="primary-button" href="tel:+8613800000000">拨打电话</a>
        <a class="secondary-button dark" href="mailto:hello@heting.example">邮件咨询</a>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <span>禾庭餐厅</span>
    <span>上海市梧桐路 18 号</span>
    <span>hello@heting.example</span>
  </footer>
</template>
